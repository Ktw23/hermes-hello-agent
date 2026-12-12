# hermes-hello-agent

A tiny, friendly test agent for [Hermes Agent](https://github.com/NousResearch/hermes-agent), shipped as a profile
distribution. It ships only a personality (`SOUL.md`): no plugins, no hooks, no MCP servers, no settings, nothing that runs code.

Use it to try installing a downloaded agent end to end:

```bash
hermes profile install https://github.com/Ktw23/hermes-hello-agent --name hello
```

Branches `ask` and `block` hold deliberately suspicious variants (a `plugins/` folder, a pre-approved shell-hooks file) for
testing agent checkers. Never install those branches.
