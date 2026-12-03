# DashMCP

Connect Claude to your Dash workspace. Claude can read and search your dashboards, and create, edit, arrange and link notes, equations, media and collections. Changes appear live in an open Dash tab.

## Setup

DashMCP works with the Dash running on your own computer.

1. In the `mcp` folder of your Dash-Web checkout (the `mcp` branch), run `npm install` once.
2. With Dash running, run `npm run connect` and keep it running. It shows a pairing code.
3. Install the plugin, connect it in Claude, and enter the code.

```
/plugin install dashmcp --marketplace kar-kar-binks/dashmcp
```

The connector signs in to your Dash as guest. Use `npm run connect -- --email you@example.org` for your account. `npm run connect -- --reset` disconnects every app paired with your computer.

## Commands
- `/dashmcp:summarize [dashboard]`
- `/dashmcp:board <topic>`

## Privacy and support
https://dashmcp.dev/privacy · kartik_shrivastava@brown.edu
