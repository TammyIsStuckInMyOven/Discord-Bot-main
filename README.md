# Discord-Bot-main

A multi-purpose Discord server management bot built with Node.js, Discord.js v14, and MongoDB.

---

## Overview

`Discord-Bot-main` is a modular, auto-sharded Discord bot providing 30+ command categories for running and automating Discord communities—from moderation and ticketing to music playback, leveling, giveaways, and server statistics.

## Features

- **Auto-Sharding & Webhook Logging** — Uses Discord.js `ShardingManager` with dedicated webhook logging for shards, commands, errors, and server events.
- **Moderation & Configuration** — Moderation commands, auto-setup wizards, reaction roles, sticky messages, custom commands, and ticket systems.
- **Music & Voice** — Lavalink/Erela.js audio playback, radio streams, voice utilities, and lyrics lookup.
- **Engagement & Community** — Economy, leveling, invites tracking, giveaways, birthdays, games, casino, image generation, and AFK status.
- **Flexible Hosting** — Includes `Dockerfile`, `start.sh`, `start.bat`, and Replit configuration.

## Tech Stack

- **Runtime:** Node.js (JavaScript)
- **Discord API:** `discord.js` v14, `@discordjs/voice`
- **Database:** MongoDB, Mongoose
- **Audio:** `erela.js`, Lavalink, `ffmpeg-static`, `ytdl-core`
- **Containerization:** Docker

## Setup & Installation

```bash
# Clone the repository
git clone https://github.com/TammyIsStuckInMyOven/Discord-Bot-main.git
cd Discord-Bot-main

# Install dependencies
npm install
```

### Configuration

Create a `.env` file in the project root with your credentials:

```env
DISCORD_TOKEN=your_discord_bot_token
MONGO_TOKEN=your_mongodb_connection_uri
WEBHOOK_ID=optional_log_webhook_id
WEBHOOK_TOKEN=optional_log_webhook_token
TOPGG_TOKEN=optional_topgg_token
```

## Usage

```bash
# Start the bot (with sharding)
npm start
```

Or run with Docker:

```bash
docker build -t discord-bot .
docker run --env-file .env discord-bot
```
