# Install getshellway in Cline

getshellway is a remote MCP server. There is nothing to download or build for Cline.

1. Add this to the Cline MCP settings file (MCP Servers, then Configure):

```json
{
  "mcpServers": {
    "getshellway": {
      "type": "streamableHttp",
      "url": "https://mcp.getshellway.com/mcp"
    }
  }
}
```

2. When Cline shows that sign-in is needed, select Authenticate and sign in to getshellway in the browser.
3. The user connects a computer from https://mcp.getshellway.com/dashboard by following the steps shown there.
4. Check it: call the `list_devices` tool. It returns the connected computers and whether each one is online.
