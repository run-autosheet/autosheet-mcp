---
name: autosheet-google-sheets
description: "Use this skill for work on a Google Sheets spreadsheet: reading, updating, and analyzing data, from everyday spreadsheet work (formulas, formatting, data cleanup, restructuring, charts, pivots) to multi-step large-scale workflows involving bulk processing with AI and web search (content generation, categorization, translation, enrichment, extraction, scoring) as well as consolidating sheets from multiple spreadsheets. Use this skill when the user shares a Google Sheets URL (https://docs.google.com/spreadsheets/d/{spreadsheetId}/). The skill runs a spreadsheet-specialized Autosheet agent through the Autosheet MCP server. The agent works autonomously on the spreadsheet from a natural-language prompt. Also use when the user asks questions about Autosheet."
license: LicenseRef-Talarian-Work
compatibility: "Requires the Autosheet MCP server (https://mcp.autosheet.com/mcp) connected with OAuth, and a Google account with edit access to the target Google Sheets spreadsheets. Without the connection, the skill guides the setup."
metadata:
  author: Talarian
  version: "1.0.0"
---

# Working efficiently in Google Sheets with Autosheet

In this skill definition, "agent" always means the Autosheet agent, while "you" (explicitly or implicitly) means you, the host.

## Setup

Before using Autosheet, check whether its six MCP tools are available: autosheet_start_agent_google_sheets_spreadsheet, autosheet_follow_up_agent, autosheet_get_agent, autosheet_stop_agent, autosheet_copy_tab_from_one_spreadsheet_to_another, and autosheet_get_account. Some clients add a prefix to MCP tool names, and some list tool names but load their definitions only on demand, so search for or load the tools before concluding they are missing.

If the tools are NOT available: Tell the user that the Autosheet MCP server must be connected at https://mcp.autosheet.com/mcp, and give them the setup steps for their client from the matching file in references/setup/ (claude-apps.md for Claude and Claude Code, chatgpt.md for ChatGPT and Codex, or other-clients.md for any other client), written out in your reply, not only as a link. If you cannot open that file, point the user to the README at https://github.com/run-autosheet/autosheet-mcp. Do not invent setup steps for an unsupported or unfamiliar client. While Autosheet is unavailable, do not describe or simulate what the agent would have done. Once the tools appear, continue with the user's original request.

If the tools are available: Proceed with the user's actual task. Do not make a dummy call to test the connection. Every tool needs authentication and none will work without it. The client handles authentication through OAuth and may open a browser window for Google sign-in on the first real tool call, and again if the sign-in expires. If a call fails to authenticate, ask the user to complete the sign-in or run their client's sign-in step (see references/setup/ for their client), then retry the same call once. If it still fails, report the error rather than retrying further. For other connection problems, read "Troubleshooting connection problems" in the references/setup/ file for the user's client.

The authenticated Google account must have edit access to the target spreadsheet. Copying a sheet requires read access to the source spreadsheet and edit access to the destination, and does not consume usage or credits.

If the user asks about their own Autosheet account, such as their plan, trial, credits, or billing, call autosheet_get_account.

If the user asks about Autosheet itself, such as pricing, the company, or working in the Google Sheets sidebar instead, read references/about.md.

## Before changing data or spending credits

The agent works directly on the user's spreadsheet and applies changes by default. Read-only work and bulk AI processing never overwrite cells that already hold data. Other write operations can add, overwrite, move, or clear data.

