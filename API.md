# API and tools

## Chat endpoint

`GET http://localhost:8080/api/v1/chat`

| Input | Where | Required | Description |
|---|---|---|---|
| `query` | Query string | Yes | The user's question |
| `X-Conversation-Id` | Header | No | Continues an earlier conversation. A new UUID is created if it is missing. |

The response always includes the `X-Conversation-Id` header.

```json
{
  "category": "TECHNICAL",
  "answer": "..."
}
```

`category` is one of `TECHNICAL`, `BILLING`, `SECURITY` or `GENERAL`.

| Status | When |
|---|---|
| `200` | The question was answered |
| `400` | `query` is missing, or the API version is not supported (for example `/api/v2/chat`) |

The application has no error handling of its own for model or tool failures.

The question is part of the URL, so it can end up in proxy and access logs. A `POST` endpoint would be safer for sensitive text.

## Examples

Ask a question from the knowledge base:

```bash
curl -G "http://localhost:8080/api/v1/chat" --data-urlencode "query=How long is Spring Boot supported with Tanzu Spring?"
```

Look up releases through the MCP server:

```bash
curl -G "http://localhost:8080/api/v1/chat" --data-urlencode "query=What is the latest stable release of Spring AI?"
```

Create a ticket, then ask about it in the same conversation:

```bash
curl -G -H "X-Conversation-Id: demo-1" "http://localhost:8080/api/v1/chat" --data-urlencode "query=Open a high priority ticket: login fails after upgrading to Spring Security 7"
```

```bash
curl -G -H "X-Conversation-Id: demo-1" "http://localhost:8080/api/v1/chat" --data-urlencode "query=Which tickets are still open?"
```

## Tools the model can call

Callers do not invoke these directly. The model chooses them based on the question.

| Tool | Runs in | Parameters | Result |
|---|---|---|---|
| `createTicket` | `sample-app` | `summary`, `category`, `priority` | The saved ticket, with status `OPEN` |
| `retrieveTickets` | `sample-app` | None | Every ticket |
| `retrieveOpenTickets` | `sample-app` | None | Tickets with status `OPEN` |
| `fetchReleasesInfo` | MCP server | `projectSlug`, such as `spring-boot` | Version, status and `current` flag for each release |
| `toolSearchTool` | Spring AI | `query` | Names of matching tools |

`createTicket` runs as soon as the model calls it, with no confirmation step. Its description asks for a summary of up to 100 characters, but the code does not enforce that. The database column allows 255.

## MCP server

`spring-releases-mcp-server` uses the Streamable HTTP transport on port 8090. Any MCP client that supports this transport can connect to it.

## Health checks

Both applications expose only the health endpoint:

- `http://localhost:8080/actuator/health`
- `http://localhost:8090/actuator/health`

With the `mcp-security` profile, the MCP server's health endpoint also requires a token.
