<p align="center"><a href="https://inorbit.hr">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/inorbithr/.github/main/.github/assets/banner-narrow-dark.svg">
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/inorbithr/.github/main/.github/assets/banner-narrow-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/inorbithr/.github/main/.github/assets/banner-wide-dark.svg">
    <img alt="InOrbit: engineering doesn't stop at code. One workspace: people decide and approve, agents do the work, systems are built and operated" src="https://raw.githubusercontent.com/inorbithr/.github/main/.github/assets/banner-wide-light.svg" width="100%">
  </picture>
</a></p>

<p align="center">
  One workspace for people, AI agents, and the systems they build and operate.<br>
  Give agents context and memory. Coordinate their work. Control execution. Verify outcomes with evidence.
</p>

<p align="center">
  <a href="https://inorbit.hr">inorbit.hr</a> ·
  <a href="https://developers.inorbit.hr/">Developers</a> ·
  <a href="https://inorbit.hr/open-source/">Open source</a> ·
  <a href="https://status.inorbit.hr">Status</a> ·
  <a href="mailto:reach@inorbit.hr">reach@inorbit.hr</a>
</p>

---

### What InOrbit is

- **Change flow:** request or incident → plan → pull request → CI checks → approval by a
  person → merge → rollout. Each step is recorded with its evidence.
- **Interfaces:** HTTP API with server-sent events and a WebSocket stream, the `iohr`
  command line, SDKs (Rust, TypeScript, Python, Go; C# and Java from source), an MCP
  server and extensions.
- **Agent:** `dataplane` runs checks inside your network over one outbound WebSocket to
  `api.inorbit.hr`. It opens no inbound ports.
- **Status:** pre-release, with partners. SOC 2 and ISO 27001 in preparation; no audit
  completed.
- **Company:** InOrbit d.o.o., Croatia.

### Open source here

| Repository | What it is | Release |
| --- | --- | --- |
| [**ahto**](https://github.com/inorbithr/ahto) | Your coding agent knows the code before it changes it: who uses it, who wrote it and why, which tests to run. One call over MCP or SQL, on your own machine, no account and no cloud. [ahto.dev](https://ahto.dev) | [![ahto](https://img.shields.io/github/v/release/inorbithr/ahto?include_prereleases&label=ahto&color=ff9e1b)](https://github.com/inorbithr/ahto/releases) |
| [**starter-kit**](https://github.com/inorbithr/starter-kit) | Everything you need to start building with coding agents: instructions, decision records, rules, skills, specs and CI. | copy it into your project |

Both are under the Apache 2.0 licence.

### Try it

```sh
curl -fsSL https://ahto.dev/install.sh | sh    # Linux and macOS, no sudo
ahto setup                                     # connect your coding agents
ahto crawl https://github.com/golang/example   # read a repository's history
```

Or look around first in the [live demo](https://demo.ahto.dev), without an account.

Write to [reach@inorbit.hr](mailto:reach@inorbit.hr) for early access, a pilot or a
partnership. Security reports go to the contact in
[security.txt](https://inorbit.hr/.well-known/security.txt).
