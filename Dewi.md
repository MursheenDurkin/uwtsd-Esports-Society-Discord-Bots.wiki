# Dewi — Server Management Bot

Dewi is the official server management Discord bot for the UWTSD Esports Society. Named after Dewi Sant (Saint David), the patron saint of Wales and the Saint David in the university's name.

## Overview

| Field | Detail |
|-------|--------|
| **Bot name** | Dewi |
| **Named after** | Dewi Sant (Saint David), patron saint of Wales |
| **Platform** | Discord (discord.py 2.x) |
| **Language** | Python 3.13 |
| **Database** | PostgreSQL (via SQLAlchemy async + asyncpg) |
| **Hosting** | Railway (europe-west4) |
| **Status** | Active — in development |

## Background

The UWTSD Esports Society was founded with the goal of running the society like a proper esports organisation. The committee decided to replace all third-party Discord bots (MEE6, Carl-bot, etc.) with two custom-built bots — one for server management and one for competitive esports.

Dewi takes its name from Dewi Sant, the patron saint of Wales, in keeping with the university's Welsh heritage. The bot looks after the everyday running of the server so the committee can focus on the society.

Dewi was built by Orin (Barney) and is supervised in the lab by Simon (Techurai).

## Features

| Feature | Description |
|---------|-------------|
| [Verification](Dewi-Verification) | Ticket-based student verification system |
| [Moderation](Dewi-Moderation) | Warn, mute, kick, ban with full logging |
| [Free Games](Dewi-Free-Games) | Automatic free game alerts from Epic and GamerPower |
| [In-Character Responses](Dewi-Personality) | Keyword-triggered personality system |
| **Announcements** | Formatted embed panels for rules, links, announcements |
| **Game Profiles** | Link gaming accounts (Riot, Steam) with auto rank fetch |
| **Role Panels** | Button/select-menu self-assign role panels |
| **Support Tickets** | Private ticket channels with transcripts |
| **Server Stats** | Auto-updating voice channel member counts |

## Planned Features

- **AI Integration** — Dewi's keyword responses will be replaced with a live AI assistant (pending Anthropic API budget)
- **XP & Levelling** — chat activity rewards
- **Giveaways** — button-enter giveaway system
- **University Events Feed** — automated university event posts
- **Twitch Notifications** — go-live alerts for society streamers

## Relationship to Owain

Dewi and Owain are sister bots, both named after figures from Welsh history and both built for UWTSD Esports. Dewi handles general server management. [Owain](Owain) handles the competitive side.
