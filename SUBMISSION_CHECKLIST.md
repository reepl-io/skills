# Reepl Skill -- Submission Checklist

Tracking all platforms where the Reepl skill/MCP server has been or should be submitted.

## Completed (automated)

| Platform | Status | Link |
|----------|--------|------|
| ClawhHub | Published v1.2.0 | https://clawhub.ai/abhibavishi/reepl |
| GitHub (skills.sh) | Pushed | https://github.com/reepl-io/skills |
| skills.sh | Auto-indexed from GitHub | https://skills.sh/reepl-io/skills/reepl |
| SkillsMP | Auto-indexed (2+ stars) | https://skillsmp.com (check after next crawl) |
| Cline MCP Marketplace | Issue submitted | https://github.com/cline/mcp-marketplace/issues/609 |
| mcp.so | Issue submitted | https://github.com/chatmcp/mcpso/issues/450 |
| punkpeye/awesome-mcp-servers | PR #1932 | https://github.com/punkpeye/awesome-mcp-servers/pull/1932 |
| travisvn/awesome-claude-skills | PR #113 | https://github.com/travisvn/awesome-claude-skills/pull/113 |
| VoltAgent/awesome-agent-skills | PR #84 | https://github.com/VoltAgent/awesome-agent-skills/pull/84 |
| rohitg00/awesome-claude-code-toolkit | PR #1 | https://github.com/rohitg00/awesome-claude-code-toolkit/pull/1 |
| ComposioHQ/awesome-claude-skills | PR #178 | https://github.com/ComposioHQ/awesome-claude-skills/pull/178 |
| hesreallyhim/awesome-claude-code | Issue #679 (PR auto-closed, resubmitted via issue template) | https://github.com/hesreallyhim/awesome-claude-code/issues/679 |
| anthropics/skills | PR #370 | https://github.com/anthropics/skills/pull/370 |
| VoltAgent/awesome-openclaw-skills | PR #85 | https://github.com/VoltAgent/awesome-openclaw-skills/pull/85 |
| github/awesome-copilot | PR #695 | https://github.com/github/awesome-copilot/pull/695 |

## Auto-indexed (no action needed)

| Platform | Status | Link |
|----------|--------|------|
| Glama | Auto-indexed from GitHub | https://glama.ai/mcp/servers (check listing) |

## Manual -- Abhi to do

### npm publish (unlocks Official MCP Registry)

- [ ] **npm** -- Publish the MCP server package to npm
  - This is a prerequisite for the Official MCP Registry submission below
  - Publish as `@reepl/mcp-server` or similar

### MCP Server Directories (submit forms)

- [ ] **PulseMCP** -- https://www.pulsemcp.com/use-cases/submit
  - Name: Reepl
  - Description: LinkedIn content management MCP server -- 18 tools for drafts, publishing, scheduling, voice profiles, contacts, collections, templates, and AI image generation
  - URL: https://mcp.reepl.io
  - GitHub: https://github.com/reepl-io/skills

- [ ] **mcpservers.org** -- https://mcpservers.org/submit
  - Same info as above

- [ ] **LobeHub MCP Marketplace** -- https://lobehub.com/mcp (click "Submit MCP")
  - Same info as above

- [ ] **MCP Market** -- https://mcpmarket.com (submit via website)
  - Same info as above

- [ ] **MCP Server Finder** -- https://www.mcpserverfinder.com (submit via website)
  - Same info as above

- [ ] **mcpservers.com** -- https://mcpservers.com (submit via website)
  - Same info as above

- [ ] **mcp-awesome.com** -- https://mcp-awesome.com (submit via website)
  - Same info as above

- [ ] **MCP Server Space** -- https://mcpserver.space (submit repo link)
  - Same info as above

- [ ] **MCP Server Directory** -- https://www.mcpserver.directory (submit via website)
  - Same info as above

### Skill Directories (submit forms)

- [ ] **agentskill.sh** -- https://agentskill.sh (submit form)
  - Name: Reepl - LinkedIn Content Creation
  - GitHub: https://github.com/reepl-io/skills

- [ ] **agent-skills.md** -- https://agent-skills.md (click Submit in header, paste GitHub URL)
  - URL: https://github.com/reepl-io/skills

- [ ] **Skills Directory** -- https://www.skillsdirectory.com (submit form)
  - Same info as above

### Smithery (needs auth)

- [ ] **Smithery** -- https://smithery.ai
  - Go to https://smithery.ai and sign in
  - Publish as external MCP server with URL: https://mcp.reepl.io/mcp
  - Or via CLI after login: `npx @smithery/cli publish --name "@reepl/linkedin" --url "https://mcp.reepl.io/mcp" --transport shttp`

### Anthropic Official Plugin Directory

- [ ] **Anthropic Plugin Directory** -- https://clau.de/plugin-directory-submission
  - Submit reepl-io/skills as a Claude Code plugin

### Official MCP Registry

- [ ] **Official MCP Registry** -- https://registry.modelcontextprotocol.io
  - Requires publishing to npm first, then: `mcp-publisher init` + `mcp-publisher publish`
  - Guide: https://github.com/modelcontextprotocol/registry/blob/main/docs/guides/publishing/publish-server.md

### Launch Platforms (free)

- [ ] **Product Hunt** -- https://www.producthunt.com
  - Launch "Reepl MCP Server" as a product
  - Category: Developer Tools / AI
  - Tagline: "AI-powered LinkedIn content management for Claude Code"

- [ ] **Hacker News (Show HN)** -- https://news.ycombinator.com/submit
  - Title: "Show HN: Reepl -- LinkedIn content management via MCP for Claude Code"
  - URL: https://github.com/reepl-io/skills

- [ ] **Dev.to (article)** -- https://dev.to
  - Write a short article: "How I built an MCP server for LinkedIn content management"
  - Link to GitHub repo and reepl.io

- [ ] **Futurepedia** -- https://www.futurepedia.io/submit-tool
  - Submit Reepl as an AI tool (free tier available)

## Copy-paste description for all forms

**Short description (1 line):**
LinkedIn content management -- create drafts, publish and schedule posts, manage voice profiles, browse collections and templates, and generate AI images.

**Full description:**
Reepl is an AI-powered LinkedIn content management platform. The MCP server exposes 18 tools for managing LinkedIn content from any AI assistant:

- Draft management (create, read, update, delete)
- Publishing (publish directly or schedule for later)
- Voice profiles (read and update writing style patterns)
- Library (collections, saved posts, templates)
- Contacts (saved LinkedIn contacts and lists)
- AI image generation (8 styles via Google Gemini)

Website: https://reepl.io
MCP endpoint: https://mcp.reepl.io/mcp?key=YOUR_API_KEY
GitHub: https://github.com/reepl-io/skills
ClawhHub: npx clawhub@latest install reepl
skills.sh: npx skills add reepl-io/skills
