<img src="plugin/assets/icon.png" width="72" alt="">

# DashMCP

The Claude plugin for [Dash](https://dashmcp.dev): let Claude read, search and build your Dash visual workspace of dashboards, notes, media, collections and links.

## What you need

DashMCP works with the Dash running on your own computer, through a small connector that lives in the `mcp` folder of the Dash-Web repository (`mcp` branch). Dash-Web is not public, so you need access to it.

1. In that `mcp` folder, run `npm install` once.
2. With Dash running, run `npm run connect` and keep it running. It shows a pairing code.

## Install

In claude.ai, add a custom connector with `https://dashmcp.dev/mcp` and enter the code. In Claude Code:

```
/plugin marketplace add kar-kar-binks/dashmcp
/plugin install dashmcp@dashmcp
```

Your Dash is not exposed to the internet and your Dash password stays on your computer.

[Documentation](https://dashmcp.dev/docs) · [Privacy](https://dashmcp.dev/privacy) · [Terms](https://dashmcp.dev/terms) · kartik_shrivastava@brown.edu
