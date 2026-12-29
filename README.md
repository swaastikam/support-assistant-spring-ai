# Support Assistant with Spring AI

A sample support agent for Spring developers, built with Spring Boot and Spring AI. It answers questions from a knowledge base, looks up Spring releases, and creates support tickets.

It demonstrates:

- **Retrieval-augmented generation (RAG)** over Markdown files
- **Tool calling**, with both local Java methods and a remote MCP server
- **Tool search**, so the model discovers tools instead of receiving all of them up front
- **Chat memory** per conversation, and **structured output** as JSON
- **Observability** with OpenTelemetry and Grafana
- **OAuth2-secured MCP** with Keycloak

By default it runs against a built-in mock of the OpenAI API, so you can try it without an API key.

## How it fits together

```mermaid
flowchart LR
    client([Client]) -->|GET /api/v1/chat| app[sample-app<br/>:8080]
    app -->|chat and embeddings| llm[OpenAI API<br/>or mock on :8081]
    app -->|MCP| mcp[spring-releases-mcp-server<br/>:8090]
    mcp --> spring[api.spring.io]
    app --> db[(H2 tickets)]
    app --> vs[(Vector store)]
```

See [ARCHITECTURE.md](ARCHITECTURE.md) for the detailed diagrams.

## Run it

You need:

- **JDK 21 or later.** Check with `java -version`; the build fails on older versions.
- **Docker**, only for the optional profiles.

Maven is not needed, because each module includes the Maven wrapper.

**1. Start the MCP server.** `sample-app` will not start without it.

```bash
cd spring-releases-mcp-server && ./mvnw spring-boot:run
```

**2. Start the assistant** in a second terminal, from the project root:

```bash
cd sample-app && ./mvnw spring-boot:run
```

It is ready when the log shows `Loaded 30 document chunks into vector store`.

**3. Ask something:**

```bash
curl -i -G "http://localhost:8080/api/v1/chat" --data-urlencode "query=What is included in Tanzu Spring?"
```

The answer has this shape:

```json
{
  "category": "GENERAL",
  "answer": "..."
}
```

Mock answers start with `[Mock response]`. They quote the knowledge base or report a tool result; no language model is involved.

To continue a conversation, send back the `X-Conversation-Id` response header. [API.md](API.md) has more examples.

### Use a real model

Set these two variables in the terminal before starting `sample-app`:

```bash
export SPRING_AI_OPENAI_API_KEY=<your-key>
```

```bash
export SPRING_AI_OPENAI_BASE_URL=https://api.openai.com/v1
```

This sends your questions, the knowledge base text and any ticket details to the model provider. Do not enter customer data, PHI or other personal information.

## Project layout

```text
.
├── README.md
├── ARCHITECTURE.md              Diagrams, request flow, known limitations
├── API.md                       HTTP endpoint and AI tools
├── OPERATIONS.md                Configuration, profiles, security, troubleshooting
├── diagrams/                    SVG exports of the architecture diagrams
├── pom.xml                      Aggregator for both modules
├── sample-app/
│   ├── compose.yaml             Grafana, for local-observability
│   ├── custom-grafana-dashboard.json
│   └── src/main/resources/
│       ├── knowledge-base/      Markdown indexed for RAG
│       ├── prompts/             System and RAG prompts
│       └── mock/                Recorded OpenAI API responses
└── spring-releases-mcp-server/
    ├── compose.yaml             Keycloak, for mcp-security
    └── keycloak-realm.json
```

## Technology

| | Version |
|---|---|
| Java | 21 |
| Spring Boot | 4.1.0 |
| Spring AI | 2.0.1 |
| MCP Security | 0.1.13 |
| WireMock | 3.13.1 |

## Common changes

| To change | Edit |
|---|---|
| What the assistant knows | Add Markdown files to `sample-app/src/main/resources/knowledge-base/` and restart |
| Tone and rules | `prompts/system-prompt.st` and `prompts/rag-prompt.st` |
| Models | `spring.ai.openai.chat.model` and `spring.ai.openai.embedding.model` in `application.properties` |
| Local tools | Add a `@Tool` method to `SupportTicketService` |
| Remote tools | Add an `@McpTool` method in `spring-releases-mcp-server` |

## Tests

```bash
cd sample-app && ./mvnw test
```

The tests start the whole application, so they need the MCP server running, with ports 8080 and 8081 free. They use the mock by default, which checks the wiring but not the quality of real answers.

`RagEvaluationTest` currently fails: its evaluator does not set the conversation ID that tool search requires. It passes when tool search is off:

```bash
cd sample-app && SPRING_AI_CHAT_CLIENT_TOOL_SEARCH_ADVISOR_ENABLED=false ./mvnw test
```

## Before production

This is a learning project. The chat API has no authentication, all data is held in memory, and full prompts are written to the logs by default. Read [Security and data handling](OPERATIONS.md#security-and-data-handling) and [Known limitations](ARCHITECTURE.md#8-known-limitations) first.
