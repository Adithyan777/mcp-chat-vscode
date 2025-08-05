# MCP Chat VSCode

A clever workaround to use GitHub Copilot in VSCode as your MCP (Model Context Protocol) client application, providing access to MCP servers without requiring Claude Pro or building your own client app with expensive LLM API costs.

## 🎯 Why This Solution?

- **No Claude Pro Required**: Skip the subscription and use the GitHub Copilot you already have
- **No API Costs**: Avoid building your own MCP client that would require paying for LLM API calls
- **Simple Setup**: Just configure your MCP servers and start chatting
- **Flexible**: Add custom chat modes or use default Copilot modes

## 🚀 Quick Setup

1. **Clone this repository**:
   ```bash
   git clone https://github.com/Adithyan777/mcp-chat-vscode.git
   cd mcp-chat-vscode
   ```
2. **Configure MCP Servers**: Add your desired MCP servers in `.vscode/mcp.json`. You can also modify or restrict the amount of tools your mode has access to.

    **Note**: To use it purely as chat, it's better to allow only the MCP server tools and disallow all built-in VSCode tools for a cleaner experience.

3. **Open in VSCode**: Open the project in VSCode and start using GitHub Copilot Chat with MCP capabilities

## ⚙️ Configuration

### Adding MCP Servers

Edit `.vscode/mcp.json` to include the MCP servers you want to use:

```jsonc
{
  "servers": {
    "mastra": {
      "command": "npx",
      "args": ["-y", "@mastra/mcp-docs-server"],
      "type": "stdio"
    },
    "your-server": {
      "command": "your-command",
      "args": ["arg1", "arg2"],
      "type": "stdio"
    }
  }
}
```

### Custom Chat Modes

You can create custom system prompts for specialized chat interactions:

1. **Add custom modes**: Create `.md` files in `.github/chatmodes/`
2. **Use default modes**: Stick with GitHub Copilot's built-in chat modes

---

#### Example: Planning Mode

This repository includes a planning mode that uses Mastra's documentation MCP server. See `.github/chatmodes/Custom.chatmode.md` for the implementation.

The planning mode helps with:
- Breaking down complex projects into actionable tasks
- Identifying dependencies and sequencing
- Setting timelines and milestones
- Risk assessment and mitigation strategies

---

## 📁 Project Structure

```
mcp-chat-vscode/
├── .github/
│   └── chatmodes/          # Custom chat modes
│       └── Custom.chatmode.md
├── .vscode/
│   └── mcp.json           # MCP server configuration
└── README.md
```

## 🛠️ How It Works

This setup leverages VSCode's GitHub Copilot integration to communicate with MCP servers defined in your configuration. Instead of building a separate client application or paying for Claude Pro, you can use the AI assistant you already have access to through GitHub Copilot.

The MCP servers provide additional context and capabilities to your chat sessions, allowing for more specialized and powerful interactions.


## 🤝 Contributing

Feel free to contribute by:
- Adding more MCP server examples
- Creating useful chat modes
- Improving documentation
- Sharing your configurations

## 📄 License

This project is open source. Feel free to use, modify, and distribute as needed.

## 🔗 Related Resources

- [Use MCP servers in VS Code](https://code.visualstudio.com/docs/copilot/chat/mcp-servers)
- [MCP Servers for agent mode](https://code.visualstudio.com/mcp)
- [Chat Modes in VS Code](https://code.visualstudio.com/docs/copilot/chat/chat-modes)