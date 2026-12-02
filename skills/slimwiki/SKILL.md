---
name: slimwiki
description: Read, search, create and edit pages in the user's SlimWiki wikis. Use when the user asks to find, read, summarise, add or update content in SlimWiki, or mentions their wiki, knowledge base or a SlimWiki page.
---

# SlimWiki

SlimWiki is a wiki for teams. This skill lets you read and search the
wikis and pages the user has access to, create new pages, and edit
existing ones.

## The tools

This plugin connects the SlimWiki MCP server (`https://api.slimwiki.com/mcp`),
which offers the tools `whoami`, `list_accounts`, `list_wikis`,
`list_pages`, `search_pages`, `get_page`, `create_page`, `update_page`,
`archive_page` and `restore_page`. Use only these tools to work with
SlimWiki. They act as the signed-in user, with that person's permissions.

If the tools are not available or every call fails with `unauthorized`,
ask the user to connect SlimWiki (sign in and approve the connection in
the browser). Do not ask the user to paste an API key or password into
the conversation.

## How SlimWiki is organised

An **account** (workspace) contains **wikis**; a wiki contains **pages**
arranged in a tree. Everything is addressed by ID.

To find a page you usually go: list accounts → list wikis in the account
→ search or list pages in the wiki → get the page.

## What you can do

| Task | Tool |
|---|---|
| Check the connection | `whoami` |
| List accounts | `list_accounts` |
| List wikis in an account | `list_wikis` |
| List pages in a wiki | `list_pages` |
| Search pages in a wiki | `search_pages` |
| Read a page with its content | `get_page` |
| Create a page | `create_page` |
| Rename a page or replace its content | `update_page` |
| Archive a page | `archive_page` |
| Restore an archived page | `restore_page` |

Lists return `{ "object": "list", "data": [...], "has_more": true|false }`.
Page lists also return `page`, `page_size` and `total`; ask for the next
page with `page=2`. Lists and search results do not include page content:
get the page to read it.

## Editing a page

`update_page` takes a new `title`, new `content`, or both. **New content
replaces the whole page body.** To edit a page:

1. Get the page and keep its `content`.
2. Change only what the user asked for: add, edit or remove blocks.
3. Send the whole edited `content` back, including every block you did
   not change. A block you leave out is deleted.

People with the page open see the edit live. The previous content is
saved in the page history as a version named "Before API edit", so the
user can undo it. Archived pages can't be edited; restore them first.

## What you cannot do

- **Delete a page permanently.** None of the tools does that. Archive the
  page instead; archived pages can be restored.
- **Anything the user cannot do themselves.** You act as the user. A
  connection approved for reading only cannot create, edit or archive
  pages.

## Writing page content

`content` is a JSON array of nodes, not Markdown and not HTML. Each node
has a `type` and, depending on the type, `attrs`, `content` (child
nodes), `text` and `marks`.

```json
[
  { "type": "paragraph", "content": [
    { "type": "text", "text": "Steps we follow for " },
    { "type": "text", "text": "every", "marks": [{ "type": "bold" }] },
    { "type": "text", "text": " release." }
  ]},
  { "type": "heading", "attrs": { "level": 2 },
    "content": [{ "type": "text", "text": "Before the release" }] },
  { "type": "bulletList", "content": [
    { "type": "listItem", "content": [
      { "type": "paragraph", "content": [{ "type": "text", "text": "Update the changelog" }] }
    ]}
  ]}
]
```

Block nodes: `paragraph`, `heading` (`attrs.level` 1–3), `bulletList` and
`orderedList` (containing `listItem`), `taskList` (containing `taskItem`,
`attrs.checked`), `blockquote`, `codeBlock` (`attrs.language`),
`horizontalRule`, `table` → `tableRow` → `tableHeader` / `tableCell`.

Text goes in `{ "type": "text", "text": "…" }` nodes. Formatting is a
list of `marks` on a text node: `bold`, `italic`, `underline`, `strike`,
`code`, and `link` with `attrs.href`.

Rules:

- Do not repeat the page title as a first heading; SlimWiki shows the
  title above the content.
- A list item contains blocks (normally one `paragraph`), not text.
- A table cell contains blocks (normally one `paragraph`), not text.
- To format part of a sentence, split it into several text nodes.

## When something fails

Errors look like `{ "error": { "code": "…", "message": "…" } }`.

- `unauthorized`: the connection is missing, revoked or expired. Ask the
  user to reconnect SlimWiki; do not retry.
- `insufficient_scope`: the connection is read-only. Tell the user.
- `not_found`: the ID is wrong, or the user cannot see it.
- `invalid_request`: fix the fields listed in `error.details` and retry.
- `rate_limited`: wait the number of seconds in `Retry-After`, then retry.

## Good practice

- Before creating a page, search the wiki for an existing page on the
  same subject and tell the user if you find one.
- After creating a page, give the user its title and ID.
- Never update a page from memory or from a search result: get it first.
- After editing a page, tell the user what you changed and that the
  previous version is in the page history.
- Confirm with the user before archiving anything they did not name.
