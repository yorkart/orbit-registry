# ACP Protocol Adaptation Matrix — 2026-11-29

_Generated at 2026-11-29T14:12:52+00:00_

- Agents in report: **2**
- Probed this run: **2**
- Reused unchanged versions: **0**
- `initialize` success: **1**
- `session/new` returned `auth_required`: **0**

Legend: `Capabilities` lists the capabilities advertised in the `initialize` response via `agentCapabilities` and `sessionCapabilities`.

```text
Agent             Version  Dist    Init      Auth      Capabilities                
----------------  -------  ------  --------  --------  ----------------------------
deepseek-harness  0.2.1    npx     ok        terminal  session/list, session/resume
traecli           0.216.0  binary  proc_err  -         -                           
```

## Method Probe Summary

| Method | Supported | Auth Required | Method Not Found | Other |
| --- | ---: | ---: | ---: | ---: |
| `session/list` | 1 | 0 | 0 | 1 |
| `session/fork` | 0 | 0 | 1 | 1 |
| `session/resume` | 1 | 0 | 0 | 1 |
| `session/stop` | 0 | 0 | 1 | 1 |
| `session/set_model` | 0 | 0 | 1 | 1 |
