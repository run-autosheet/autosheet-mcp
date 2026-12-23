# Autosheet MCP setup: Claude (claude-apps.md)

Generated from the docs page at [https://autosheet.com/docs/mcp/connect/claude](https://autosheet.com/docs/mcp/connect/claude). Do not edit by hand.

Relay these steps to the user, written out. Do not add steps that aren't listed here.

Install the [Autosheet connector](https://claude.ai/directory/connectors/autosheet) to connect Claude to Autosheet MCP. Installing the connector makes Autosheet available in Claude and in the Claude Code CLI when the CLI uses your Claude subscription for authentication. If you use the Claude Code CLI with an Anthropic API key or through a third-party provider, [add the server directly to the CLI](https://autosheet.com/docs/mcp/connect/claude#add-the-server-directly-to-the-claude-code-cli).

## Before you start

To use Autosheet, you need:

- An Autosheet account. You sign in with your [Google account](https://autosheet.com/docs/gpt-for-sheets/setup/sign-in/with-google-account). If you do not have an Autosheet account, the sign-in process automatically creates a free-trial account for you. Agent work requires remaining usage or credits. The sheet-copy tool and the account tool use neither. Once the free trial has ended, [upgrade to a paid plan](https://autosheet.com/docs/admin/billing/subscription/manage-your-plan) to continue using Autosheet.
- Access to the Google Sheets spreadsheets you want the agent to work on. To change a spreadsheet, the agent needs edit access. The sheet-copy tool requires read access to the source spreadsheet and edit access to the destination spreadsheet. Autosheet accesses spreadsheets through your Google account.

Your [MCP client](https://autosheet.com/docs/resources/guides/concepts#mcp-client) authenticates to Autosheet MCP with OAuth. Autosheet opens a browser window for Google sign-in when authentication is required. Your client stores the authentication credentials and reuses them for subsequent tool calls.

Tip

The sign-in process creates an Autosheet API key. The key is how Autosheet MCP identifies you, so that the agent can reach the spreadsheets your Google account can access. You can manage the key in the [Autosheet dashboard](https://dashboard.autosheet.com/).

## Connect with a personal account

1. Open Claude in your browser or in the Claude desktop app.

2. In the sidebar, select Plugins.

3. Search for "Autosheet".

4. Select Autosheet.

5. In the Connectors section, click Connect for Autosheet.

6. Follow the on-screen instructions to sign in to Autosheet.

You can now [use Autosheet](https://autosheet.com/docs/mcp/use) in Claude.

## Connect with an organization account

A Claude organization owner must first make the Autosheet connector available to organization members. Once the connector is available, members can individually connect to Autosheet.

### Make the connector available to your organization

Prerequisites

You are the owner of the organization.

To make the Autosheet connector available to your organization:

1. Open Claude in your browser or in the Claude desktop app.

2. In the sidebar, select Plugins.

3. Search for "Autosheet".

4. Select Autosheet.

5. In the Admin dropdown, select Make available to org members.

6. Click Make available to confirm.

The Autosheet connector is now available to your organization members. To connect to Autosheet, members can follow the instructions in [Connect to Autosheet](https://autosheet.com/docs/mcp/connect/claude#connect-to-autosheet).

### Connect to Autosheet

1. Open Claude in your browser or in the Claude desktop app.

2. In the sidebar, select Plugins.

3. Search for "Autosheet".

4. Hover over Autosheet and click the + button.

5. Follow the on-screen instructions to sign in to Autosheet.

You can now [use Autosheet](https://autosheet.com/docs/mcp/use) in Claude.

## Add the server directly to the Claude Code CLI

The Claude Code CLI loads your Claude connectors only when it uses your Claude subscription for authentication. If you use the CLI with an Anthropic API key or through a third-party provider, such as Amazon Bedrock, add Autosheet MCP directly to the CLI:

1. Open your terminal and add the server with the claude mcp add command:

    ```bash
    claude mcp add --transport http autosheet https://mcp.autosheet.com/mcp
    ```

    The command adds the server for the current project only. To make the server available in all your projects, add --scope user to the command:

    ```bash
    claude mcp add --transport http autosheet https://mcp.autosheet.com/mcp --scope user
    ```

2. Start a new Claude Code CLI session.

3. Run /mcp, select autosheet, and select Authenticate.

4. Follow the on-screen instructions to sign in to Autosheet.

You can now [use Autosheet](https://autosheet.com/docs/mcp/use) in the Claude Code CLI.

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

### Claude can't reach the server, but my network can

Problem: Claude cannot reach Autosheet MCP, although the server is reachable from your network.

Explanation

Claude connects to remote connectors from Anthropic's servers, not from your machine. This is true in Claude Desktop and in Cowork as well. A firewall rule or VPN on your own machine is therefore not the cause, and allowing the server address locally does not change the result.

This does not apply if you added the server directly to the Claude Code CLI, which connects from your machine.
