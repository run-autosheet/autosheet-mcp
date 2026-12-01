# Autosheet patterns and pitfalls

## Common patterns and use-cases

- If you prefer to resolve an ambiguity by asking the user, say so in your prompt to the agent, and it will offer you options, which you can then present to the user. Follow up with their choice.
- The agent uses formulas and helper ranges to check its own work, and may place them in the working sheets. If you want these, and any other scratch work, kept in separate, temporary sheets instead, say so in your prompt.
- You may want to ask the agent to report any decision where it departed from a literal reading of your instructions, for example after discovering how the spreadsheet is actually laid out.
- To consolidate sheets from several spreadsheets into one, use the autosheet_copy_tab_from_one_spreadsheet_to_another tool. Each copy is added as the last sheet, titled "Copy of …". Formulas that refer to sheets missing in the destination can break.

## Troubleshooting and common pitfalls

- For usage, credit, or access problems, follow the action_required rule in "How to run an Autosheet agent": Relay the message and any dashboard link to the user exactly as given. If the user wants to see their plan status or remaining credits, call autosheet_get_account.
- If the agent is clearly going the wrong way, or the user asks you to stop it, call autosheet_stop_agent. Then course-correct with a follow-up.
- Comparing versions of data (diffing) is not a native operation in Google Sheets. Do not ask the agent for diffs or try to build them yourself; use helper ranges and formulas to compare data instead.
- IMPORTRANGE needs one-time access approval: The first time a spreadsheet imports from another spreadsheet, the user must click "Allow access" in the cell. The agent cannot approve it.
- Agents expire after a week or more without activity. If a follow-up fails because the agent has expired, start a new agent and include the context it needs.
