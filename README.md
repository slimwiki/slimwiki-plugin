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
- **Edits replace content.** `update_page` replaces a page's whole body,
  and the tool is marked as destructive. Anyone with the page open sees the change live. Before the change,
  SlimWiki saves the old content in the page history as "Before API edit",
  where you can restore it.
- **No permanent delete.** No tool deletes a page. The assistant can
  archive a page, and archived pages can be restored.
- **Rate limit.** 120 requests per minute per connection.

## What the plugin runs and sends

- **Nothing runs on your machine.** The plugin is a skill (instructions for
  the assistant) and the address of SlimWiki's hosted MCP server. The skill
  only uses the MCP tools above; it runs no commands and reads no files or
  environment variables.
- **It talks only to SlimWiki.** Every tool call is an HTTPS request to
  `https://api.slimwiki.com/mcp`, made as you, with the access you approved
  when signing in. It sends what the tool needs: IDs, a search query, and
  the title and content of pages you ask it to create or edit. The plugin
  itself sends nothing anywhere else.
- **What SlimWiki keeps.** Pages you create or edit are saved in your wiki
  (with their previous version in the page history). SlimWiki's handling of
  your data is described in its [privacy policy](https://slimwiki.com/privacy).
- **Revoking.** Profile → Connections → Connected apps on slimwiki.com lists
  every assistant you connected; revoke one to sign it out straight away.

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
