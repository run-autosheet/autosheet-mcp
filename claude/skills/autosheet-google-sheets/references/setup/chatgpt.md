# Autosheet MCP setup: ChatGPT (chatgpt.md)

Generated from the docs page at [https://autosheet.com/docs/mcp/connect/chatgpt](https://autosheet.com/docs/mcp/connect/chatgpt). Do not edit by hand.

Relay these steps to the user, written out. Do not add steps that aren't listed here.

Install the [Autosheet plugin](https://chatgpt.com/plugins/plugin_asdk_app_6aa196d5c8488191a3de00c74c9534ac) to connect ChatGPT to Autosheet MCP. Installing the plugin makes Autosheet available in ChatGPT and Codex, including the Codex CLI.

## Before you start

To use Autosheet, you need:

- An Autosheet account. You sign in with your [Google account](https://autosheet.com/docs/gpt-for-sheets/setup/sign-in/with-google-account). If you do not have an Autosheet account, the sign-in process automatically creates a free-trial account for you. Agent work requires remaining usage or credits. The sheet-copy tool and the account tool use neither. Once the free trial has ended, [upgrade to a paid plan](https://autosheet.com/docs/admin/billing/subscription/manage-your-plan) to continue using Autosheet.
- Access to the Google Sheets spreadsheets you want the agent to work on. To change a spreadsheet, the agent needs edit access. The sheet-copy tool requires read access to the source spreadsheet and edit access to the destination spreadsheet. Autosheet accesses spreadsheets through your Google account.

Your [MCP client](https://autosheet.com/docs/resources/guides/concepts#mcp-client) authenticates to Autosheet MCP with OAuth. Autosheet opens a browser window for Google sign-in when authentication is required. Your client stores the authentication credentials and reuses them for subsequent tool calls.

Tip

The sign-in process creates an Autosheet API key. The key is how Autosheet MCP identifies you, so that the agent can reach the spreadsheets your Google account can access. You can manage the key in the [Autosheet dashboard](https://dashboard.autosheet.com/).

## Connect with a personal account

1. Sign in to ChatGPT in your browser or in the ChatGPT desktop app.

2. In the sidebar, select Plugins.

3. Search for "Autosheet".

4. Click the + button for Autosheet.

5. Click Connect Autosheet.

6. Follow the on-screen instructions to sign in to Autosheet with your Google account.

You can now [use Autosheet](https://autosheet.com/docs/mcp/use) in ChatGPT as well as in Codex, including the Codex CLI.

## Connect with an organization account

A ChatGPT workspace admin or owner must first make the Autosheet plugin available to workspace members. Once the plugin is available, members can individually connect to Autosheet.

### Add the plugin to your workspace

Prerequisites

You are the owner or an admin of the workspace.

To add the Autosheet plugin to your workspace:

1. Sign in to the [OpenAI Admin Console](https://admin.openai.com/).

2. In the sidebar, select Plugins.

3. Search for "Autosheet".

4. In the public search results, select Autosheet.

5. Click Enable.

6. In the Availability section, select how you want to make the plugin available to your workspace members:

    - Available: Members can search for and install the plugin if they want to use Autosheet.
    - Installed: Members have the plugin preinstalled, but they still need to authenticate before they can use Autosheet.

7. Check and configure the other plugin settings. For more information, see the [OpenAI documentation](https://learn.chatgpt.com/docs/enterprise/apps-and-connectors).

The Autosheet plugin is now available to your workspace members. To connect to Autosheet, members can follow the instructions in [Connect to Autosheet](https://autosheet.com/docs/mcp/connect/chatgpt#connect-to-autosheet).

### Connect to Autosheet

1. Sign in to ChatGPT in your browser or in the ChatGPT desktop app.

2. In the sidebar, select Plugins.

3. Search for "Autosheet".

    - If the Autosheet plugin is not available in your workspace, ask your workspace admin or owner to add it. They can follow the instructions in [Add the plugin to your workspace](https://autosheet.com/docs/mcp/connect/chatgpt#add-the-plugin-to-your-workspace).

    - If the Autosheet plugin is available but not preinstalled in your workspace, click the + button for Autosheet.

    - If the Autosheet plugin is preinstalled in your workspace:

        1. Click the more options button for Autosheet, and select Settings.

        2. Click Connect.

4. Click Continue to Autosheet.

5. Follow the on-screen instructions to sign in to Autosheet with your Google account.

You can now [use Autosheet](https://autosheet.com/docs/mcp/use) in ChatGPT as well as in Codex, including the Codex CLI.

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
