# Wunderlust

Hand-picked creative cards for your AI agent: award-winning sites, motion and animation libraries, 3D and WebGL tools, UI components, inspiration galleries, AI tools and coding skills. Every card is written up by hand, with the one idea worth exploring in it, its caveats and the official link.

This plugin adds two things to Claude Code and Codex:

- **The Wunderlust connector** (`https://wunderlust.xyz/api/mcp`): search the stash, read a card, find similar ones, get a random selection, show chosen cards in the chat, list the categories and patterns, and read a shared collection or public profile. Public reads need no account or key.
- **The `wunderlust` skill**: tells your agent when to look in Wunderlust and how to present what it finds. Its old name, `wunderlust-references`, still works.

## Install

### Claude Code

```
/plugin marketplace add wunderlustxyz/wunderlust
/plugin install wunderlust@wunderlust
```

Then restart Claude Code (or run `/reload-plugins`) and ask: *"Find award-winning sites with scroll-driven storytelling."*

### Codex

```
codex plugin marketplace add wunderlustxyz/wunderlust
codex plugin add wunderlust@wunderlust
```

Then start a new Codex session and ask: *"Which React animation library should I use for page transitions?"* You can also install it from Plugins in the ChatGPT desktop app.

### ChatGPT

Open [Wunderlust in the ChatGPT plugins directory](https://chatgpt.com/plugins/plugin_asdk_app_6af5e06ca1508191bf6a285e7ffb92c4) and click **Install plugin**.

### From a terminal, for both

```
claude plugin marketplace add wunderlustxyz/wunderlust && claude plugin install wunderlust@wunderlust
codex plugin marketplace add wunderlustxyz/wunderlust && codex plugin add wunderlust@wunderlust
```

### Any other AI app

Add `https://wunderlust.xyz/api/mcp` as a remote MCP server (Streamable HTTP, no auth). Step-by-step guides for Claude, ChatGPT, Cursor, VS Code and more: [https://wunderlust.xyz/connect](https://wunderlust.xyz/connect).

## Tools

| Tool | What it does |
|---|---|
| `search_references` | Search with fit labels, category, tags, patterns, picks, kind, sector, tone, sort, since and cursor |
| `get_references` | Full write-up of up to 20 cards by id. Design cards also say why the idea works and what to watch out for; skill and agent cards say what Wunderlust checked (what the tool can touch and what it needs); detail "kit" returns the Build Kit of a site card |
| `similar_references` | Cards similar to one you name |
| `random_references` | A random selection, for open-ended inspiration |
| `show_references` | Shows chosen cards in the chat with cover and preview video (apps that support it) |
| `list_facets` | Filter ids, rules, counts, sector page coverage and catalog freshness |
| `get_collection` | A collection someone shared from Wunderlust |
| `get_examples` | Design examples with fit labels, why, avoid and available approximate design tokens |
| `search` | Compact citation results, only strong or partial matches |
| `fetch` | Full card Markdown for citation |
| `get_profile` | Public page data visible to a signed-out visitor |
| `list_my_collections` | Personal link: collections and My stash |
| `save_references` | Personal link: add cards and notes when saving is on |

Public reads need no key. Personal links can add cards when saving is on. Fair use: 600 units per hour per network. A public profile costs 5 units without cache, 1 with cache (60 seconds, at most 200 handles).

## Links

- Website: https://wunderlust.xyz
- Docs: https://wunderlust.xyz/connect
- Privacy: https://wunderlust.xyz/privacy
- Terms: https://wunderlust.xyz/terms
- Support: hello@wunderlust.xyz

## License

MIT for the files in this repository. The sites, skills and tools in the cards belong to their makers.
