# Retry Mac Chrome Posting Before Fallback

Some services only work reliably through the browser on the user's own Mac (for example X, Facebook, YouTube Studio, or a Google Sites editor). This skill covers how to persist with that route, how to classify failures, and when to fall back to copy-paste text.

## Use the Mac Chrome route for Mac-only services

- Treat the services you have identified as Mac-Chrome-only as Mac-Chrome-only services.

- Start work on those services through the user's Mac Chrome only, and never attempt them through the cloud browser.

- Treat a 403 from the cloud browser on one of those services as the expected cloud block, not as evidence that the Mac or the Mac Chrome is unreachable.

- Explain a failure on one of those services as a thing that can only be done in the Mac Chrome, using the user's own framing, instead of leaving an unexplained cannot-enter report.

- Keep the banned routes banned while you retry, and never move a banned service's work to the cloud browser as a workaround.

## Work differently in a scheduled turn than in a main chat turn

- Do not attempt to open the Mac Chrome in a scheduled turn, because a scheduled turn cannot open a connection to it and the device browser starts only for a request the user makes in the app.

- In a scheduled turn, only prepare the text and image the job asks for, or skip silently when the job says to skip, and never diagnose the Mac state.

- In a scheduled turn, never report the Mac as not responding, locked, or unreachable, and never report a 403 or a verification challenge as a Mac problem, because the scheduled turn never reached the Mac at all.

- Apply the retry cadence in this skill only in a user initiated main chat turn, where the Mac Chrome connection can open.

- In a main chat turn, keep retrying on the cadence below and deliver the fallback only after the full hour, even when a scheduled turn earlier prepared the same post, except for a cloud landing handled by the app and extension check below and an authentication challenge handled by the account switch rules below.

## Classify the failure before you retry or report

- Decide first whether the Mac side is not responding, with the Mac asleep or Chrome closed.

- Decide separately whether the attempt landed in the cloud browser instead of the Mac Chrome, which is a broken Mac connection and follows the app and extension check below, not the retry cadence.

- Decide separately whether the Mac is responding but the site itself refuses, with a 403 or a verification challenge shown in the Mac Chrome.

- Apply the retry cadence only to the Mac-not-responding case.

- Report the site-side block and fall back in the site-refuses case, because retrying only repeats authentication prompts.

- Leave out which device the user messaged from when you explain a success or a failure, because a phone message can still use the Mac Chrome.

- Treat a success on another service through the same Mac as evidence the Mac is reachable, and retry the failed work at once instead of repeating an unreachable claim.

## Recognise a wrong surface landing and name the app and extension check

- Confirm the attempt actually landed in the user's Mac Chrome before you touch a Mac-only service there, and stop at once without signing in or posting when it landed in the cloud browser instead.

- Name the likely cause plainly at the first cloud landing, that a Mac app update or a disconnected Chrome extension can break the connection so attempts land on the cloud side, instead of reporting only that the connection did not reach the Mac.

- Ask for the smallest check in that order and no blind troubleshooting beyond it, first whether the Mac app has finished updating and is open, then whether the Chrome extension is enabled and connected in the logged-in profile.

- Pause repeated attempts on that Mac-only service while that check waits, because repeating the same attempt only lands on the cloud side again and can spawn stray cards and prompts, and keep the other channels moving meanwhile.

- Retry at once when the user says the app update finished or the extension is checked, and verify the retry landed in a Mac Chrome tab before you post.

- Offer phone posting or copy paste text only after that check has been named and the user cannot or does not want to do it, or after the full retry hour, and never as the first fallback for a cloud landing.

## Retry for a full hour before falling back

- Retry the Mac Chrome attempt about every 3 minutes when the first try times out, misses an approval or returns no result, rather than switching straight to copy paste text.

- In the Mac-not-responding case, keep retrying until one hour has passed from the first failure, and only then report the failure to the user, saying plainly that one hour has passed and retrying still does not connect.

- Deliver copy paste fallback text only after that one hour report, never before it, except for a cloud landing where the app and extension check was named and the user cannot or does not want to do it, and except for an authentication challenge that stops an account switch.

- Check whether Chrome is open and the needed page or extension responds between retries, and try again once that state changes.

- Treat a later success after retry as the normal outcome of this method, not as evidence that the user's sending device changed anything.

## Use only a profile that is logged into the service

- Try a second Chrome profile only when that service is already logged in on that profile and the extension answers there without a login prompt.

- Use the profile that is already logged into the service, and do not try a profile that has never logged into that service, because trying it can trigger a two factor prompt.

- Stop on a profile as soon as a login or two factor prompt appears there, and return to the logged-in profile instead of completing authentication on a profile the user did not set up for that service.

- Judge reachability only by whether the Mac is awake with the Mac app open, Chrome open on a logged-in profile and the extension connected there.

## Never disturb a working sign in to switch accounts

- Check whether the account already signed in, including a delegate session, can do the task before you touch the sign in state, and read the active account handle on screen before you post or edit.

- Never log out of a working account to sign in as another account automatically, and never start an automated re sign in or account switch on a sensitive service, because the fresh sign in can draw code, passkey and two factor checks that the working session never faced and can leave both accounts signed out.

- When the task needs the owner account and the current session cannot do it, stop before any logout and give the user the exact paste ready text for the app where the user is already signed in, or ask the user to switch accounts themselves, instead of forcing the switch in the browser.

- Treat a security code screen, a passkey or two factor prompt, or a rejected saved password during such a switch as a site side refusal, stop that route at once, and do not resend codes or resubmit the password to get past it.

- Give the paste ready fallback at once in that case, without waiting out the retry hour, because the hour is for a Mac that does not respond and not for an authentication challenge.

- When an account shows a lock or unusual activity notice, stop every posting attempt on that account until the user confirms they have unlocked it themselves, and after unlocking check whether the interrupted post was actually sent before you post it again.

## Judge the Mac state from real evidence

- Do not report the Mac as locked without direct evidence; many users disable automatic locking, so the screen may never lock on its own.

- Do not treat a single timeout or a permission card that never completes as proof the Mac is locked or unreachable, and retry instead of reporting that state.

- Retry at once when the user says nothing was displayed on the Mac or that they are sitting at the Mac, because that report outweighs an inferred lock or permission state.

- Report a Mac Chrome failure after the full retry hour has failed, and name what actually failed, such as the Mac not responding or Chrome not being open, except for a cloud landing, which you surface at once with the app and extension check above.

## Fall back cleanly

- Deliver the post text in a tap to copy code block when Mac Chrome posting still fails after the full retry hour, after a cloud landing whose app and extension check the user cannot or does not want to do, or at once when an authentication challenge stops an account switch, with any image the post needs attached.

- Say plainly that the direct post did not go through and that the copy paste text is the fallback, so the user does not have to guess the state.

- Verify the post on the public profile or page after a direct post succeeds, and report the verified result with its URL in the short completion form the job already uses.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with the Custom Connectors and MCPs skill, or build a custom connector.

## Alternatives for better results

- Ask the user to wake the Mac or open Chrome when the full retry hour shows the Mac asleep or Chrome closed, instead of repeating the same failed attempt beyond that hour.

- Schedule the post for a time the Mac is known to be awake when the work is not urgent and direct posting keeps failing.

個人用スキルを公開向けに汎用化したものです。
