# Check the Reference and Current State Before Answering

## Extract the acceptance criteria from the reference

- Name the exact artifact, screen, or experience the user is pointing at before you answer, and treat matching that reference as the acceptance test rather than matching a feature list.

- Write out the criteria that make the reference what it is, such as a face that stays on screen, a call button that starts a call, or a control that must be visible in the current state.

- Ask what same means when the user shows a reference and the criteria are not clear, instead of substituting feature parity for sameness.

## Test each criterion against the tool or the current state

- Check each criterion one by one against the provider own source or the actual screen, and mark each one as supported, unsupported, or unverified.

- Distinguish a publish target, an embed, and a separate app that merely sits beside the tool, and never present one as another.

- Answer can do only when every criterion the user named is supported, and answer partly or not at all when one fails, naming the failing criterion first.

- Check the starting state before you give step by step instructions, including the empty or first time state, because a control that appears later may not exist yet.

- Ask for a screenshot or open the current screen when the starting state decides which steps apply, and revise the steps from what the screenshot actually shows.

## Recheck dates and plans against what changed

- Treat a date or plan carried from an earlier conversation as stale until you check why it was set and whether that reason still holds.

- State the reason behind a proposed date when you propose it, so the user can see when the reason has already passed.

- Fix the same stale assumption in every sibling plan, job, and file it appears in, and report which ones you changed.

## Present what you verified and what you did not

- Show the criterion by criterion result beside the answer, and label anything unverified as unverified instead of folding it into a confident can do.

- Lead with the limit that changes the conclusion, such as a chat only publish target or a control that is absent in the empty state.

- Offer the closest route that does meet the criteria as a separate option, and keep it distinct from the route the user asked about.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with the Custom Connectors and MCPs skill, or build a custom connector.

## Alternatives for better results

- Build a small throwaway test of the one criterion most likely to fail before you describe a full build, and report the test result instead of a prediction.

- Walk the reference and the candidate side by side with the user when a criterion is a matter of feel, such as a face staying present during a call, rather than arguing from documentation alone.

個人用スキルを公開向けに汎用化したものです。
