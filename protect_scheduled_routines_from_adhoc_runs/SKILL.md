# Protect Scheduled Routines From Ad Hoc Runs

## Separate the extra pass from the routine

- Treat a sudden request to do a piece of work now as one extra pass when that same work also has a scheduled routine.

- Leave the scheduled job, its time and its scope exactly as they are when you accept the extra request, unless the user explicitly asks to change the routine itself.

- Run the extra pass with the scope the user asked for now, and do not present it as a replacement for, a catch up for, or an early run of the scheduled pass.

## Check the routine is still in place

- Check the scheduled job with `cron.list` before or after the extra pass when a matching job exists, and confirm it is still enabled at its usual time.

- Restore a job at its original time and scope at once if the extra pass removed, paused or moved it, and tell the user what you restored.

- Keep the result of the extra pass separate from the result of the scheduled pass, so a later report does not merge the two runs or claim the routine already ran.

## Report the distinction

- Tell the user in one line that the extra pass is done and that the regular routine still runs at its usual time.

- Name the routine and its next scheduled time when the user could reasonably wonder whether the extra pass replaced it.

- Change a routine only on an explicit instruction that names the routine change, such as a new time, a removal or a scope change, and confirm that change as a routine change rather than as part of the extra pass.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with the Custom Connectors and MCPs skill, or build a custom connector.

## Alternatives for better results

- Ask whether the user wants the routine itself changed when a request could be read either as an extra pass or as a reschedule, rather than guessing.

- Offer to run the extra pass and keep the routine when the user only needs the result sooner once.

個人用スキルを公開向けに汎用化したものです。
