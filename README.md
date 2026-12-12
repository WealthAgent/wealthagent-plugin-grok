# WealthAgent for Grok

See the [usage guide](grok/README.md) for eligibility, data sharing and
examples. Grok Build uses the native manifest and remote endpoint in this directory. A configured release is required for sign-in. Hosted Grok connects to the service directly and does not install the Build plugin.

## Validate the public files

Use Node.js 26.8.2 and Task 3.53.1. Run `task verify` in this repository.
The tests run offline without an account, network services or an adjacent
checkout. The publisher manages authentication, submission and review
separately. Keep those materials out of this repository.

## Refresh the workflows

The MCP server owns the seven skills and the tool reference. Review the
eight Markdown files before updating the export SHA-256 in `scripts/skills.mjs`.
Import only the reviewed export. Keep changes out of generated files.

```sh
task skills:sync -- /absolute/path/to/mcp-skills.json
task skills:check -- /absolute/path/to/mcp-skills.json
task verify
```

Copyright WealthAgent Inc. All rights reserved. The files and brand assets are proprietary.
