# Architecture

How the support assistant is put together, and why a request behaves the way it does. For setup, see [README.md](README.md). For profiles, monitoring and troubleshooting, see [OPERATIONS.md](OPERATIONS.md).

Each diagram is also exported as an SVG in [`diagrams/`](diagrams). The Mermaid blocks in this file are the source; re-export the SVGs when you change one.

## 1. System overview

There are two Spring Boot applications. `sample-app` answers questions. `spring-releases-mcp-server` gives it one remote tool, over the Model Context Protocol (MCP).

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 420}}}%%
flowchart LR
    client([Client<br/>curl or browser])

    subgraph app["sample-app :8080"]
        api[Chat API]
        ai[Spring AI ChatClient]
        vs[(SimpleVectorStore<br/>in memory)]
        db[(H2 supportdb<br/>in memory)]
        mock[WireMock :8081<br/>mock OpenAI API]
    end

    subgraph mcp["spring-releases-mcp-server :8090"]
        tool[fetchReleasesInfo tool]
    end

    openai[OpenAI API]
    spring[api.spring.io]
    kc[Keycloak :5556]
    lgtm[Grafana otel-lgtm<br/>:3000, :4317, :4318]

    client -->|GET /api/v1/chat| api --> ai
    ai --> vs
    ai -->|ticket tools| db
    ai -->|default base-url| mock
    ai -.->|when base-url is overridden| openai
    ai -->|MCP Streamable HTTP| tool
    tool -->|HTTPS| spring
    app -.->|mcp-security profile| kc
    mcp -.->|mcp-security profile| kc
    app -.->|local-observability profile| lgtm
```

Solid lines are active by default. Dotted lines need a profile or a configuration override.

## 2. Components in sample-app

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 420}}}%%
flowchart LR
    ctl[SupportAssistantController] --> svc[SupportAssistantService]
    svc --> cc[ChatClient]
    svc -->|ticket tools| tickets[SupportTicketService]
    tickets --> repo[SupportTicketRepository] --> h2[(support_ticket)]

    prompts[/system-prompt.st<br/>rag-prompt.st/] --> cc
    cc -->|remote tools| mcpc[MCP client]
    cc -->|RAG and tool search| vs[(VectorStore)]
    cc -->|chat calls| wm[MockOpenAiServer<br/>or OpenAI API]

    kb[/knowledge-base/*.md/] --> idx[KnowledgeBaseIndexer]
    idx -->|at startup| vs
```

`SupportAssistantConfiguration` creates the `ChatClient`, the vector store and the security filter chains.

| Class | Responsibility |
|---|---|
| `SupportAssistantController` | The only HTTP endpoint. Creates a conversation ID if the caller sends none. |
| `SupportAssistantService` | Builds each prompt: question, RAG advisor (`topK` 4, similarity threshold 0.4), ticket tools, structured output. |
| `KnowledgeBaseIndexer` | Reads, splits and embeds the knowledge base at every startup. |
| `SupportTicketService` | Three `@Tool` methods: `createTicket`, `retrieveTickets`, `retrieveOpenTickets`. |
| `MockOpenAiServer` | Starts WireMock on port 8081. It starts even when a real model endpoint is configured. |
| `MockOpenAiResponder` | Generates the mock embeddings and chat replies. |

In `spring-releases-mcp-server`, `SpringReleasesInfoService` exposes `fetchReleasesInfo` with `@McpTool` and calls `https://api.spring.io/projects/{slug}/releases`.

## 3. Advisor chain

Spring AI advisors wrap the model call like nested filters. Their order decides what is repeated when the model asks for a tool.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 420}}}%%
flowchart LR
    req([Prompt]) --> mem

    mem["MessageChatMemoryAdvisor<br/>order: HIGHEST + 200<br/>loads and saves history"]
    mem --> ts

    subgraph loop["Repeated for every model call"]
        direction LR
        qa["QuestionAnswerAdvisor<br/>order: 0<br/>adds RAG context"]
        log["SimpleLoggerAdvisor<br/>order: LOWEST<br/>logs request and response"]
        model["Chat model"]
        qa --> log --> model
    end

    ts["ToolSearchToolCallingAdvisor<br/>order: HIGHEST + 300<br/>indexes tools, runs the tool loop"]
    ts --> qa
    model -->|tool calls| ts
    model -->|final answer| res([SupportResponse])
