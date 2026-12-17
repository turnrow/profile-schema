# The code graph

Written for anyone, person or agent, changing the library or the command line.

A code graph of this repository is kept with it, using [Turnrow Code Graph](https://github.com/turnrow/code-graph).
Its structure is extracted from the JavaScript on every build. What the riskiest files mean is
written in `code-graph/curation.json` by someone who read them: today the four modules that decide
who sees a person's record and who may change it (`lib/audience.mjs`, `lib/release.mjs`,
`lib/writeback.mjs` and `lib/directory/api.mjs`).

## Lanes

`code-graph.config.json` arranges the files in three lanes, and imports may only point down:

1. **Entry**: `bin/`, `index.mjs` and `scripts/`.
2. **Directory and org chart**: `lib/directory/` and `lib/orgchart/`.
3. **Library**: the rest of `lib/`.

## Building the viewer

The plugin is pinned in `.claude/settings.json`, so a Claude Code session here has the
`code-graph` skill. Build the viewer outside the repository and open the HTML it writes:

```bash
node <code-graph>/skills/code-graph/scripts/cli.mjs build --config code-graph.config.json --out /tmp/profile-schema-graph
```

Never commit the generated HTML.

## Descriptions change with the code

Each description carries the `curated_hash` (git blob hash) of the file it describes. When you
change a described file, update its entry and its hash (`git hash-object <file>`) in the same pull
request. Otherwise the `code-graph` job in `code-graph.yml` reports it stale. The job also fails when a
gotcha's `where` no longer appears at or above the line it cites.

To move the pin, change the SHA in `.claude/settings.json` and both places in `code-graph.yml` together.
