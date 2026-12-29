<div align="center">
  <img src="https://i.imgur.com/wc2tMas.gif" align="center">
  <br>
  <strong><i>Protect your server!</i></strong>
  <br>
  <br>

<img alt="Dynamic JSON Badge" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.antiraidbot.com%2Fservers&query=servers&label=Servers&color=%23FF0033&link=https%3A%2F%2Fantiraidbot.ru%2Fstatus%2F">

<img alt="Dynamic JSON Badge" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.antiraidbot.com%2Fstatus&query=status&style=for-the-badge&label=Bot&color=%2300FF00">

<img alt="Discord" src="https://img.shields.io/discord/1279433611094786078?style=for-the-badge&label=Discord&color=%231E90FF&link=https%3A%2F%2Fdiscord.com%2Finvite%2Ft6d8u8JBuy">

<img alt="Dynamic JSON Badge" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.antiraidbot.com%2Fversion&query=version&prefix=V%20&style=flat-square&label=Version&color=%23FF69B4">




[![GitWalls · AntiRaidBot](https://gitwalls.com/s/profile/AntiRaidBot.png)](https://gitwalls.com/AntiRaidBot)

**AntiRaidBot** is a Discord bot designed to protect servers from raids, crashes, power abuse, and mass malicious actions. It helps server owners quickly respond to threats, restrict dangerous roles, monitor admin actions, and keep server security at their fingertips.

[Add AntiRaidBot to your server](https://discord.com/oauth2/authorize?client_id=1515174890435776574&scope=bot+applications.commands&permissions=8)

## Why AntiRaidBot

AntiRaidBot is built for servers where response speed and clear security management are crucial. The bot combines automatic protection, manual emergency commands, global bans, and convenient configuration panels via slash commands and interactive Discord components.

Key advantages:

- Protection against mass creation and deletion of roles, channels, and other dangerous actions.
- Trusted user system to avoid interfering with verified administration.
- Action limits to reduce the risk of an internal server crash.
- Emergency commands for rapid response during a raid.
- Global ban network across linked servers.
- Convenient Discord v2 components instead of cluttered text menus.
- Premium features for servers needing enhanced protection and customization.

## Main Features

### Anti-Raid Protection

AntiRaidBot monitors suspicious activity and helps stop users who mass create or delete roles and channels. Server owners can configure action limits and trusted user lists.

Commands:

- `/settings` - main security configuration panel.
- `/limits` - configure daily action limits.
- `/trusted` - manage trusted users.
- `/status` - current server protection status.
- `/raid` - quickly enable or disable protection mode.

### Role Protection

The bot helps control the assignment of dangerous roles and restrict access to critical commands.

Commands:

- `/role_blacklist` - list of roles that cannot be assigned.
- `/aban_menu` - roles allowed to use `/aban`.
- `/gban_menu` - roles allowed to use `/gban`.
- `/creact_menu` - roles allowed to use protective actions.

### Emergency Command `/aban`

`/aban` is a command for quickly neutralizing a violator. It strips all roles from the target and also removes roles from the admin who used it to reduce the risk of abuse.

Commands:

- `/aban @user` - strip all roles from the violator.
- `/aban_menu` - configure roles that have access to the command.

### Global Bans

AntiRaidBot supports a linked network of servers. If you have multiple Discord servers, you can link them and apply bans across the entire network.

Commands:

- `/gsync` - connect the server to the global network.
- `/gban @user` - ban a user across linked servers.
- `/gunban @user` - remove a global ban.
- `/grole_copy` - copy a role to linked servers.

### Freeze Mode

Premium mode for completely freezing the server. It helps stop a raid instantly: blocks the creation and deletion of channels, roles, webhooks, and the addition of new third-party bots.

Command:

- `/freeze_mode` - enable or disable freeze mode.

### New Bot Verification

The bot can help track the addition of third-party bots and respond to suspicious actions.

Command:

- `/bot_verify` - configure new bot verification.

### Mass Moderation Tools

Server maintenance and order restoration commands are available to server owners.

Commands:

- `/role_clear` - remove a selected role from all members.
- `/amnesty` - unban all users on the server.
- `/permcopy` - copy permissions from one channel to another.

### Profile & Information

AntiRaidBot also includes convenient informational commands for users and server owners.

Commands:

- `/help` - interactive bot help.
- `/ping` - check bot latency and status.
- `/profile` - user profile.
- `/invite` - bot invite link.

## Premium Features

Premium unlocks advanced features for servers that need stronger protection:

- `/freeze_mode` - complete server freeze during an attack.
- `/custom` - custom avatar and banner for AntiRaidBot on your server.
- Increased role list limits: up to 10 roles instead of the standard 5.
- Visual premium status in the profile.

## Who is this bot for

AntiRaidBot is perfect for:

- Large Discord servers;
- Gaming communities;
- Projects with active administration;
- Servers where rapid response to raids is critical;
- Owners of multiple servers needing a unified global ban network.

## Quick Start

1. Add the bot to your server: [invite AntiRaidBot](https://discord.com/oauth2/authorize?client_id=1515174890435776574&scope=bot+applications.commands&permissions=8).
2. Run `/settings` to open the protection panel.
3. Configure `/limits` and `/trusted`.
4. Add dangerous roles to `/role_blacklist`.
5. Configure access to `/aban` and `/gban` via role menus.
6. Use `/gsync` for multiple servers.

## Invite Link

Add AntiRaidBot:

https://discord.com/oauth2/authorize?client_id=1515174890435776574&scope=bot+applications.commands&permissions=8

## Tech Stack

- Python
- GO
- discord.py
- PostgreSQL
- Redis
- Docker
- Dokploy

## License and Usage

The project is developed as a bot for protecting Discord servers. The code is closed-source to ensure security, as the source code could otherwise be used to crash servers.
