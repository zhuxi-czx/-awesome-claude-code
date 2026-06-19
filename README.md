# Awesome Claude Code [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of awesome tools, plugins, integrations, and resources for [Claude Code](https://docs.anthropic.com/en/docs/claude-code/overview) — Anthropic's official AI coding CLI.

Maintained by **[zhuxi](https://github.com/zhuxi-czx)** · [zhuxi.czx@gmail.com](mailto:zhuxi.czx@gmail.com)

---

## Contents

- [Official Resources](#official-resources)
- [Messaging Bridges](#messaging-bridges)
- [Third-Party Model Providers](#third-party-model-providers)
- [MCP Servers](#mcp-servers)
- [IDE Integrations](#ide-integrations)
- [Plugins & Extensions](#plugins--extensions)
- [Tutorials & Guides](#tutorials--guides)
- [Tips & Tricks](#tips--tricks)
- [Community](#community)

## Official Resources

- [Claude Code Docs](https://docs.anthropic.com/en/docs/claude-code/overview) — Official documentation
- [Claude Code GitHub](https://github.com/anthropics/claude-code) — Official repository and issue tracker
- [Anthropic API Docs](https://docs.anthropic.com/en/docs) — API reference for Claude models
- [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) — Open protocol for connecting AI to external tools

## Messaging Bridges

Connect Claude Code to your favorite messaging platforms — chat with Claude from anywhere.

- [claude_wechat_bot](https://github.com/zhuxi-czx/claude_wechat_bot) — Bridge Claude Code to WeChat via ClawBot API. Scan QR code to bind, chat with Claude in WeChat.
- [claude_telegram_bot](https://github.com/zhuxi-czx/claude_telegram_bot) — Bridge Claude Code to Telegram. Real-time message editing for streaming replies.
- [claude_discord_bot](https://github.com/zhuxi-czx/claude_discord_bot) — Bridge Claude Code to Discord. Supports DMs and @mentions in channels.

## Third-Party Model Providers

Claude Code supports third-party models via configuration. These providers can be used as alternatives to Anthropic's models:

| Provider | Models | Notes |
|---|---|---|
| [MiniMax](https://www.minimaxi.com/) | MiniMax-M2.5, MiniMax-M2.7 | Compatible with Anthropic Messages API |
| [Kimi (Moonshot)](https://www.moonshot.cn/) | kimi-k2.5 | Via Aliyun DashScope |
| [GLM (Zhipu AI)](https://www.zhipuai.cn/) | GLM-5 | Via Aliyun DashScope |
| [DeepSeek](https://www.deepseek.com/) | DeepSeek-V3, DeepSeek-R1 | OpenAI-compatible API |
| [Qwen (Tongyi)](https://tongyi.aliyun.com/) | Qwen-Max, Qwen-Plus | Via Aliyun DashScope |
| [AWS Bedrock](https://aws.amazon.com/bedrock/) | Claude models on AWS | Official support via `--provider bedrock` |
| [Google Vertex AI](https://cloud.google.com/vertex-ai) | Claude models on GCP | Official support via `--provider vertex` |

## MCP Servers

Extend Claude Code's capabilities by connecting to external tools and services via MCP:

- [MCP Server List](https://github.com/modelcontextprotocol/servers) — Official collection of MCP servers
- [Puppeteer MCP](https://github.com/modelcontextprotocol/servers/tree/main/src/puppeteer) — Browser automation
- [PostgreSQL MCP](https://github.com/modelcontextprotocol/servers/tree/main/src/postgres) — Database queries
- [GitHub MCP](https://github.com/modelcontextprotocol/servers/tree/main/src/github) — GitHub API access
- [Filesystem MCP](https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem) — File system operations
- [Brave Search MCP](https://github.com/modelcontextprotocol/servers/tree/main/src/brave-search) — Web search

## IDE Integrations

Use Claude Code inside your editor:

- [VS Code Extension](https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code) — Official VS Code integration
- [JetBrains Plugin](https://plugins.jetbrains.com/plugin/claude-code) — Official JetBrains integration
- [Neovim Integration](https://docs.anthropic.com/en/docs/claude-code/ide-integrations) — Terminal-based workflow

## Plugins & Extensions

- [NotFair](https://github.com/nowork-studio/NotFair) — Open-source Claude Code skills for SEO, GEO, Google Ads, and Meta Ads (~2.9k stars, MIT). Connects to live data via [Google Ads MCP](https://github.com/nowork-studio/NotFair/tree/main/google-ads), Meta Ads MCP, Google Search Console MCP, and Google Analytics (GA4) MCP; covers site analysis, keyword research, meta tags, schema markup, and ad campaign management.
- [OpenClaw WeChat Plugin](https://www.npmjs.com/package/@tencent-weixin/openclaw-weixin) — WeChat channel plugin for OpenClaw
- [Claude Code Hooks](https://docs.anthropic.com/en/docs/claude-code/hooks) — Automate behaviors with shell command hooks

## Tutorials & Guides

### Getting Started
- [Claude Code Overview](https://docs.anthropic.com/en/docs/claude-code/overview) — Official getting started guide
- [Claude Code CLI Reference](https://docs.anthropic.com/en/docs/claude-code/cli-reference) — Full CLI options and flags

### Advanced Usage
- [Using Third-Party Models](https://docs.anthropic.com/en/docs/claude-code/settings) — Configure non-Anthropic models
- [MCP Configuration](https://docs.anthropic.com/en/docs/claude-code/mcp-servers) — Connect external tools
- [Custom Slash Commands](https://docs.anthropic.com/en/docs/claude-code/slash-commands) — Create custom skills
- [CLAUDE.md Guide](https://docs.anthropic.com/en/docs/claude-code/memory) — Project-level instructions

### Non-Interactive / Automation
- [Headless Mode (`-p` flag)](https://docs.anthropic.com/en/docs/claude-code/cli-reference) — Use Claude Code in scripts and pipelines
- [GitHub Actions Integration](https://docs.anthropic.com/en/docs/claude-code/github-actions) — CI/CD automation with Claude Code

## Tips & Tricks

- Use `--model opus` for complex tasks, `--model haiku` for quick questions
- Add `CLAUDE.md` to your project root to give Claude persistent context
- Use `--resume` to continue previous conversations
- Use `--add-dir` to grant Claude access to directories outside the working folder
- Set `--permission-mode auto` for fully automated workflows (use with caution)
- Use `--max-budget-usd` to control costs per session
- Pipe output with `-p` flag: `claude -p "explain this" --output-format json`

## Community

- [Claude Code GitHub Issues](https://github.com/anthropics/claude-code/issues) — Bug reports and feature requests
- [Anthropic Discord](https://discord.gg/anthropic) — Official community
- [r/ClaudeAI](https://www.reddit.com/r/ClaudeAI/) — Reddit community

---

## Contributing

Contributions welcome! Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)
