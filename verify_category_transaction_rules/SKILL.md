# Verify Category Transaction Rules Before Advising Payment

## Identify the exact category first

- Name the platform, the transaction type and the item category before you state any payment rule, such as vehicles, real estate, tickets or digital goods.

- Treat category as part of the rule itself, because many platforms exclude specific categories from their standard payment management, escrow or buyer protection.

- Stop before advising a payment, a confirm receipt tap or a message to the seller until the category question is settled.

## Check the official rule for that category

- Open the platform official help or terms page for that exact category with `browser.open` or `browser.browse` and read the payment flow it describes.

- Record who receives the money, when they receive it, what fees apply to each payment method and whether any automatic payment, extension or refund deadline exists for this category.

- Quote or link the official page you relied on when you report the rule to the user, and label any point the official page does not settle as unverified instead of filling it from the general rule.

- Search for category exceptions even when you already know the general rule, because the exception is the part that changes what the user should do.

## Advise only inside the verified rule

- Give payment advice that matches the verified category flow, including whether pressing a decision or confirmation button moves straight to payment.

- Warn plainly when no escrow or holding step protects the user, and shift the advice to seller checks, paperwork and pickup arrangements before money moves.

- Compare payment methods by their verified category fee and protection, not by the fee or protection for ordinary items.

- Hold off creating calendar deadlines from a payment rule until the rule is verified for this category, and delete or correct any deadline you created from an unverified rule as soon as it falls.

## Correct a wrong rule completely

- Retract a wrong protection claim in plain words as soon as the official source contradicts it, and restate the correct flow in one short summary.

- Sweep every artifact built on the wrong rule, including messages drafted for the seller, calendar entries and payment comparisons, and fix or remove each one.

- Tell the user what changed for their decision, such as whether money already moved to the seller or is still held, before offering next steps.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with the Custom Connectors and MCPs skill, or build a custom connector.

## Websites

- [Yahoo Auctions](https://auctions.yahoo.co.jp/) for its official help on payment management and specific categories. Carry the exact item category and transaction stage into `browser.browse` and verify who receives payment and when.

- Use the official help or terms site of any other marketplace in the same way, carrying the exact category rather than the platform general payment rule.

## Alternatives for better results

- Ask the platform support desk in writing when the official help leaves the category flow unclear, and wait for that answer before advising payment on a high value item.

- Prefer an in person handover with paperwork checked on the spot when the verified category flow gives the buyer no holding or escrow protection.

個人用スキルを公開向けに汎用化したものです。
