# Sidelight for ChatGPT

Sidelight runs custom Discord bots for fan communities. This plugin lets you ask ChatGPT about the bots you can see in Sidelight Dashboard, post messages through them and manage them.

You need a [Sidelight Dashboard](https://dashboard.sidelight.dev) account with access to at least one bot. When ChatGPT asks you to connect, sign in with the Discord account you use for the Dashboard.

## Installation and development

This is the ChatGPT port of [Sidelight for Claude](https://github.com/Sidelight-Dev/claude-plugin), using the same MCP server and seven skills.

To test the server, in ChatGPT Plugins select Add custom MCP server, enter `https://mcp.sidelight.dev/mcp` and choose OAuth authentication. Sign in with your Dashboard account. The tools you see depend on the permissions you grant.

To package the full plugin from the repository root:

```sh
git archive --format=zip --output=sidelight.zip HEAD plugin.json mcp.json assets skills LICENSE
```

The ZIP uses the Agent Plugins 1.0 format. See [OpenAI's packaging guide](https://developers.openai.com/plugins/build/plugins) and [connection and testing guide](https://developers.openai.com/plugins/deploy/connect-chatgpt).

`plugin.json` holds the public listing and the five positive and three negative test cases that OpenAI's reviewers run. `mcp.json` holds the sign-in addresses. ChatGPT identifies itself with a client ID metadata document, so there is no client secret. Keep reviewer credentials out of this repository and the ZIP, and enter them only in OpenAI's submission form.

Before each release, compare the sign-in addresses with [the server's published metadata](https://mcp.sidelight.dev/.well-known/oauth-authorization-server) and try the test cases with the reviewer account.

## What you can ask

- "Are my bots working?"
- "How is our bot set up? Flag anything that looks wrong."
- "Summarise the tickets opened on our server in the last 7 days."
- "Schedule this for Friday at 18:00 in our announcements channel."
- "Start a giveaway for a signed vinyl that ends on Sunday."
- "Change our ticket reminder to 12 hours, then restart the bot."

## Making changes

The Sidelight connection is read-only unless you allow changes when you connect. You also need to be a Workspace Admin, with the Discord permission that each change needs, such as Manage Messages to post in a channel. ChatGPT is told to show you what will change, and to wait for your yes, before it does anything.

With the appropriate permissions and available tools, ChatGPT can post and schedule messages with files, edit or delete messages the bot has posted, including giveaways and ticket panels, cancel scheduled ones, send a member a direct message, and manage giveaways, sticky messages, games, Starboard and Levels. It can schedule a new welcome message and mark your notifications as read. It can also change bot settings and images, start, stop and restart bots, and manage tickets and ticket panels. People with a ticket's support role can also ask ChatGPT to read it. ChatGPT can't moderate members.

## What ChatGPT can see

- You see only the bots you've been given access to, and only the data from each bot's own Discord server.
- Workspace Admins can also see member names and messages. Moderation records and the bot's audit log also need the matching Discord permission, such as Ban Members or View Audit Log. Viewers can't see any of these.
- To check those permissions, Sidelight asks Discord for your server list when you connect.
- Access is checked on every request. If your Dashboard access is removed, the plugin stops working for you.
- The data ChatGPT reads to answer you is sent to OpenAI, which runs ChatGPT.

The plugin contains instructions for ChatGPT and the address of Sidelight's server, `https://mcp.sidelight.dev/mcp`. It has no scripts and runs no code on your computer.

## Help

See [connecting and troubleshooting](https://docs.sidelight.dev/chatgpt/troubleshooting/) or email [hello@sidelight.dev](mailto:hello@sidelight.dev). See the [privacy notice](https://sidelight.dev/privacy/) and [terms](https://sidelight.dev/terms/).
