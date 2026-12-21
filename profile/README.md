# Kuba Bureau

Open tools by Boho Kuba for working with knowledge and AI agents.

## kbdd

Knowledge bases in plain markdown: a CLI that checks them, a local page that
shows them, and an MCP server that lets an AI agent read and write them within
the rules a base declares.

    npm i -g @kubabureau/kbdd

[Repository](https://github.com/kubabureau/kbdd) · [npm](https://www.npmjs.com/package/@kubabureau/kbdd) · MIT

## Sodan

A personal AI advisor on Claude Code. It keeps a journal of your decisions in
your own kbdd bases, reads them before it advises, and starts with a short
interview so it knows who it is talking to. Setup runs on macOS.

    /plugin marketplace add kubabureau/claude-plugins
    /plugin install sodan@kubabureau
    /sodan:setup

[Repository](https://github.com/kubabureau/sodan) · MIT

## Claude Code plugins

[claude-plugins](https://github.com/kubabureau/claude-plugins) is the
marketplace for our Claude Code plugins. Add it once and install any plugin
from it as `<plugin>@kubabureau`.

## Contact

bureau@kuba.house
