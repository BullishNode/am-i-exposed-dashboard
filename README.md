# am-i-exposed API Dashboard

Single-file HTML dashboard for testing the am-i-exposed HTTP API server.

## Usage

1. Start the API server:
   ```bash
   cd am-i-exposed
   am-i-exposed serve --port 3001
   ```

2. Open `index.html` in a browser.

3. The dashboard connects to `http://localhost:3001` by default. Change the URL in the top-right corner to point at a different server.

## Features

- **Scan TX** - Analyze a transaction with configurable chain depth, network, and min sats
- **Chain Trace** - Multi-hop graph analysis with directional control
- **Labels** - Add, import (CSV), delete custom labels and view stats
- **Check Address** - Single and batch address lookup against all label providers

## Requirements

- am-i-exposed API server running (see [API docs](https://github.com/BullishNode/am-i-exposed/blob/feat/http-api-server/docs/api-server.md))
- Any modern browser
- No build step, no dependencies
