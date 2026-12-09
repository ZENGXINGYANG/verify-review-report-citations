# Verify review report citations

## Tell the reviewer that every citation must be traceable

- State in the review task that every quoted passage must come from the draft or revision file named in the package.

- Tell the reviewer to write that a passage could not be found when it is absent from that file instead of writing a passage from memory.

- Name the exact file and version the reviewer must cite so the reviewer never cites an earlier round or a different chapter.

- Ask the reviewer to give the paragraph or section location with each citation so you can find it again without searching the whole file.

## Grep every citation before you accept the report

- List every quoted passage in the report before you judge any verdict in it.

- Open the named draft or revision file with `muse.read` and search it for each quoted passage and keep only the citations you find there word for word.

- Treat a citation you cannot find as fabricated and void the whole report instead of accepting its pass or acting on its required fixes.

- Record how many citations you checked and how many you found with the review result so the next round can see the check happened.

- Do not trust a count or a location the reviewer gives you and re-locate each one yourself in the file on disk.

## Re-run a voided review on a clean basis

- Dispatch a fresh re-review on the same draft or revision with the traceable citation rule stated again in the task.

- Use a fresh conversation when the voided round mixed versions or quoted text from an earlier round.

- Accept the new report only after you search every citation in it against the same file and find them all.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with the Custom Connectors and MCPs skill, or build a custom connector.

## Alternatives for better results

- Ask the reviewer to list each citation with its file location before you start so a missing passage is visible at once.

- Apply `verify_rewrite_facts_against_source` to the draft itself when the review turns on facts the rewrite added.
