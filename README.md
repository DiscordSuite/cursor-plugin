# DiscordSuite

Manage your Discord messages just by asking: catch up on busy channels, find what was decided, export chats to files and delete the messages you no longer want.

This plugin connects Cursor to the hosted DiscordSuite MCP server. It holds no code that runs on your computer.

## Set up

1. Install the plugin in Cursor.
2. Sign in when Cursor asks. You sign in with Discord, and there is no key to copy.
3. Choose how DiscordSuite reaches your messages on your [account page](https://mcp.discordsuite.io/account): the DiscordSuite bot in a server you manage, or a bot of your own.
4. Ask: "List my Discord servers."

If Cursor does not ask you to sign in, open Customize, find DiscordSuite and connect it there.

## Tools

| Tool | What it does |
|---|---|
| `list_servers` | Lists the servers you can read |
| `list_channels` | Lists the channels and threads of a server |
| `read_messages` | Reads messages of one channel |
| `export_channel` | Saves a channel to a file |
| `export_status` | Reports how an export is going, with the download link |
| `prepare_deletion` | Lists messages that could be deleted. Deletes nothing |
| `delete_prepared` | Deletes the messages of that list. The app is told to wait for your yes first. They cannot be restored |
| `deletion_status` | Reports how a deletion is going |

It cannot send or edit messages. Deleting is off until you allow it when you connect Cursor and turn it on in your account.

## Your data

Messages pass through our server to Cursor. We do not store or log message text. An export made through a bot is kept encrypted for 24 hours, then deleted. See the [privacy policy](https://discordsuite.io/privacy/) and the [terms](https://discordsuite.io/terms/).

There is a free plan with limits. Some use needs a paid plan.

## Help

https://discordsuite.io/support/ or support@discordsuite.io

DiscordSuite is not affiliated with or endorsed by Discord Inc.
