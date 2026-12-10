# Autosheet limits and workarounds

Read this before working around a limit of the Autosheet agent, or before telling the user that something is not possible.

## What an Autosheet agent cannot do (and how to work around it)

The agent cannot currently:

- Work directly on Excel or CSV files (.xlsx, .xls, .csv, .tsv). The agent works only on Google Sheets spreadsheets. If the user wants, the file can be converted to Google Sheets, worked on there, and exported back to the original format. Ask the user before doing this, because they may not want a copy in their Google Drive, and Sheets does not convert Excel workbooks with high fidelity in many cases. For an Excel workbook, the user can also use the GPT for Excel add-in to work directly in the workbook.
- Read the content of a specific URL. The agent can only find information through web search.
- Analyze images inserted in cells. It can analyze images from public image URLs as part of bulk processing, so ask the user for a column of image URLs instead.
- Show sources for bulk web enrichment.
- Record or run macros. If you have computer use, use it for that directly; Autosheet is not needed.
- Run Apps Script or other add-ons. The agent can write a script, but cannot install or run it. If you have computer use, use it to set up and run the script.
- Copy sheets between spreadsheets. Use the autosheet_copy_tab_from_one_spreadsheet_to_another tool instead.
- Export, download, or convert spreadsheet files, or create new files. Use a Google Drive connector or computer use, if available.

## AI models

Autosheet uses three AI models, all set by the user in the Autosheet dashboard (https://dashboard.autosheet.com/): the default agent model, the default bulk model, and the default bulk model for web enrichment. The agent picks between the two bulk models per task, but neither you nor the agent can choose a model per call. If the user wants different quality, speed, or cost, point them to the dashboard's Models page.
