# Route Supervised Work Through Its Supervisor

## Give the task to the supervisor first

- Check whether the work falls in a domain that already has a named supervisor or monitor role before assigning any worker or starting the work yourself.

- Treat a supervisor role file, checklist or standing instruction as the supervisor brief, never as supervision by itself.

- Stand the supervisor up as an actual agent for one off work with `subagent.spawn`, giving it the role file, the task, the exact approved content or choices, and the evidence that will count as done.

- Ask the supervisor what is needed and let the supervisor commission or direct the worker where it can, instead of instructing the worker directly and calling your own use of the checklist supervision.

## Wire recurring supervision into the real mechanism

- Put the supervisor instruction into the actual scheduled job, watchdog or check that runs the recurring work, so a named role is read by a running mechanism rather than assumed to act on its own.

- Verify the wiring after changing it by reading the saved job or check back and confirming the supervisor step, its evidence and its report destination are present.

- Name it plainly when no running mechanism can carry the supervisor step, and carry the step in the current conversation instead of reporting the role as if it were already supervising.

## Verify from the supervisor report, not the worker claim

- Have the supervisor check the finished result itself against every item on its checklist, on the actual artifact, page, post or record the user will see.

- Require the supervisor to report each item as verified with its evidence, failed with the gap, or unverified with what blocked the check.

- Act on every gap the supervisor reports, then have the same supervisor recheck the corrected result before you report the work done.

- Report completion to the user from the supervisor evidence, and name any item still unverified rather than smoothing it into a done report.

## Keep the roles separate

- Let the supervisor verify and report while the worker or you make the change, when the supervisor cannot operate the surface where the change happens.

- Make the repair yourself when the supervisor reports a failure it cannot fix, then return the result to the supervisor for verification instead of only passing the failure report to the user.

- Ask the user only for the decision the supervisor report shows is genuinely theirs, with the verified facts and the remaining gap stated first.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with the Custom Connectors and MCPs skill, or build a custom connector.

## Alternatives for better results

- Give one supervisor several related items from the same domain in one brief when they share a checklist, so the whole surface is checked at once and stale items beside the new work are caught too.

- Record a repeated gap in the supervisor checklist itself, so the next run checks for that exact failure before delivery rather than after the user spots it.

個人用スキルを公開向けに汎用化したものです。
