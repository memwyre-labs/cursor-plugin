# Memwyre for Cursor

Persistent shared memory for Cursor — recall past architectural decisions, engineering conventions, synced documentation, and active workspace facts across sessions over OAuth 2.1 Streamable HTTP MCP.

## Overview

Connecting **Memwyre** to Cursor gives every chat and agent session access to your persistent Memwyre Vault without copying context between tools or committing scratch notes into repositories.

### What's Included

- **Remote MCP Server (`mcp.json`)**: Connects directly to `https://api.memwyre.tech/mcp` with Clerk OAuth 2.1 + PKCE (`search_memwyre`, `save_memory`, `list_memories`, `get_document`, `get_inbox`, `approve_memory`, `update_memory`, `discard_memory`, `delete_memory`, `search_by_date`, `get_all_tags`, `generate_prompt`, plus MCP Resources & Prompts).
- **Rules (`rules/memwyre-vault.mdc`)**: Guides Cursor to check Memwyre before architectural changes, verify memories against live code, and never persist secrets.
- **Skills (`skills/`)**: `memwyre-search`, `memwyre-save`, `memwyre-status`, `memwyre-inbox`.
- **Subagent (`agents/context-gatherer.md`)**: Deep multi-angle vault search synthesis before major changes.
- **Commands (`commands/`)**: `/memwyre-recall` and `/memwyre-save`.

## Installation & Setup

1. Install **Memwyre** from the Cursor Marketplace (or add `memwyre-labs/cursor-plugin` as a plugin repository).
2. When Cursor prompts for MCP authentication on first tool use, click **Connect** and sign in to your Memwyre account (`app.memwyre.tech`).
3. This Cursor plugin is available at no additional cost through the Cursor Marketplace.

## Privacy, Terms & Support

- **Website:** https://memwyre.tech
- **Documentation:** https://docs.memwyre.tech
- **Privacy Policy:** https://memwyre.tech/privacy-policy
- **Terms of Use:** https://memwyre.tech/terms
- **Support:** https://memwyre.tech/support · `support@memwyre.tech`

Memwyre does not sell user content or use Workspace/Plugin data to train AI or ML models.

## License

Apache-2.0 — see [LICENSE](LICENSE).
