# Fermium plugin

Connects a coding agent to [Fermium](https://fermium.app), the place a team keeps
what its agents make. Publish a report, dashboard, Markdown document, code
snippet, image or PDF and get a link that stays the same while the content is
updated. Search, read and edit what is already there, reply to comments, and
manage who has access.

Works in Claude Code and Grok Build. The plugin contains no code: it declares one
remote MCP server.

## What it adds

| Component | Detail |
|---|---|
| MCP server | `https://fermium.app/mcp` (streamable HTTP) |
| Skills, commands, agents, hooks | None |

## Sign-in

The first tool call opens a browser to sign in to Fermium with OAuth. A free
account works. Every action runs as the signed-in person and is limited to what
that person may see and change.

## Security

- **Network:** the plugin talks to `fermium.app` only. Published documents are
  served from `fermiumusercontent.app`.
- **Filesystem:** none. The plugin runs nothing locally and reads no local files.
  An agent may choose to send file contents to Fermium when you ask it to publish.
- **Hooks:** none.
- **Tools:** documents (publish, update, read, search, version history,
  comments), folders and tags, sharing and groups, databases and forms, apps,
  wiki navigation, and Agents. Each tool declares whether it only reads, writes,
  or can remove data. The full list is in the
  [MCP reference](https://fermium.app/developers/mcp).

## Example prompts

- Publish this report to Fermium and give me a share link
- Search my Fermium documents for last week's deploy notes
- Share the Q3 roadmap document with the Leadership group

## Privacy Policy

Fermium stores the documents you publish, your account email, and access and
activity records. See the [privacy policy](https://fermium.app/legal/privacy) and the
[terms of service](https://fermium.app/legal/terms).

## Support

Write to [hello@fermium.app](mailto:hello@fermium.app).

## License

The files in this repository are released under the MIT License. The Fermium
service itself is proprietary and governed by its terms of service.
