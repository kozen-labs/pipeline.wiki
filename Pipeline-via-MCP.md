# 🤖 Kozen Pipeline via MCP

Kozen Pipeline exposes a Model Context Protocol (MCP) server that enables AI assistants (Claude, Cursor, Copilot, and others) to inspect and list pipeline templates directly from a conversation.

## 🌟 Registered MCP Tools

| Tool name | Description |
|---|---|
| `kozen_pipeline_select` | Retrieve the full content of a named pipeline template |
| `kozen_pipeline_list` | List all available pipeline templates |

---

## 🔧 Tool Reference

### kozen_pipeline_select

Loads and returns the full JSON content of a single pipeline template.

**Input schema:**

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `name` | `string` | Yes | — | Template name to retrieve (e.g., `atlas.basic`) |
| `format` | `string` | No | `"json"` | Output format hint (`json`, `yaml`) |

**Example response:**

```json
{
  "content": [
    {
      "type": "text",
      "text": "{\n  \"name\": \"atlas.basic\",\n  \"description\": \"Basic MongoDB Atlas cluster\",\n  \"stack\": { ... }\n}"
    }
  ]
}
```

**Note:** The tool returns the raw template JSON serialised as a string. The `format` field is accepted for future compatibility but does not currently affect serialisation.

---

### kozen_pipeline_list

Returns all templates available in the registered `template:manager`.

**Input schema:**

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `format` | `string` | No | `"table"` | Output format hint |

**Example response:**

```json
{
  "content": [
    {
      "type": "text",
      "text": "[{\"name\":\"atlas.basic\",\"description\":\"Basic MongoDB Atlas cluster\"},{\"name\":\"k8s.standard\",\"description\":\"Kubernetes deployment\"}]"
    }
  ]
}
```

---

## 🧑‍💻 MCP Server Configuration

Start the MCP server using the `mcp:start` script.

```bash
npm run mcp:start
```

For development (TypeScript source with ts-node):

```bash
npm run mcp:dev
```

**Note:** The MCP server requires a valid `template:manager` token registered in the IoC container. If the server starts without one, tool calls will return an error response: `"Failed to resolve TemplateManager service"`.

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "kozen-pipeline": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "kozen",
        "--type=mcp",
        "--moduleLoad=@kozen/pipeline"
      ],
      "env": {
        "KOZEN_MODULE_LOAD": "@kozen/pipeline",
        "KOZEN_LOG_LEVEL": "WARN"
      }
    }
  }
}
```

### Claude Desktop (`claude_desktop_config.json`)

```json
{
  "mcpServers": {
    "kozen-pipeline": {
      "command": "npx",
      "args": [
        "kozen",
        "--type=mcp",
        "--moduleLoad=@kozen/pipeline"
      ],
      "env": {
        "KOZEN_MODULE_LOAD": "@kozen/pipeline",
        "KOZEN_LOG_LEVEL": "WARN"
      }
    }
  }
}
```

**Note:** Set `KOZEN_TEMPLATE_DIR` or equivalent env var understood by your `template:manager` implementation so the MCP server can resolve templates at runtime. See [Configuration](https://github.com/kozen-labs/pipeline/wiki/Configuration) for the full environment variable reference.

---

## 🎯 Usage Examples

These are example prompts an AI assistant would use to trigger the registered tools.

**List all available pipeline templates:**
> "Show me what pipeline templates are available."

**Inspect a specific template:**
> "Get the content of the `atlas.basic` template."

**Understand a template before deploying:**
> "Load the `k8s.standard` template and explain what infrastructure components it will deploy and what environment variables I need to provide."

**Note:** The MCP interface provides read-only access to templates. Triggering actual deployments (deploy, destroy, validate) must be done via the CLI or the programmatic API. This is intentional: infrastructure changes should require explicit user confirmation, not an AI-triggered action.

---

## 📚 References

- [Kozen Engine MCP](https://github.com/kozen-labs/engine/wiki/App-MCP): Kozen MCP application documentation
- [Model Context Protocol](https://modelcontextprotocol.io/): MCP specification
- [Configuration](https://github.com/kozen-labs/pipeline/wiki/Configuration): environment variables and `template:manager` setup
- [Kozen Integration](https://github.com/kozen-labs/pipeline/wiki/Kozen-Integration): registering `template:manager` in IoC
- [Disclaimer and Usage Policy](https://github.com/kozen-labs/pipeline/wiki/POLICY): usage terms and licence

---

← Previous: [Pipeline via CLI](https://github.com/kozen-labs/pipeline/wiki/Pipeline-via-CLI) | Next: [API](https://github.com/kozen-labs/pipeline/wiki/API) →
