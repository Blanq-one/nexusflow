# ⚡ NexusFlow — AI-Powered n8n Workflow Engine

**The cutting-edge MCP server that bridges AI assistants and n8n workflow automation.** Connect Claude Desktop, ChatGPT, and any MCP-compatible AI assistant directly to your n8n instance — create, manage, and execute workflows through natural language.

<div align="center">

[![TypeScript](https://img.shields.io/badge/TypeScript-Ready-blue?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org/)
[![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?style=for-the-badge&logo=node.js)](https://nodejs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![MCP](https://img.shields.io/badge/MCP-Compatible-purple?style=for-the-badge)](https://modelcontextprotocol.io/)

</div>

---

## 🎯 What is NexusFlow?

NexusFlow is a **Model Context Protocol (MCP) server** that acts as the *nexus* between AI assistants and your n8n automation platform. Instead of manually clicking through n8n's UI, you simply *describe* what you want in plain English, and NexusFlow handles the rest.

**Key capabilities:**
- 🗣️ **Natural Language Control** — Create workflows by describing them
- 🔧 **Full CRUD Operations** — List, create, update, delete, execute workflows
- 📊 **Execution Management** — Monitor runs, inspect logs, clean up history
- 🏷️ **Tag Management** — Organize workflows with tags
- 🛡️ **Security Audits** — Generate compliance and security reports
- ⚡ **Zero Configuration** — Works out of the box with NPX

## 📚 Documentation

| Guide | Description |
|-------|-------------|
| [🚀 Getting Started](GETTING_STARTED.md) | Quick setup in under 5 minutes |
| [💼 Use Cases](USE_CASES.md) | E-commerce, data processing, API integration examples |
| [🔍 Comparison](COMPARISON.md) | vs Zapier, Make.com, n8n Web UI, CLI |
| [🔧 Troubleshooting](TROUBLESHOOTING.md) | Solutions for common issues |

## 📋 Requirements

- **Node.js** v18.0.0 or higher
- **n8n instance** (self-hosted or cloud)
- **n8n API key** with appropriate permissions

## 🚀 Installation & Usage

### Quick Start (NPX)

```bash
npx nexusflow-mcp
```

### Manual Installation

```bash
# Clone the repository
git clone https://github.com/nagaralkrish/nexusflow.git
cd nexusflow

# Install dependencies
npm install

# Build the project
npm run build

# Start the server
npm start
```

## ⚙️ Configuration

### Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `N8N_HOST` | Your n8n instance URL | `http://localhost:5678` |
| `N8N_API_KEY` | Your n8n API key | `n8n_api_1234567890abcdef...` |

### Getting Your n8n API Key

1. Open your n8n instance
2. Go to **Settings** → **API Keys**
3. Click **Create API Key**
4. Copy the generated key

### Running with Environment Variables

```bash
export N8N_HOST="http://localhost:5678"
export N8N_API_KEY="your-api-key-here"
npx nexusflow-mcp
```

## 🔧 MCP Client Setup

### Claude Desktop

Add to your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "nexusflow": {
      "command": "npx",
      "args": ["nexusflow-mcp"],
      "env": {
        "N8N_HOST": "http://localhost:5678",
        "N8N_API_KEY": "your-api-key-here"
      }
    }
  }
}
```

### Cline (VS Code Extension)

```json
{
  "mcpServers": {
    "nexusflow": {
      "command": "npx",
      "args": ["nexusflow-mcp"],
      "env": {
        "N8N_HOST": "http://localhost:5678",
        "N8N_API_KEY": "your-api-key-here"
      }
    }
  }
}
```

### Other MCP Clients

NexusFlow works with any MCP-compatible client. Use the same configuration pattern with your client's specific setup method.

## 🛠️ Available Tools

NexusFlow provides **15 comprehensive tools** for complete n8n workflow and execution management:

### Core Workflow Operations

| Tool | Description | Parameters |
|------|-------------|------------|
| `list_workflows` | List all workflows from your n8n instance | None |
| `get_workflow` | Retrieve detailed information about a specific workflow | `id`: Workflow ID |
| `create_workflow` | Create a new workflow with nodes and connections | `workflow`: Workflow object |
| `execute_workflow` | Manually execute a workflow | `id`: Workflow ID |

### Workflow Lifecycle Management

| Tool | Description | Parameters |
|------|-------------|------------|
| `update_workflow` | Update an existing workflow's configuration | `id`, `workflow` |
| `activate_workflow` | Activate a workflow for automatic execution | `id`: Workflow ID |
| `deactivate_workflow` | Deactivate a workflow | `id`: Workflow ID |
| `delete_workflow` | Permanently delete a workflow | `id`: Workflow ID |

### Advanced Operations

| Tool | Description | Parameters |
|------|-------------|------------|
| `create_workflow_and_activate` | Create and immediately activate a workflow | `workflow`: Workflow object |

### Execution Management

| Tool | Description | Parameters |
|------|-------------|------------|
| `list_executions` | List workflow executions with filtering | `status`, `workflowId`, `limit`, `cursor` |
| `get_execution` | Get detailed execution information | `id`, `includeData` |
| `delete_execution` | Delete an execution record | `id`: Execution ID |

### Tag Management

| Tool | Description | Parameters |
|------|-------------|------------|
| `list_tags` | List all workflow tags | `limit`, `cursor` |
| `create_tag` | Create a new workflow tag | `name`: Tag name |

### Security & Compliance

| Tool | Description | Parameters |
|------|-------------|------------|
| `generate_audit` | Generate comprehensive security audit report | `additionalOptions` |

## 💡 Usage Examples

### Basic Operations

```javascript
// List all workflows
await callTool("list_workflows", {});

// Get workflow details
await callTool("get_workflow", { id: "workflow-123" });

// Execute a workflow
await callTool("execute_workflow", { id: "workflow-123" });
```

### Creating Workflows

```javascript
await callTool("create_workflow", {
  workflow: {
    name: "My Automation Workflow",
    nodes: [
      {
        id: "trigger",
        name: "Schedule Trigger",
        type: "n8n-nodes-base.scheduleTrigger",
        typeVersion: 1,
        position: [240, 300],
        parameters: {
          interval: [{ field: "unit", value: "hours" }]
        }
      },
      {
        id: "action",
        name: "HTTP Request",
        type: "n8n-nodes-base.httpRequest",
        typeVersion: 4,
        position: [460, 300],
        parameters: {
          url: "https://api.example.com/webhook",
          method: "POST"
        }
      }
    ],
    connections: {
      "Schedule Trigger": {
        "main": [[{ "node": "HTTP Request", "type": "main", "index": 0 }]]
      }
    }
  }
});
```

### Execution Monitoring

```javascript
// List recent failed executions
await callTool("list_executions", { limit: 10, status: "error" });

// Get detailed execution info
await callTool("get_execution", { id: "exec-123", includeData: true });
```

### Security Audit

```javascript
await callTool("generate_audit", {
  additionalOptions: {
    daysAbandonedWorkflow: 30,
    categories: ["credentials", "database", "nodes"]
  }
});
```

## 🔧 Troubleshooting

### Common Issues

| Error | Cause | Solution |
|-------|-------|----------|
| `ECONNREFUSED` | Can't reach n8n | Verify `N8N_HOST` is correct and n8n is running |
| `401 Unauthorized` | Invalid API key | Check `N8N_API_KEY` is valid and has permissions |
| `404 Not Found` | Invalid workflow ID | Use `list_workflows` to get valid IDs |
| Server won't start | Missing Node.js | Ensure Node.js v18+ is installed |

### Debug Mode

```bash
DEBUG=nexusflow npx nexusflow-mcp
```

For more detailed troubleshooting, see the [Troubleshooting Guide](TROUBLESHOOTING.md).

## 🤝 Contributing

Contributions are welcome! Feel free to open issues or submit pull requests.

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

## 🔗 Links

- [n8n Documentation](https://docs.n8n.io/)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Claude Desktop](https://claude.ai/desktop)

---

**Built with ⚡ for the AI automation community**
