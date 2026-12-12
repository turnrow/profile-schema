# Working in this repository

`README.md` describes the schema, the command line and the layout; read it first.

## The code graph

A code graph is kept with the code (`docs/code-graph.md`). Every Claude Code session here has the
`code-graph` skill (pinned in `.claude/settings.json`). Build the viewer outside the repository and
never commit the generated HTML. **Descriptions change with the code:** when you change a file
described in `code-graph/curation.json`, update its entry and `curated_hash` in the same pull
request, or the `code-graph` CI job reports it stale.
