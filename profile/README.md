# kubabureau

kubabureau is the software bureau of [Boho Kuba](https://github.com/bohokuba). It publishes the tools it works with, under the MIT licence.

The two tools give an AI agent a memory that a person can read, check and correct: folders of plain markdown notes on your own machine.

```mermaid
flowchart LR
    you(["You"])
    subgraph cc["Claude Code"]
        sodan["Sodan<br/>rules, decision journal,<br/>review panel, interview"]
    end
    subgraph tool["kbdd"]
        mcp["MCP server<br/>refuses a write that breaks<br/>the rules of the base"]
        cli["CLI<br/>kbdd check, kbdd build"]
        page["Local page<br/>map and reader"]
    end
    bases[("Your bases<br/>folders of markdown notes")]
    you --> sodan
    you --> cli
    you --> page
    sodan --> mcp
    mcp --> bases
    cli --> bases
    page --> bases
```

## kbdd

Knowledge bases in plain markdown. A base is a folder of notes that declares its own rules: which folders hold knowledge, which note types exist, what a note must carry. kbdd gives that folder three things:

- a CLI that checks it: a broken link, an undeclared type or a diagram out of step with its data fails `kbdd check`;
- a local page that shows it as a map with a reader;
- an MCP server, the way an AI agent such as Claude Code reaches a tool, that lets the agent read and write notes and refuses a write that breaks the rules before the file changes.

kbdd runs on your machine. It calls no model and needs no account or API key. The server answers only on `127.0.0.1` unless you tell it otherwise.

```bash
npm i -g @kubabureau/kbdd             # the kbdd command
kbdd init ~/notes --name my-notes     # an empty folder becomes a base
kbdd serve                            # then open http://127.0.0.1:4321/
```

It needs Node 22.18 or newer.

[Repository](https://github.com/kubabureau/kbdd) · [npm](https://www.npmjs.com/package/@kubabureau/kbdd) · MIT

## Sodan

A plugin for Claude Code that brings a way of working with an agent. It keeps a journal of the decisions you take in your own kbdd bases, reads them before it advises, convenes a panel of critics and a judge on a hard text or decision, and starts with a short interview so the agent knows who it works with. Nothing is written to a base without your "yes".

```text
/plugin marketplace add kubabureau/claude-plugins
/plugin install sodan@kubabureau
/sodan:setup
```

Setup is written for macOS and needs Claude Code 2.1.271 or later. It shows what it would change on the computer and changes it only at your "yes".

[Repository](https://github.com/kubabureau/sodan) · MIT

## Claude Code plugins

[claude-plugins](https://github.com/kubabureau/claude-plugins) is the marketplace of the bureau's Claude Code plugins. Add it once and install any plugin from it as `<plugin>@kubabureau`.

## Contact

bureau@kuba.house

A fault or a question about a tool goes to the issues of its repository.
