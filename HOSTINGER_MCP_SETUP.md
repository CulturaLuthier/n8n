# Hostinger API MCP Server Setup

This project is configured to use the Hostinger API MCP (Model Context Protocol) server, which allows Claude Code to interact with Hostinger's API services.

## Configuration

The MCP server configuration is stored in `.mcp.json` at the project root. This file is version-controlled and shared with the team.

## Setup Instructions

### 1. Set Your API Token

Before using the Hostinger MCP server, you need to set your Hostinger API token as an environment variable:

```bash
export HOSTINGER_API_TOKEN=your_hostinger_api_token_here
```

**Important:** Replace `your_hostinger_api_token_here` with your actual Hostinger API token.

### 2. Make It Persistent (Optional)

To avoid setting the token every time you start a new terminal session, add it to your shell configuration file:

**For Bash (~/.bashrc or ~/.bash_profile):**
```bash
echo 'export HOSTINGER_API_TOKEN=your_hostinger_api_token_here' >> ~/.bashrc
source ~/.bashrc
```

**For Zsh (~/.zshrc):**
```bash
echo 'export HOSTINGER_API_TOKEN=your_hostinger_api_token_here' >> ~/.zshrc
source ~/.zshrc
```

### 3. Verify the Configuration

You can verify that the MCP server is properly configured by running:

```bash
claude mcp list
```

This will show all configured MCP servers including the Hostinger MCP server.

## Security Notes

- **Never commit your API token directly in `.mcp.json`** - The configuration uses environment variable substitution (`${HOSTINGER_API_TOKEN}`) to keep your credentials secure.
- The `.claude/` directory is added to `.gitignore` to prevent accidental commits of local configurations that might contain sensitive data.
- Always use environment variables for sensitive credentials.

## Using the Hostinger MCP Server

Once configured, Claude Code will automatically have access to the Hostinger API tools provided by the MCP server. You can ask Claude Code to perform Hostinger-related tasks, and it will use the MCP server's capabilities.

## Troubleshooting

### MCP Server Not Found
If Claude Code can't find the Hostinger MCP server:
1. Ensure you've set the `HOSTINGER_API_TOKEN` environment variable
2. Restart your Claude Code session
3. Verify the configuration with `claude mcp list`

### Authentication Errors
If you encounter authentication errors:
1. Verify your API token is correct
2. Check that the environment variable is properly set: `echo $HOSTINGER_API_TOKEN`
3. Ensure the token has the necessary permissions for the operations you're trying to perform

## Configuration Details

The `.mcp.json` file contains:
```json
{
  "mcpServers": {
    "hostinger-mcp": {
      "command": "npx",
      "args": ["hostinger-api-mcp@latest"],
      "env": {
        "API_TOKEN": "${HOSTINGER_API_TOKEN}"
      }
    }
  }
}
```

This configuration:
- Uses `npx` to run the latest version of `hostinger-api-mcp`
- Passes your API token via the `API_TOKEN` environment variable
- Uses environment variable substitution for security

## Additional Resources

- [Claude Code MCP Documentation](https://github.com/anthropics/claude-code)
- [Hostinger API Documentation](https://hostinger.com/api-docs)
- [Model Context Protocol Specification](https://modelcontextprotocol.io)
