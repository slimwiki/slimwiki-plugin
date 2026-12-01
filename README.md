# SlimWiki plugin

Connect your AI assistant to [SlimWiki](https://slimwiki.com), the fast,
simple wiki for teams and individuals. Your assistant can search and read
your wikis, create pages, and keep existing pages up to date.

This plugin bundles:

- **The SlimWiki MCP server** at `https://api.slimwiki.com/mcp`. It is
  hosted by SlimWiki; there is nothing to run locally.
- **The SlimWiki skill** (`skills/slimwiki/SKILL.md`), which teaches the
  assistant how SlimWiki is organised, how to write page content, and how
  to edit a page without losing what it holds.

## Connect

Install the plugin from your assistant's plugin directory, or add the MCP
server yourself:

```
https://api.slimwiki.com/mcp
```

The first time a tool is used, your assistant opens SlimWiki in the
browser. Sign in and approve the connection. You can allow reading only,
or reading and writing. Clients that can't open a browser can send a
SlimWiki API key instead (`Authorization: Bearer swk_…`); create one in
SlimWiki under Profile → API keys.

## Tools

| Tool | What it does | Access |
|---|---|---|
| `whoami` | Returns the user the connection acts as | Read |
| `list_accounts` | Lists the accounts (workspaces) you belong to | Read |
| `list_wikis` | Lists the wikis in an account | Read |
| `list_pages` | Lists the pages in a wiki, without their content | Read |
| `search_pages` | Searches the titles and content of the pages in a wiki | Read |
| `get_page` | Returns one page with its content | Read |
| `create_page` | Creates a page, optionally under another page | Write |
| `update_page` | Renames a page and/or replaces its content | Write |
| `archive_page` | Moves a page to the archive | Write |
| `restore_page` | Brings an archived page back | Write |

## What to expect

- **It acts as you.** The assistant reaches only the wikis and pages you
  can open, with your permissions. A read-only connection can't change
  anything.
- **Edits can be undone.** `update_page` replaces a page's content. Anyone
  with the page open sees the change live, and the previous content is
  kept in the page history as "Before API edit".
- **No permanent delete.** The assistant can archive a page, and archived
  pages can be restored.
- **Rate limit.** 120 requests per minute per connection.

## Example prompts

- "Find our onboarding guide and summarise it."
- "Turn these meeting notes into a new page under Team Meetings."
- "Add 'Notify the press' as the last step of the launch checklist."

## Documentation and support

- MCP server guide: https://developers.slimwiki.com/docs/mcp
- Page content format: https://developers.slimwiki.com/docs/content-format
- Privacy policy: https://slimwiki.com/privacy
- Terms: https://slimwiki.com/terms
- Support: https://slimwiki.com/support or support@slimwiki.com

## Licence

MIT. See [LICENSE](./LICENSE).
