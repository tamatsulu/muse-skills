# Verify Data Sync Before Reporting

## Inventory the source first

- Count the records in the source before you build or run the sync, broken down by the categories the user cares about.

- List the edge categories explicitly, such as all day events, recurring items, irregular items and items with no time or no due date.

- Write down one or two specific records from each category that you will look for on the destination side after the sync runs.

## Run and reconcile

- Run the sync or import once, then read the destination back through its own surface rather than trusting the build or job status.

- Compare the destination count with the source count and investigate any gap before you report, including a result of zero items.

- Spot check the named records from each edge category on the destination and confirm their dates, titles and category survived the transfer.

- Check that a scheduled sync job actually ran and produced the expected count, using `cron.list` and the job result, instead of treating a created job as a working sync.

## Report only what you verified

- Report the source count, the destination count and the categories you spot checked when you tell the user the sync is done.

- Name any category you could not verify and say the sync is partial, rather than presenting a hand copied or untested copy as linked or live.

- Reconcile again after the first scheduled run, because a manual first run does not prove the recurring job carries new records.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with the Custom Connectors and MCPs skill, or build a custom connector.

## Alternatives for better results

- Prefer a live read from the source at report time over a copied snapshot when the connector offers one.

- Ask the user to name one record they expect to see when the source categories are unclear, and use that record as the spot check.

個人用スキルを公開向けに汎用化したものです。
