# 🔧 NexusFlow Troubleshooting Guide

**Comprehensive solutions for common issues when connecting AI assistants to n8n workflows.**

## 🚨 Quick Diagnostic Commands

Before diving into specific issues, try these diagnostic commands with your AI assistant:

```
"Test my n8n connection"
"Show me the server status"
"List my workflows" (basic connectivity test)
```

## 🔌 Connection Issues

### "Connection Refused" or "ECONNREFUSED"

**Symptoms:**
- Cannot connect to n8n instance
- Timeout errors when trying to list workflows

**Solutions:**

1. **Verify n8n Instance is Running**
   ```bash
   curl -I https://your-n8n-instance.com
   ```

2. **Check N8N_HOST Configuration**
   - ✅ Correct: `https://your-n8n.com`
   - ✅ Correct: `http://localhost:5678`
   - ❌ Wrong: `your-n8n.com` (missing protocol)
   - ❌ Wrong: `https://your-n8n.com/` (trailing slash)

3. **Network Connectivity**
   - Test from browser: Visit your n8n instance URL
   - Check firewall settings
   - Verify VPN/proxy configuration

4. **Port Configuration**
   - Default n8n port: 5678
   - n8n Cloud: Use full HTTPS URL
   - Self-hosted: Include custom port if different

### "Unauthorized" or "401 Authentication Error"

**Symptoms:**
- "Invalid API key" messages
- "Unauthorized access" errors

**Solutions:**

1. **Verify API Key Format**
   - ✅ Correct: `n8n_api_1234567890abcdef...`
   - ❌ Wrong: Missing `n8n_api_` prefix
   - ❌ Wrong: Truncated or incomplete key

2. **Check API Key Permissions**
   - Ensure key has workflow management permissions
   - Verify key hasn't expired
   - Test key with direct API call:
   ```bash
   curl -H "X-N8N-API-KEY: your-api-key" https://your-n8n.com/api/v1/workflows
   ```

3. **Regenerate API Key**
   - Go to n8n Settings → API Keys
   - Delete old key and create new one
   - Update MCP server configuration

### "Workflow Not Found" or "404 Error"

**Solutions:**

1. **List All Workflows First**
   ```
   "List all my n8n workflows with their IDs"
   ```

2. **Check Workflow ID Format**
   - Use exact ID from workflow list
   - IDs are typically numeric or UUID format

## 🚀 Installation Issues

### "Server Won't Start" or "Module Not Found"

**Solutions:**

1. **Check Node.js Version**
   ```bash
   node --version  # Must be 18.0.0 or higher
   ```

2. **Clear npm Cache**
   ```bash
   npm cache clean --force
   ```

3. **Use NPX**
   ```bash
   npx nexusflow-mcp
   ```

### "Permission Denied" Errors

**Solutions:**

1. **Use NPX (Recommended)**
   ```bash
   npx nexusflow-mcp
   ```

2. **Fix npm Permissions**
   ```bash
   mkdir ~/.npm-global
   npm config set prefix '~/.npm-global'
   echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc
   source ~/.bashrc
   ```

## 🤖 AI Assistant Integration Issues

### Claude Desktop Configuration

**Solutions:**

1. **Check Configuration File Location**
   - **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
   - **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`

2. **Validate JSON Syntax**
   ```json
   {
     "mcpServers": {
       "nexusflow": {
         "command": "npx",
         "args": ["nexusflow-mcp"],
         "env": {
           "N8N_HOST": "https://your-n8n-instance.com",
           "N8N_API_KEY": "your-api-key-here"
         }
       }
     }
   }
   ```

3. **Restart Claude Desktop** completely and wait 10 seconds before relaunching.

### Cline (VS Code) Integration

1. **Update Cline Extension** to the latest version
2. **Verify MCP Configuration** in Cline settings
3. **Restart VS Code** completely if needed

## 🔧 Workflow Operation Issues

### "Workflow Creation Failed"

1. **Simplify Workflow Request**
   ```
   "Create a simple webhook workflow with just a trigger and HTTP response"
   ```

2. **Check Node Availability** — Verify required nodes are installed in n8n

### "Execution Failed"

1. **Check Node Configuration**
   ```
   "Show me the configuration of my [workflow-name] workflow"
   ```

2. **Review Error Logs**
   ```
   "Show me the execution logs for workflow [workflow-id]"
   ```

## 🐛 Debug Mode

```bash
# Detailed logging
DEBUG=nexusflow npx nexusflow-mcp

# Network debugging
DEBUG=axios npx nexusflow-mcp

# Full debug output
DEBUG=* npx nexusflow-mcp
```

## 📞 Getting Help

### Self-Diagnosis Checklist

- ✅ Node.js version 18.0.0 or higher
- ✅ n8n instance is accessible via browser
- ✅ API key is valid and has proper permissions
- ✅ MCP server configuration is correct
- ✅ AI assistant is properly configured

### Resources

1. **GitHub Issues**: [Report bugs](https://github.com/nagaralkrish/nexusflow/issues)
2. **n8n Community**: [General n8n support](https://community.n8n.io/)
3. **MCP Documentation**: [Model Context Protocol docs](https://modelcontextprotocol.io/)

---

**Still having issues? Ask your AI assistant: "Help me troubleshoot my NexusFlow connection"** 🔧
