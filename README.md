# my-mcp-server

A small **Model Context Protocol (MCP)** server. It exposes one tool, `getMyCalendarDataByDate`, so an AI assistant (Claude Desktop, Claude Code, or any MCP client) can ask what is on a Google Calendar for a given day.

## Features

- `getMyCalendarDataByDate(date)` — returns up to 10 events for that day (UTC) as `"<title> at <start>"`
- Date input validated with **zod**
- Runs over **stdio**, the standard transport for local MCP servers

## Tech stack

Node.js (ES modules), @modelcontextprotocol/sdk, googleapis (Calendar v3), zod, dotenv

## Configuration

Create a `.env` file (never commit it):

```env
GOOGLE_PUBLIC_API_KEY=your-google-api-key
CALENDAR_ID=your-calendar-id@group.calendar.google.com
```

The calendar must be public (an API key can only read public calendars).

## Use it from Claude Desktop / Claude Code

```json
{
  "mcpServers": {
    "my-calendar": {
      "command": "node",
      "args": ["/absolute/path/to/my-mcp-server/server.js"]
    }
  }
}
```

Then ask: *"What meetings do I have on 2026-12-01?"*

## Getting started

```bash
npm install
npm start
```

## Status

Working prototype. Planned: more calendar tools, OAuth for private calendars, tests.
