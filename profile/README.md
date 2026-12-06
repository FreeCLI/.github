<p align="center">
  <img src="assets/logo-mark.svg" width="160" height="160" alt="FreeCLI" />
</p>

---

<p align="center">
FreeCLI publishes a family of open specs for command-line tools and shells. Each spec is named for what it does, such as the FreeCLI Help Protocol and the FreeCLI Command Namespace, and works in the shells people already use. <a href="https://freecli.org/">freecli.org</a> · <a href="https://docs.freecli.org/">docs.freecli.org</a> · <a href="https://github.com/FreeCLI">GitHub</a>
</p>

<p align="center">
<a href="https://github.com/FreeCLI/plush">Plus Shell</a> (<code>plush</code>) is the FreeCLI reference shell — <a href="https://plush.freecli.org/">plush.freecli.org</a>.
</p>

---

### Projects

| Repo | Role |
| --- | --- |
| [plush](https://github.com/FreeCLI/plush) | Plus Shell — reference shell runtime |
| [prohelp](https://github.com/FreeCLI/prohelp) | Progressive &amp; professional help for CLIs |
| [command-namespace](https://github.com/FreeCLI/command-namespace) | Hierarchical command namespace spec and libraries |
| [shell-architecture](https://github.com/FreeCLI/shell-architecture) | Shell architecture thesis and specs |
| [shell-framework](https://github.com/FreeCLI/shell-framework) | Modular shell extension host |
| [prohelp-cli](https://github.com/FreeCLI/prohelp-cli) | CLI framework bridges for Prohelp |
| [info](https://github.com/FreeCLI/info) | Modern GNU Info–style reader (TUI) |
| [terminal-gui-prompts](https://github.com/FreeCLI/terminal-gui-prompts) | TTY prompts that can promote to native GUI dialogs |
| [config-lifecycle](https://github.com/FreeCLI/config-lifecycle) | Classify and alert on CLI config keys |
| [install](https://github.com/FreeCLI/install) | Resolver-style install front door |
| [isolate](https://github.com/FreeCLI/isolate) | Isolation levels: overlay, fence, partition, guest |
| [about](https://github.com/FreeCLI/about) | Orient: OS, shell, and environment (Cosmopolitan APE) |
| [name](https://github.com/FreeCLI/name) | Inspect the command namespace |
| [versions](https://github.com/FreeCLI/versions) | Universal version manager |
| [shell-context](https://github.com/FreeCLI/shell-context) | Persistent shell context negotiation (SDL) |
| [nu-emit](https://github.com/FreeCLI/nu-emit) | Structured rows (JSONL) for Nushell-friendly CLIs |
| [nu-require](https://github.com/FreeCLI/nu-require) | Require Nushell as host for tailored CLIs |
| [project-map](https://github.com/FreeCLI/project-map) | Detect stacks and classify files in a tree |
| [open-terminal](https://github.com/FreeCLI/open-terminal) | Decoupled terminal host (scaffold) |
| [terminal](https://github.com/FreeCLI/terminal) | Fork of Windows Terminal with shell-host additions |

### Related projects

| Project | Role |
| --- | --- |
| [FreeCLI](https://freecli.org/) · [Docs](https://docs.freecli.org/) · [GitHub](https://github.com/FreeCLI) | Shell/CLI specs, SOS, entrypoint honesty |
| [HCI Nerdz](https://hci-nerdz.github.io/) · [Docs](https://hci-nerdz.github.io/docs/) · [GitHub](https://github.com/HCI-Nerdz) | HCI / UI / UX surfaces (sibling — not shell) |
| [DevCentr](https://devcentr.org/) · [Docs](https://docs.devcentr.org/) · [GitHub](https://github.com/dev-centr) | Environments, orchestration, Toolchain Management |
| [dlang-supplemental](https://github.com/dlang-supplemental) | D libraries and tooling we lean on |

FreeCLI works alongside [DevCentr](https://github.com/dev-centr) (environments and orchestration) and [HCI Nerdz](https://github.com/HCI-Nerdz) (HCI and UI) as sibling orgs — separate projects, shared goals. For how shells fit the stack, see [Shell pains](https://docs.freecli.org/shell-architecture/entrypoint-dispatch.html) and DevCentr’s [Toolchain Management Pattern](https://docs.devcentr.org/general-knowledge/explanation/infrastructure/toolchain-management.html).