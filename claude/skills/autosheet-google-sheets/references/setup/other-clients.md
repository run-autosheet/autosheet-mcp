# Autosheet MCP setup: Other MCP clients (other-clients.md)

Generated from the docs page at [https://autosheet.com/docs/mcp/connect/other-clients](https://autosheet.com/docs/mcp/connect/other-clients). Do not edit by hand.

Use this file for any client not covered by the other files in this folder. Relay these steps to the user, written out. Do not add steps that aren't listed here.

Any [MCP client](https://autosheet.com/docs/resources/guides/concepts#mcp-client) that supports remote servers over Streamable HTTP with OAuth can connect to Autosheet MCP.

Tip

For ChatGPT, Codex, Claude, and Claude Code, see [Connect ChatGPT to Autosheet MCP](https://autosheet.com/docs/mcp/connect/chatgpt) and [Connect Claude to Autosheet MCP](https://autosheet.com/docs/mcp/connect/claude).

## Before you start

To use Autosheet, you need:

- An Autosheet account. You sign in with your [Google account](https://autosheet.com/docs/gpt-for-sheets/setup/sign-in/with-google-account). If you do not have an Autosheet account, the sign-in process automatically creates a free-trial account for you. Agent work requires remaining usage or credits. The sheet-copy tool and the account tool use neither. Once the free trial has ended, [upgrade to a paid plan](https://autosheet.com/docs/admin/billing/subscription/manage-your-plan) to continue using Autosheet.
- Access to the Google Sheets spreadsheets you want the agent to work on. To change a spreadsheet, the agent needs edit access. The sheet-copy tool requires read access to the source spreadsheet and edit access to the destination spreadsheet. Autosheet accesses spreadsheets through your Google account.

Your [MCP client](https://autosheet.com/docs/resources/guides/concepts#mcp-client) authenticates to Autosheet MCP with OAuth. Autosheet opens a browser window for Google sign-in when authentication is required. Your client stores the authentication credentials and reuses them for subsequent tool calls.

Tip

The sign-in process creates an Autosheet API key. The key is how Autosheet MCP identifies you, so that the agent can reach the spreadsheets your Google account can access. You can manage the key in the [Autosheet dashboard](https://dashboard.autosheet.com/).

## Connect your client

Configuration keys, transport names, sign-in commands, and tool permission settings differ between clients, so follow your client's own documentation for the setup steps.

To connect your client to Autosheet MCP:

1. Add a remote MCP server to your client, and point it at the following URL:

    ```text
    https://mcp.autosheet.com/mcp
    ```

2. Complete the browser sign-in when your client prompts you.

You can now [use Autosheet](https://autosheet.com/docs/mcp/use) in your client.

## Connection problems

If you run into problems while connecting, check the following solutions. For other issues, see the [troubleshooting guide](https://autosheet.com/docs/mcp/troubleshooting).

### I can't sign in, or my client says Autosheet needs authentication

Problem: Sign-in fails, or your client says that Autosheet needs authentication.

Solution

Run your client's sign-in step instead of retrying the spreadsheet request.

If sign-in succeeds but your client still reports a problem, start a new session or chat and try again.

### My client says Autosheet was disconnected

Problem: Tool calls fail, and your client says that Autosheet was disconnected.

Solution

Run your client's sign-in step again, and then send the request again. When Google asks for permissions, keep the Google Sheets permission selected. Sign-in fails without it.

### My client doesn't work as described

Problem: Your client does not add the plugin or connector, does not pick up its configuration file, does not recognize a command, or does not show the setup screens described in this documentation.

Solution

These are problems with the client, not with Autosheet. Client interfaces change, so yours may differ from what is described here. Check your client's own documentation.
