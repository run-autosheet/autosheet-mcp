# Autosheet MCP setup: Claude (claude-apps.md)

Generated from the README at [https://github.com/run-autosheet/autosheet-mcp](https://github.com/run-autosheet/autosheet-mcp). Do not edit by hand.

Relay these steps to the user, written out. Do not add steps that aren't listed here.

## Before you start

To use Autosheet MCP you need:

- An [Autosheet](https://autosheet.com/) account. You sign in with your Google account. Agent work requires remaining usage or credits. The sheet-copy tool and the account tool use neither. If you do not have an Autosheet account, the sign-in process automatically creates a free-trial account for you. Once the free trial has ended, [upgrade to a paid plan](https://autosheet.com/docs/admin/billing/subscription/manage-your-plan) to continue using the spreadsheet agent.

- Access to the Google Sheets spreadsheets you want Autosheet to work on. The spreadsheet agent requires edit access. The sheet-copy tool requires read access to the source and edit access to the destination. Autosheet accesses spreadsheets through your Google account.

Signing in. Your client authenticates to Autosheet MCP with OAuth. Autosheet opens a browser window for Google sign-in when authentication is required. Your client stores the authentication credentials and reuses them for subsequent tool calls.

TIP

The sign-in process creates an Autosheet API key. The key is how Autosheet MCP identifies you, so the agent can reach the spreadsheets your Google account can edit. You can manage the key in the [Autosheet dashboard](https://dashboard.autosheet.com/).

## Claude

Install the [Autosheet connector from the Claude connectors directory](https://claude.ai/directory/connectors/autosheet). Installing the connector makes Autosheet available in Claude and in the Claude Code CLI when the CLI uses your Claude subscription for authentication.

Follow the instructions for your Claude account type:

- [Personal account](https://github.com/run-autosheet/autosheet-mcp#claude-personal-account) — Free, Pro, or Max plan

- [Organization account](https://github.com/run-autosheet/autosheet-mcp#claude-organization-account) — Part of a team

If you use the Claude Code CLI with an Anthropic API key or through a third-party provider, [add Autosheet MCP directly to the CLI](https://github.com/run-autosheet/autosheet-mcp#claude-code-cli-with-an-anthropic-api-key-or-a-third-party-provider).

### Claude personal account

1. Open Claude in your browser or in the Claude desktop app.

2. In the sidebar, select Plugins.

3. Search for Autosheet.

4. Select Autosheet.

5. In the Connectors section, click Connect for Autosheet.

6. Follow the on-screen instructions to authenticate to Autosheet MCP.

You can now [use Autosheet](https://github.com/run-autosheet/autosheet-mcp#using-autosheet) in Claude.

### Claude organization account

An organization owner must first make the Autosheet connector available to organization members. Once the connector is available, members can individually authenticate to Autosheet MCP.

#### Add the Autosheet connector to your Claude organization

If you're an organization owner:

1. Open Claude in your browser or in the Claude desktop app.

2. In the sidebar, select Plugins.

3. Search for Autosheet.

4. Select Autosheet.

5. In the Admin dropdown, select Make available to org members.

6. Click Make available to confirm.

The Autosheet connector is now available to your organization members.

#### Connect Claude to Autosheet MCP

1. Open Claude in your browser or in the Claude desktop app.

2. In the sidebar, select Plugins.

3. Search for Autosheet.

4. Hover over Autosheet and click the + button.

5. Follow the on-screen instructions to authenticate to Autosheet MCP.

You can now [use Autosheet](https://github.com/run-autosheet/autosheet-mcp#using-autosheet) in Claude.

### Claude Code CLI with an Anthropic API key or a third-party provider

The Claude Code CLI loads your Claude connectors only when it uses your Claude subscription for authentication. If you use the CLI with an Anthropic API key or through a third-party provider, such as Amazon Bedrock, add Autosheet MCP directly to the CLI:

1. Open your terminal and run the following command:

    ```bash
    claude mcp add --transport http autosheet https://mcp.autosheet.com/mcp
    ```

    This adds the server for the current project only. To make the server available in all your projects, add --scope user to the command:

    ```bash
    claude mcp add --transport http autosheet https://mcp.autosheet.com/mcp --scope user
    ```

2. Start a new Claude Code CLI session.

3. Run /mcp, select autosheet, and select Authenticate. Follow the on-screen instructions to authenticate to Autosheet MCP.

You can now [use Autosheet](https://github.com/run-autosheet/autosheet-mcp#using-autosheet) in the Claude Code CLI.

## Troubleshooting connection problems

Sign-in fails, or your client says Autosheet needs authentication. Run your client's sign-in step rather than retrying the spreadsheet request. In ChatGPT and Claude, sign in again from the plugin's or connector's settings. This also covers Codex and Claude Code when they're connected through ChatGPT or Claude. If sign-in succeeds but your client still reports a problem, start a new session or chat and try again.

Claude cannot reach the server, but your network can. Remote connectors are brokered from Anthropic's servers, not from your machine. This is true in Claude Desktop and in Cowork as well. A firewall rule or VPN on your own machine is therefore not the cause, and allowing the address locally will not change the result.

Every tool call fails with a Google connection error. Connecting your client succeeds even when your Autosheet API key has no Google account attached, so the problem only shows up on the first tool call. Connect Google in the [Autosheet dashboard](https://dashboard.autosheet.com/), then try again.

Problems with your client itself. If your client will not add the connector or plugin, does not pick up its configuration file, does not recognize a command, or does not show the setup screens described here, that is a client-side problem rather than an Autosheet problem. Client interfaces change, so yours may differ from what is described here. Check your client's own documentation.
