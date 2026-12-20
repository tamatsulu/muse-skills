# Check a Deadline Against Its Current Edition

## Confirm the edition and year first

- Identify the edition number and the year on every source before you take a deadline from it.

- Treat a source with no year, no edition number, or a year before the current year as unverified for this year.

- Add the current year and the edition number to your search query when you look for a recurring exhibition, open call, subsidy, or exam.

- Compare the edition number in the source with the edition number the organizer now advertises, and stop when they differ.

- Treat a deadline that already passed earlier in the current year as a sign the source may belong to a prior year, and recheck it before you present it.

## Verify the deadline on the official source

- Open the organizer official page or official notice with `browser.open` and read the deadline there.

- Prefer the organizer official page over an aggregator summary, a social post, or a search snippet when the two disagree.

- Read the fee, the submission method, and the venue or recipient together with the deadline, so one confirmed detail does not stand in for the rest.

- Use `browser.browse` when the official notice is a PDF or a page that `browser.open` cannot read, and say plainly when you still could not open it.

- Name the edition, the year, and the official source beside every deadline you present.

## Present deadlines without false urgency

- Present a deadline as current only when its source names the current edition and year.

- Label a deadline unverified when you could not confirm it on the current official source, and do not urge the user to act on it.

- Correct a wrong deadline at once when you find the error, name the wrong date you gave, and state what is now confirmed and what is still unverified.

- Keep each deadline separate when several deadlines cluster in one period, and give each one its own verified status.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with the Custom Connectors and MCPs skill, or build a custom connector.

## Alternatives for better results

- Ask the user which edition or year they mean when the official source is silent and the choice changes the deadline.

- Set a reminder only after the deadline is verified, so an unverified date never becomes a scheduled alert.

- Keep a short list of verified deadlines with their edition, year, and source, and reuse it instead of searching the same event again.

個人用スキルを公開向けに汎用化したものです。
