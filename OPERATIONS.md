# Configuration and operations

## Ports

| Port | Used by | When |
|---|---|---|
| 8080 | `sample-app` | Always |
| 8081 | Mock OpenAI server (WireMock) | Whenever `sample-app` runs |
| 8090 | `spring-releases-mcp-server` | Always |
| 5556 | Keycloak | `mcp-security` profile |
| 3000 | Grafana | `local-observability` profile |
| 4317, 4318 | OpenTelemetry collector (gRPC, HTTP) | `local-observability` profile |

## Main settings

These are in `sample-app/src/main/resources/application.properties`. Any of them can be overridden with an environment variable, for example `SPRING_AI_OPENAI_BASE_URL`.

| Property | Default | Notes |
|---|---|---|
| `spring.ai.openai.base-url` | `http://localhost:8081/v1` | Points to the mock server |
| `spring.ai.openai.api-key` | `mock-api-key` | Supply a real key through the environment; never commit one |
| `spring.ai.openai.chat.model` | `gpt-5.6-sol` | |
| `spring.ai.openai.embedding.model` | `text-embedding-3-small` | |
| `spring.ai.mcp.client.streamable-http.connections.spring-releases.url` | `http://localhost:8090` | |
| `spring.ai.chat.client.tool-search-advisor.enabled` | `true` | `false` sends all tools to the model on each call |
| `spring.ai.chat.client.tool-search-advisor.tool-index-type` | `vector` | `regex` needs no embedding calls |

The RAG settings (`topK` 4, similarity threshold 0.4) are set in code, in `SupportAssistantService`.

## Profiles

Run each command from the project root. The working directory matters, because each module has its own `compose.yaml`. Docker must be running.

### local-observability

Starts Grafana, and exports metrics and traces to it.

```bash
cd sample-app && ./mvnw spring-boot:run -Dspring-boot.run.profiles=local-observability
```

Open `http://localhost:3000`. The home page is the **Spring AI Observability** dashboard, which shows:

- Chat calls, token usage and failed model calls
- Latency for model calls, the ChatClient, advisors and tools
- Traces for chat requests, tool calls and model calls

This profile records full prompts, answers and tool arguments in telemetry. Use it only with test data.

### mcp-security

Requires an OAuth2 token for the MCP server. Start both applications with the profile, the MCP server first:

```bash
cd spring-releases-mcp-server && ./mvnw spring-boot:run -Dspring-boot.run.profiles=mcp-security
```

```bash
cd sample-app && ./mvnw spring-boot:run -Dspring-boot.run.profiles=mcp-security
```

Then open a chat URL in a **browser**, because the first call redirects to the Keycloak sign-in page:

`http://localhost:8080/api/v1/chat?query=What is the latest Spring AI release?`

The demo user is `alice`; the password is in `keycloak-realm.json`. See the [sign-in flow](ARCHITECTURE.md#6-securing-the-mcp-connection).

## Mock OpenAI server

The mock lets `sample-app` run without an API key. `MockOpenAiResponder` generates the responses:

- **Embeddings** are based on shared words, so the RAG search returns related text. Synonyms are not recognized.
- **Chat replies** follow the real tool-calling steps. Fixed keyword rules choose the tool; every other question gets an excerpt from the retrieved text.

To see the tools in use, ask about the *latest release* of a Spring project, *open a ticket*, or *list tickets*. Release lookups still call `api.spring.io`, so they need internet access.

The recorded responses in `sample-app/src/main/resources/mock/` are mostly inactive. The generated embeddings replace the recorded ones. A recorded chat response is used only if it matches a request exactly, and none match the current prompts and tools.

## Security and data handling

The defaults suit a local demo. Before using real data, and particularly customer or policyholder data, address these points:

| Area | Current behavior | What is needed |
|---|---|---|
| Chat API access | Every request is allowed, in every profile | Authentication and rate limiting |
| Ticket access | Any caller can list all tickets through the assistant | Ownership checks inside the tools, not in the prompt |
| Conversations | A caller who knows a conversation ID can continue it | Tie conversations to the signed-in user |
| Logs | Full prompts and answers are logged by default, because `org.springframework.ai` is set to `debug` | Set it to `info`, and define log retention and redaction |
| Model provider | Questions, retrieved text and tool results leave the environment | An approved provider agreement, and a BAA if PHI could be involved |
| Tool actions | The model can create tickets without confirmation | Validation, confirmation and an audit trail |
| Answers | Generated text may be wrong | Human review for coverage, claims or advice |
| Recorded mocks | Files in `mock/mappings/` contain response headers from a real account, including cookies and organization identifiers | Remove them before sharing the repository |
| Keycloak | Development mode, HTTP, demo passwords | A managed identity provider over HTTPS |

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `release version 21 not supported` during the build | An older JDK is active | Point `JAVA_HOME` to JDK 21 or later |
| Answers start with `[Mock response]` | The mock server is in use | Set `SPRING_AI_OPENAI_BASE_URL` and `SPRING_AI_OPENAI_API_KEY` to use a real model |
| `Client failed to initialize by explicit API call` | The MCP server is not running | Start `spring-releases-mcp-server` first |
| `Port 8080 was already in use`, or a bind error on 8081 | Another process has the port, often an earlier run | Stop that process |
| Docker Compose errors with a profile | Docker is not running, or the command was run from another folder | Start Docker and run from the module folder |
| `Found 0 client registrations but expected exactly 1` | Expected without the `mcp-security` profile | Ignore it |
| Answers ignore the knowledge base | No chunk reached the 0.4 similarity threshold, or tool descriptions took the context slots | Lower the threshold, or see [Known limitations](ARCHITECTURE.md#8-known-limitations) |