- If the user shares a spreadsheet URL without saying what they want done, ask what they want before starting an agent, because every start runs a paid agent turn. If the conversation already makes the task clear, proceed.
- When the user wants data cleaned, normalized, translated, or otherwise transformed, tell the agent to write the results to a new column and leave the source column untouched, unless the user explicitly asked to replace the data in place.
- Prompt the user for permission before any step they did not explicitly request that deletes or clears pre-existing data, deletes a pre-existing sheet, or overwrites existing data.
- When a task involves deleting or clearing data, ask the agent in the same prompt to list every column, row range, or sheet it deleted or cleared, sheet by sheet. Check the list for anything outside the task.
- To regenerate a bulk column, write to a new column, or prompt the user for permission before clearing the old data.
- Before a large merge, split, or reclassification that depends on a business decision the user has not made, such as whether a company's branches count as one supplier, show the user the evidence and ask them to decide.
- Fix failed or incorrect rows one pass at a time: In each follow-up, ask the agent to regenerate the failing rows once and check them once. Review the outcome and usage before asking for another pass, and check the row counts: If a pass processes fewer rows than expected, or none, its row filter did not match as intended, so do not treat it as successful. Prefer formula checks for literal rules. If failures keep recurring, stop and ask the user how to proceed.
- If something went wrong, tell the user they can restore an earlier version from the spreadsheet's version history. Warn them that restoring also reverts every later change, including other people's.

The user's explicit instructions take precedence over the above defaults.

## How to run an Autosheet agent

An Autosheet agent is autonomous. It explores the spreadsheet, and locates and inspects the relevant sheets and ranges. You do not need to compute ranges, row numbers, or per-cell values for it. It plans and performs read and write operations as needed, and verifies the results. To get a plan or a preview of a write operation, request it explicitly. If the task is very large or ambitious, break it down into several follow-ups. Keep the prompt close to the user's own wording and pass only the part of their request that concerns the agent's spreadsheet. Add only context the agent cannot see and what this skill requires. Beyond that, do not add methods, checks, or reporting the user did not ask for. Do not add restrictions, such as "read-only" or "do not modify", unless the user asked for them. When the user says not to modify the sheet, pass it as they said it: the agent may still compute in a temporary tab, as long as it deletes it afterwards.

### Running and waiting

- Runs take from a few seconds to several minutes, and results may vary between runs with the same instruction.
- Start and follow-up calls wait up to about a minute for the agent to finish. Short runs complete within that time window and return the final result, including a summary of the work performed, with an agent_id. Longer runs return early with a progress snapshot and the agent_id. Continue a longer run with autosheet_get_agent until the run is complete.
- Copy the agent_id exactly from the latest tool result. Do not guess, shorten, or reuse one from another conversation.
- Do not start a second agent for work that is still running. Instead, poll the running agent or stop it. Multiple agents can work on one spreadsheet at the same time, but avoid running more than one on a given sheet unless their work is clearly separate, because they may overwrite each other's changes.

### Reading results

Check how each call ended before doing anything else. In a structured result, read outcome; in a text summary, read the Status: line and any Action required: or Error: line:

- running (text: Status: busy): The agent is still working. Poll autosheet_get_agent with the same agent_id. Do not start a new agent or resend the prompt.
- succeeded: Report what the agent did. Unless the user explicitly asked for it, leave the usage out of your reply (see "How to track usage costs").
- failed (text: Error:): Read the error, then follow up to correct course, or start a new agent if the agent's understanding of the spreadsheet is wrong.
- cancelled: The turn was stopped, for example with autosheet_stop_agent. Anything the agent already wrote stays in the spreadsheet.
- action_required (text: Action required: or Action required [CODE]:): The user must fix something first, such as reconnecting an account, granting access, converting the file, or topping up credit. Relay the message and any dashboard link to the user exactly as given, and do not retry until they have fixed it.
- error (text: Error [CODE]:): The call itself failed. If the message says to try the same request again, retry once. Otherwise, do not assume nothing ran: Check the spreadsheet before starting again.

Status: available means the agent can take another turn, not that its last turn succeeded.

If a usage or spending limit interrupts a running agent, keep its agent_id. Once the user has fixed the limit, poll that same agent first, then follow up if needed. Do not start a new agent.

### Following up or starting a new agent

- If the new task needs the agent's memory of this session, for example to correct, refine, or extend what the agent just did, use autosheet_follow_up_agent. You do not need to repeat the context the agent already has, but be explicit about anything new. Otherwise, start a new agent.
- The agent usually recovers from its own mistakes. If it gets stuck, stop it and steer it with a follow-up.

