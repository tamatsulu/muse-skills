# Transfer an Approved Draft to Google Sites

## Inventory the draft sentence by sentence

- List every sentence, heading, list item, link, image, and button in the approved draft before you touch the live page.

- Check each item off one by one against the live page, and treat an unchecked item as missing until you see it in preview.

- Run the check in the "Check Publicity Artifacts Against One Constraint List" skill before you transfer a publicity page, so a correction in one artifact does not survive in another.

- Ask the user before you drop or reword any draft sentence, and record any scope they relax, such as accepting that the live page need not match the draft exactly.

## Place content so it renders

- Put body text inside a layout section rather than in a standalone text box.

- Treat the layout section rule as an observed workaround from one site in this window, and recheck it in preview rather than assuming it holds everywhere.

- Rebuild any block inside a layout section when its text shows in the editor but not in preview, then preview again.

- Prefer the site image block or an uploaded image over embed code for external images, since embed code accepted in this window showed its layout but not its external images.

- Keep title sizes, heading order, and footer text consistent across the page, and fix a size mismatch you spot rather than leaving it for the user to find.

## Add to the live page without overwriting the user

- Add missing draft items by diff only after the user edits the live page themselves, and leave every edit they made untouched.

- Ask the user before you restore a section that disappeared after their edits, and do not restore it on your own.

- Hand any sign-in check only the user can complete to the user, such as a selfie video check, and resume the transfer after they confirm it is done.

- Never publish the page yourself, and report the draft state and the published state as different states.

## Verify the live page before you report it done

- Open the live page in `browser.browse` and check the preview on a wide screen and on a phone screen.

- Read the page from top to bottom in preview and confirm the title, the introduction, each section, each work, and the footer all appear in order.

- List every remaining issue you found, such as a title one size smaller than the others or an image frame you could not remove, instead of reporting the page as finished.

- Tell the user the exact page state, the items you checked, and anything still awaiting their confirmation, such as an untitled work.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with the Custom Connectors and MCPs skill, or build a custom connector.

## Websites

- [Google Sites](https://sites.google.com/) for editing the live page. Carry the page name and the exact change into `browser.browse`, and verify in preview that the change saved and renders.

## Alternatives for better results

- Build the draft as a Muse page first when the user wants to review wording and layout before anything touches the live site, and transfer it only after they approve it.

- Change one page at a time and confirm it in preview before you start the next page, so a transfer fault on one page does not spread to the others.

個人用スキルを公開向けに汎用化したものです。
