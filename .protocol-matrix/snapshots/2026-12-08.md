# ACP Protocol Adaptation Matrix — 2026-12-08

_Generated at 2026-12-08T16:39:55+00:00_

- Agents in report: **2**
- Probed this run: **2**
- Reused unchanged versions: **0**
- `initialize` success: **2**
- `session/new` returned `auth_required`: **1**

Legend: `Capabilities` lists the capabilities advertised in the `initialize` response via `agentCapabilities` and `sessionCapabilities`.

```text
Agent             Version  Dist    Init  Auth      Capabilities                                           
----------------  -------  ------  ----  --------  -------------------------------------------------------
deepseek-harness  0.2.1    npx     ok    terminal  session/list, session/resume                           
traecli           0.218.0  binary  ok    agent     loadSession, session/list, session/fork, session/resume
```

## Method Probe Summary

| Method | Supported | Auth Required | Method Not Found | Other |
| --- | ---: | ---: | ---: | ---: |
| `session/list` | 1 | 1 | 0 | 0 |
| `session/fork` | 0 | 1 | 1 | 0 |
| `session/resume` | 1 | 1 | 0 | 0 |
| `session/stop` | 0 | 0 | 2 | 0 |
| `session/set_model` | 1 | 0 | 1 | 0 |
