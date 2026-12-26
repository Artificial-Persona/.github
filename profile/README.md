<p align="center">
  <a href="https://artificialpersona.org">
    <img src="https://raw.githubusercontent.com/Artificial-Persona/.github/main/profile/banner.png" alt="Artificial Persona: Tell AI once. All apps know. Shared memory, files, AGENTS.md, skills and MCP tools — with cryptographic walls between work, personal, teams and clients." width="100%">
  </a>
</p>

<p align="center">
  <a href="https://artificialpersona.org">Website</a> ·
  <a href="https://artificialpersona.org/docs">Docs</a> ·
  <a href="https://artificialpersona.org/marketplace">Marketplace</a> ·
  <a href="https://artificialpersona.org/bench">AP-IQ Benchmark</a> ·
  <a href="https://artificialpersona.org/letter">Open Letter Response</a> ·
  <a href="mailto:contact@artificialpersona.org">Contact</a>
</p>

---

AI apps start from zero and keep what they learn to themselves. **Artificial Persona** gives every MCP client one shared memory, cloud drive, `AGENTS.md` instructions, `SKILL.md` skills and connected MCP tools — with cryptographic walls between **work**, **personal**, **teams** and **clients**. Built on Cloudflare.

- **Web & OAuth 2.1 Issuer:** [`https://artificialpersona.org`](https://artificialpersona.org)
- **MCP Endpoint:** `https://mcp.artificialpersona.org/mcp`

## Open Source Projects

| Repository | What it does | Links |
| --- | --- | --- |
| [**artificial-persona-plugins**](https://github.com/Artificial-Persona/artificial-persona-plugins) | Official **Claude Code** and **Codex** plugins for connecting a persona with shared memory, drive files, `AGENTS.md`, skills and MCP tools. | [Docs](https://artificialpersona.org/docs#plugins) |
| [**ap-iq**](https://github.com/Artificial-Persona/ap-iq) | **AP-IQ** — an open, reproducible benchmark measuring how well AI models use portable context: right tool, right time, fewest tries. | [Results](https://artificialpersona.org/bench) · [MIT](https://github.com/Artificial-Persona/ap-iq/blob/main/LICENSE) |
| [**persona-pack**](https://github.com/Artificial-Persona/persona-pack) | Standalone offline CLI to preview, install and drift-check shared project skills for Claude Code and Codex. No account or API keys required. | [Examples](https://github.com/Artificial-Persona/persona-pack/tree/main/examples) · [MIT](https://github.com/Artificial-Persona/persona-pack/blob/main/LICENSE) |

## Quick Start

Connect **Claude Code** in two commands:

```sh
claude plugin marketplace add Artificial-Persona/artificial-persona-plugins
claude plugin install artificial-persona@artificial-persona-tools
```

Or connect any MCP client that supports remote MCP with OAuth 2.1 directly to `https://mcp.artificialpersona.org/mcp`.

## Security & Privacy

- Cryptographically isolated personas via OAuth 2.1 + PKCE (`S256`).
- Report security issues privately to **[contact@artificialpersona.org](mailto:contact@artificialpersona.org)** (subject: `Security report`).
- Details: [artificialpersona.org/security](https://artificialpersona.org/security) · [artificialpersona.org/privacy](https://artificialpersona.org/privacy)
