<p align="center">
  <img src="assets/prettysmart-banner.svg" width="640" alt="PrettySmart">
</p>

Open source tools for responsible AI maximalists looking to get the most out of their agents.

- **awman** runs code agents you already use, such as Claude Code, Codex or OpenCode, as multi-agent workflows.
- **aw** is an agent harness you assemble from hot-swappable parts, for building an agent of your own.

## <img src="assets/awman-favicon.svg" width="28" height="28" align="absmiddle" alt=""> awman - agent workflow manager

A workspace and orchestrator for multi-agent workflows, installed as a single Rust binary.

Give it a task and a leader agent designs a workflow for it, or define the steps yourself. awman validates the workflow, then runs each agent in a container or microVM with your workspace mounted. Steps can use different agents or models for implementation, review and verification, share context with each other, run tests, open a PR and wait for CI.

Use it from the CLI, the TUI or the API, on your laptop, server, cluster or homelab.

[Repository](https://github.com/prettysmartdev/awman) · [prettysmart.dev/awman](https://prettysmart.dev/awman)

## <img src="assets/aw-favicon.svg" width="28" height="28" align="absmiddle" alt=""> aw - hot-swappable agent harness

An agent harness (agent-wasm) built on WebAssembly (WASI 0.3). Each part, such as the agent loop, model client, tools and context builder, is an individually sandboxed component you can reorder, stack or replace, even mid-session.

No component gets file access, network access, env vars or processes unless you grant it. To make an agent that does something unusual, such as calling one internal API or using a model nothing else supports, you write or swap one small component and keep the rest.

[Repository](https://github.com/prettysmartdev/aw) · [prettysmart.dev/agent-wasm](https://prettysmart.dev/agent-wasm)

## More

[prettysmart.dev](https://prettysmart.dev) · [Blog](https://blog.cohix.network)
