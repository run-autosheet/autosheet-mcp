# Bulk AI processing and enrichment: how it works

Read this before planning a bulk task or estimating its progress. The rules for labels, output formats, and previews are in SKILL.md.

The agent can bulk-process hundreds of thousands of rows, one row at a time, with AI prompt templates.

- The agent writes one prompt template per output column. Each template can use several input columns.
- The prompt templates run one output column at a time, respecting dependencies between columns. Within each column, the template runs row by row: For each row, its column placeholders are filled with that row's data.
- Speed: Bulk processing runs at up to about 1,000 rows per minute. The actual speed depends mostly on the AI model and provider.
- Polling for progress: Bulk runs can take minutes or even hours. Poll with autosheet_get_agent. Results report row counters for each bulk step (rows processed, errors, and total), so after the first poll you can estimate the remaining time from the elapsed time and the rows completed.
- Bulk processing works for generating or rewriting content, and also for reviewing and scoring.
- You can chain bulk operations, or ask the agent to orchestrate the chain.
- The agent can apply cleanup rules to each answer before writing it: Force answers into a list of allowed values, trim whitespace, change case, strip stray punctuation, quotes, or list numbering, or apply a find-and-replace pattern. The agent picks rules from the task, but you can ask for them. For categorization, give the exact allowed labels and ask the agent to enforce them. An answer that matches no label is replaced with the closest one, so include a fallback label such as "Other" if some rows may fit none.
- Each row is processed on its own and produces one cell. State the exact format for each output column, such as allowed values, number or date format, maximum length, or language. Several outputs per row means several output columns, each processed separately. Do not ask the bulk step for anything that compares rows, such as unique values, no repetition, or sequential numbering: The bulk step cannot see other rows. Handle those with formulas or a separate step.
- Some bulk workflows need planning: A single AI pass over every row is often less accurate and more expensive than a short chain that first narrows the work, for example deduplicating values before matching them, or selecting only the relevant glossary terms for each row. This applies to categorization with a large taxonomy, fuzzy matching and deduplication, bulk web enrichment, content generation under constraints or with varied outputs, and translation with a large glossary. For these, have the agent preview the whole chain on a few rows before any full run, following "Before changing data or spending credits".
