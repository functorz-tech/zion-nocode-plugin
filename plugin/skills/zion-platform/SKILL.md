---
name: zion-platform
description: >-
  Orientation and entry point for working on a Zion project. Load first for any Zion app task — designing or changing the data model, UI, server-side action flows, permissions, payments, or data bindings, or reading runtime logs — then follow it to the right capability. For Zion projects only; not generic programming help.
---

# Zion platform orientation

At the start of a session, identify the active project and pin it:

```bash
npx -y zion-mcp@2.9.0 projects search --projectName "My App"
npx -y zion-mcp@2.9.0 project set-current --projectExId <exId>
npx -y zion-mcp@2.9.0 schema load
```

If a command reports that you are not authenticated and no browser on this machine can complete the login, as on a remote or cloud agent, run `npx -y zion-mcp@2.9.0 login --device`, pass the user the link and code it prints, and run `npx -y zion-mcp@2.9.0 login --device --wait` once they approve.

**Agent files** are the project's persistent notes, shared with its built-in AI assistant and stored on the platform, not on this machine. `project set-current` prints the project's `AGENTS.md` files and an index of every file, and `agent-files snapshot` prints them again. Read and change them with `agent-files read|write|edit|list|grep|rename|delete` (`agent-files <verb> --help` lists each verb's flags): `/project/...` is shared with every collaborator on the project, `/user/...` is private to you and follows you into all your projects.

The domain rules and CLI recipes for every capability come from the CLI itself, written for the backend it talks to, so they always match the project you are editing:

```bash
npx -y zion-mcp@2.9.0 guide             # the topics, one line each
npx -y zion-mcp@2.9.0 guide overview    # platform overview and session recipes; read it first
npx -y zion-mcp@2.9.0 guide <topic>     # one capability, e.g. schema-table, ui-component, actionflow
```

Read only the guides the task needs. `npx -y zion-mcp@2.9.0 <verb> --help` lists a verb's flags.

> **Always invoke the CLI exactly as written above** — via `npx -y zion-mcp@2.9.0` — never bare `zion-mcp`, even though `--help` prints its own name that way. The `@2.9.0` version pin runs this plugin's exact published build, so a globally-installed `zion-mcp` (or `zion`) on `PATH` can't shadow it.
