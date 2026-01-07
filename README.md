# weather-mcp-server

An MCP (Model Context Protocol) server that provides weather data from the US National Weather Service (NWS) API over stdio.

## Tools

- `get_alerts`
  - Input: `{ "state": "CA" }` (two-letter US state code)
  - Output: formatted active alerts for the state
- `get_forecast`
  - Input: `{ "latitude": 37.7749, "longitude": -122.4194 }`
  - Output: formatted forecast periods for the coordinates (US locations only)

## Requirements

- Node.js 18+ (uses the built-in `fetch`)

## Install

```bash
npm install
```

## Build

```bash
npm run build
```

This compiles TypeScript to `build/index.js`.

## Run (stdio)

```bash
node build/index.js
```

The server communicates over stdin/stdout using MCP.

## Use with an MCP host

Configure your MCP host to run this server via stdio. A typical configuration looks like:

```json
{
  "command": "node",
  "args": ["<ABSOLUTE_PATH_TO_THIS_REPO>/build/index.js"]
}
```

## Notes

- The NWS API only supports US locations.
- If you run into NWS request issues, update the `USER_AGENT` string in [src/index.ts](file:///Users/yeyintlwin/Desktop/weather-mcp-server/src/index.ts).
