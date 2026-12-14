# Wotsy MCP Server

Official remote **Model Context Protocol (MCP)** server for **[Wotsy — World Made Interesting](https://wotsy.com/)**.

Query verified school textbook chapter lists (transcribed from official board sources), read original chapter articles in Markdown, find where science topics are taught across curricula, and retrieve embeddable 3D interactive science simulations.

- **Homepage:** [https://wotsy.com](https://wotsy.com)
- **Live MCP Endpoint (Streamable HTTP, JSON-RPC 2.0):** `https://wotsy.com/mcp`
- **SEP-1649 Server Card:** [https://wotsy.com/.well-known/mcp/server-card.json](https://wotsy.com/.well-known/mcp/server-card.json)
- **Documentation / Overview (`llms.txt`):** [https://wotsy.com/llms.txt](https://wotsy.com/llms.txt)
- **Authentication:** None (public read-only server)

## Quick Connect

Add Wotsy's remote MCP server to any Streamable HTTP MCP client (Claude Desktop, Cursor, VS Code, Windsurf, etc.):

```json
{
  "mcpServers": {
    "wotsy": {
      "url": "https://wotsy.com/mcp"
    }
  }
}
```

## Available Tools

| Tool | Description |
| --- | --- |
| `search_countries_and_boards` | Search countries and education boards with verified textbook chapter lists. |
| `get_curriculum_chapters` | List verified textbook chapters (number, official title, textbook metadata, and official source citation) for a covered country, board, and class. |
| `get_chapter_encyclopedia` | Fetch the written chapter article (summary, sections, and FAQs) for a covered textbook chapter. |
| `where_is_topic_taught` | Find every verified textbook chapter that teaches a given 3D interactive topic (e.g. `animal-cell`, `human-heart`, `plant-cell`, `atom`, `digestive-system`, `solar-system`, `respiratory-system`, `mirrors-lenses`). |
| `list_3d_interactives` | List Wotsy's interactive 3D science models with page URLs and iframe embed URLs. |

## Resources

- `wotsy://llms.txt` — Wotsy overview in Markdown
- `wotsy://interactives/catalog` — 3D interactive models catalog (JSON)
- `wotsy://countries/index` — Covered countries and boards index (JSON)
