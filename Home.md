**agentux-core** is AgentUX's engine: **agentuxd**, the daemon that runs coding agents through pipelines in git worktrees, **aux**, its command line, and the **node gateway** that connects a machine to AgentUX Command. It is written in Rust and ships as the `agentux` RPM in the AgentUX image.

For using AgentUX, see the [AgentUX wiki](https://github.com/agentux-os/agentux-os/wiki). This wiki is for understanding and changing agentux-core.

| | |
|---|---|
| [[Architecture]] | The crates, and how a run flows through them |
| [[Pipelines]] | `agentux.yaml`, roles, steps, loops, the built-in pipeline |
| [[Harnesses]] | How agents are started, sign-in detection, keys, usage limits, stalled turns |
| [[API]] | agentuxd's JSON-RPC socket API, in short |
| [[Node Gateway\|Node-Gateway]] | Reporting to Command, commands, policy, enrollment and pinning |
| [[Provisioning]] | `aux provision` |
| [[Development]] | Building, testing, CI and releases |

Reference documents in the repository: [`docs/api.md`](https://github.com/agentux-os/agentux-core/blob/main/docs/api.md), [`docs/gateway.md`](https://github.com/agentux-os/agentux-core/blob/main/docs/gateway.md), [`docs/provision.md`](https://github.com/agentux-os/agentux-core/blob/main/docs/provision.md).