```

- **Memory is outside the loop.** It stores the user message and the final answer, not the intermediate tool messages.
- **RAG is inside the loop.** The same question is embedded and searched again before every model call.

## 4. Request flow

This is a request that uses a tool. The model first sees only `toolSearchTool`; the real tools are added after it searches for them.

```mermaid
sequenceDiagram
    autonumber
    actor C as Client
    participant A as SupportAssistantController
    participant CC as ChatClient + advisors
    participant VS as VectorStore
    participant LLM as Chat model
    participant T as Tool (local or MCP)

    C->>A: GET /api/v1/chat?query=... (optional X-Conversation-Id)
    A->>CC: generateResponse(query, conversationId)
    CC->>CC: Load chat memory
    CC->>VS: Index 4 tool descriptions for this conversation

    CC->>VS: RAG search (topK 4, threshold 0.4)
    CC->>LLM: Prompt + context, tools = [toolSearchTool]
    LLM-->>CC: Call toolSearchTool(query)
    CC->>VS: Find matching tools (max 5)

    CC->>VS: RAG search again
    CC->>LLM: Prompt + context, tools = [toolSearchTool, matches]
    LLM-->>CC: Call createTicket or fetchReleasesInfo
    CC->>T: Execute tool
    T-->>CC: Result

    CC->>VS: RAG search again
    CC->>LLM: Prompt + context + tool result
    LLM-->>CC: JSON matching SupportResponse
    CC->>CC: Save question and answer to memory
    CC-->>A: SupportResponse
    A-->>C: 200 JSON + X-Conversation-Id
```

**Cost of this request: 3 chat calls and 8 embedding calls** (4 tool descriptions, 3 RAG searches, 1 tool search). A question that needs no tool takes 1 chat call and 5 embedding calls.

## 5. Knowledge base indexing

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 420}}}%%
flowchart LR
    ready([ApplicationReadyEvent]) --> read
    md[/knowledge-base/*.md/] --> read[MarkdownDocumentReader<br/>splits on headings and rules]
    read --> split[TokenTextSplitter<br/>min chunk length to embed: 25]
    split --> embed[Embedding model<br/>one request per chunk]
    embed --> vs[(SimpleVectorStore)]
    embed -->|any request fails| stop([Application exits])
```

The bundled `tanzu-spring.md` produces 30 chunks. The store is in memory, so all of them are embedded again at each start.

The knowledge base file is application data. Editing it changes the assistant's answers.

## 6. Securing the MCP connection

With the `mcp-security` profile on both applications, the MCP server becomes an OAuth2 resource server and requires a token for every request. The client registers itself with Keycloak dynamically.

```mermaid
sequenceDiagram
    autonumber
    actor U as User (browser)
    participant S as sample-app :8080
    participant M as MCP server :8090
    participant K as Keycloak :5556

    U->>S: GET /api/v1/chat?query=...
    S->>M: MCP request without a token
    M-->>S: 401 + resource metadata location
    S->>M: Fetch protected resource metadata
    S->>K: Dynamic client registration
    K-->>S: client_id
    S-->>U: Redirect to Keycloak
    U->>K: Sign in
    K-->>U: Redirect back with authorization code
    U->>S: Authorization code
    S->>K: Exchange code for access token
    S->>M: MCP request + Bearer token
    M->>K: Fetch signing keys, validate JWT
    M-->>S: Tool result
```

This diagram comes from the configuration and the `mcp-security` library source. It has not been checked against a running Keycloak.

The profile protects the MCP server only. **The chat API stays open to anonymous callers in every profile.**

## 7. Data

| Store | Contents | Lifetime |
|---|---|---|
| H2 `support_ticket` | `id`, `summary`, `category`, `priority`, `status`, `created_at` | Lost on restart |
| Chat memory | Questions and answers, by conversation ID | Lost on restart |
| Vector store | Knowledge base chunks **and** tool descriptions | Lost on restart |

Categories are `TECHNICAL`, `BILLING`, `SECURITY` and `GENERAL`. Priorities are `LOW`, `MEDIUM`, `HIGH` and `CRITICAL`. Tickets start as `OPEN`; no tool changes the status afterwards.

## 8. Known limitations

| Limitation | Effect | Possible fix |
|---|---|---|
| The mock uses word matching, not a language model | It shows the request flow, but says nothing about answer quality | Test with a real model before judging answers |
| `RagEvaluationTest` does not set a conversation ID for its evaluator | The test fails while tool search is on, with any model | Set `ChatMemory.CONVERSATION_ID` on the evaluator's `ChatClient` |
| RAG and tool search share one vector store, and the RAG search has no filter | Tool descriptions, including those indexed for other conversations, can take up some of the 4 context slots | Filter the RAG search by metadata, or give `VectorToolIndex` its own store |
| RAG runs inside the tool loop | Repeated embedding calls for the same question | Give the RAG advisor an order between the memory and tool advisors, such as `HIGHEST + 250` |
| Tools are indexed again on every request | 4 extra embedding calls per request, even in an existing conversation | Use the `regex` tool index, or turn tool search off while there are only 4 tools |
| The MCP server must be running first | `sample-app` fails to start without it in the default profile | Set `spring.ai.mcp.client.initialized=false` and handle connection errors |
| No authentication or ticket ownership | Any caller can list every ticket or reuse another conversation ID | Authenticate the chat API and scope data to the user |
| All state is in memory | No restart safety, no horizontal scaling | PostgreSQL with pgvector, plus a JDBC chat memory repository |