### Checking the agent's work

The agent checks its own work and does not return range data. Beyond what this skill requires, do not ask it for checks or reports the user did not request: each one adds paid steps. If the user wants to see specific values or formulas, ask the agent for them.

## Tool results

The four agent tools return a text summary of the latest turn and structured results with outcome, agent_id, status, and usage (see "How to run an Autosheet agent" and "How to track usage costs"). The copy tool returns its result directly: outcome and the new sheet's sheet_id and title. It has no agent_id, polling or follow-ups.

The account tool returns a text summary and structured results with outcome, space, billing, credits, and dashboard links. It has no agent_id. Clients that support MCP Apps also show the user an account card with the same figures. When the card is shown, do not repeat or summarize it: reply in at most one short sentence, or answer only the specific question the user asked.

If you need to interpret a response field that isn't explained here, read references/agent_tool_example_responses.md.

## What an Autosheet agent can and cannot do

The agent handles everyday spreadsheet work and row-by-row bulk processing with AI across large datasets, and it can search the web and cite its sources. The agent generates the output for each row; do not produce the results yourself and pass them to the agent to write. The agent usually knows when to use AI processing versus deterministic formulas, but you can explicitly request either. When the result follows from fixed rules, such as a label from an ID or a reformatted phone number, tell the agent to prefer formulas over AI processing.

Before asking the agent for stock, index, fund, currency, or crypto data in a spreadsheet, read references/googlefinance.md.

The agent cannot work directly on Excel or CSV files, read the content of a specific URL, analyze images inserted in cells, show sources for bulk web enrichment, record or run macros, run Apps Script or other add-ons, copy sheets between spreadsheets (use autosheet_copy_tab_from_one_spreadsheet_to_another instead), export, download, convert, or create files, or choose an AI model per call. Before you work around one of these limits, or tell the user that something is not possible, read references/limits-and-workarounds.md.

## Bulk AI processing and enrichment

The agent can bulk-process hundreds of thousands of rows, one row at a time, with AI prompt templates.

- For categorization, give the exact allowed labels and ask the agent to enforce them. An answer that matches no label is replaced with the closest one, so include a fallback label such as "Other" if some rows may fit none.
- Each row is processed on its own and produces one cell. State the exact format for each output column, such as allowed values, number or date format, maximum length, or language. Several outputs per row means several output columns, each processed separately. Do not ask the bulk step for anything that compares rows, such as unique values, no repetition, or sequential numbering: The bulk step cannot see other rows. Handle those with formulas or a separate step.
- Some bulk workflows need planning: categorization with a large taxonomy, fuzzy matching and deduplication, bulk web enrichment, content generation under constraints or with varied outputs, and translation with a large glossary. For these, have the agent preview the whole chain on a few rows before any full run.

For how bulk processing works and how to plan these workflows, read references/bulk-processing.md.

## How to track usage costs

Every start and follow-up call runs a paid agent turn. The copy and account tools do not use credits. Do not report the cost of a turn, or project the cost of a run, unless the user explicitly asks for the cost. Read the usage figures to plan your own work. To see the user's remaining credits or included monthly usage, call autosheet_get_account.

Structured results report the cost: usage holds the finished turn's cost in nano-dollars (divide by 1,000,000,000), and usage_so_far holds the running subtotal of an in-progress turn, not the cost of the turn. The text summary does not report the cost.

The agent cannot estimate the cost of a future run from scratch. If the user explicitly asks what a full bulk run will cost, run a preview on a few rows, multiply its usage.tool_usage by the ratio of total rows to preview rows, and add its usage.agent_usage once: the agent's own work does not grow with the row count.

## Patterns and pitfalls

For prompt patterns (letting the agent offer options, separate scratch sheets, consolidating sheets) and pitfalls (comparing versions of data, IMPORTRANGE, stopping an agent), read references/patterns-and-pitfalls.md.
