# tai42-claude-plugin

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

The Claude Code plugin for [tai42](https://tai42.ai). It connects Claude Code to the MCP
endpoint of your tai42 deployment, so Claude can use the deployment's tools.

## Install

In Claude Code:

```text
/plugin install tai42 --marketplace tai42ai/tai42-claude-plugin
```

Claude Code asks for two options:

| Option | What to enter |
| --- | --- |
| `Server address` | The MCP endpoint of your deployment, for example `https://tai.example.com/mcp` |
| `API key` | An API key of your deployment; leave it empty if you have none |

To change them later, run `/plugin configure tai42@tai42-claude-plugin`.

## Connect

- **With an API key**, Claude Code is connected; there is nothing more to do.
- **Without a key**, sign in in the browser, on a deployment that offers it: run `/mcp`, open
  `plugin:tai42:tai42` and choose `Authenticate`. Sign in on the page that opens, then approve
  the connection.
- **With access control off** on the deployment, neither a key nor a sign-in is needed.

By key or by sign-in, your role on the deployment must allow the MCP endpoint: `admin` and
`editor` do, `viewer` does not.

## What is sent where

The plugin runs no program of its own; it declares one MCP server, `tai42`.

- Your API key and every MCP request go to the server address you entered, and to where that
  address redirects them.
- Without a key, the sign-in goes to your deployment's own sign-in page, or to the external
  issuer your deployment names. That issuer never receives an API key.

## License

Apache-2.0. See [LICENSE](LICENSE).
