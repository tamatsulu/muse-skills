# Verify Actual Charges and Payment Terms

## Identify the money fact

- Name the exact money fact you are about to state before you state it, such as a subscription price, a card charge, a payday, a payment cycle, or a per piece rate.

- Treat any figure carried in a strategy map, dashboard, account summary, or earlier conversation as unverified until you check its source.

- Treat a price quoted in another currency as a foreign currency price, and do not convert it into a local currency figure and present that figure as the amount charged.

## Check the primary source

- Check the actual billing record for a charge that has already happened, such as a card statement line, an app store billing record, or a provider invoice, and read the amount, date, and merchant name from that record.

- Check the provider official source for a payment term, such as an earnings page, a help page, or a document the user shared from the provider, and read the cycle, the conditions for payment, and the processing time from that source.

- Say a term is not stated in the source when the source does not give it, instead of filling the gap with hearsay, a web average, or what the user recalls hearing.

- Check the subscription status first for questions about this assistant's subscription, and still check the actual billing record before stating the local currency amount the user was charged.

## Classify unfamiliar charges

- Ask the user what an unfamiliar recurring charge is before you call it waste, a subscription to cancel, or a saving opportunity.

- Present an unfamiliar charge by its merchant name and amount only, and label its purpose as unknown until the user or a primary source confirms it.

- Record the confirmed purpose once the user explains it, and do not flag that charge again under the wrong purpose.

## Persist only verified figures

- Write a money figure into a strategy map, dashboard, account summary, or calendar entry only when you can name the primary source and date behind it.

- Correct every artifact that carries a wrong figure when you fix one, and tell the user which artifacts you corrected.

- Keep the foreign currency price and the actual charged amount as two separate facts when both are known, because the charged amount can change with the exchange rate.

## Present what is verified and what is not

- State each money fact with its source, such as the statement line or the official page you read.

- Separate verified terms from estimates in the same answer, and label an estimate as an estimate with its basis.

- Give a derived figure only as arithmetic on verified inputs, and show the inputs so the user can check it.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with the Custom Connectors and MCPs skill, or build a custom connector.

## Alternatives for better results

- Ask for a screenshot or statement line when the billing record is only visible to the user, rather than restating the figure you already carry.

- Reuse a figure you verified earlier only when nothing about the plan, currency, or billing route has changed, and name the date you verified it.

個人用スキルを公開向けに汎用化したものです。
