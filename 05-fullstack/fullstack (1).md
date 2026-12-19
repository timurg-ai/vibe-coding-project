# Full-Stack: Data, Access Rules, Edge Cases, Deploy

> Module 5 · Full-Stack. Add data schemas, access rules, and edge cases; stress-test and deploy.

## Deployed link

_The working, shareable link that survives real users._

https://facilities-valuation-app.tg-advisory-0287.chatgpt.site/

## Data schema

| Entity | Key fields | Notes |
|---|---|---|
| comparable_transactions | d, name, buyer, transaction_month, service_focus, ev_ebitda_multiple, source_url | Public, read-only catalogue of 12 UK sector acquisitions. Each deal has a source. Reference-only deals are excluded from the valuation median and range. |
| invites | id, user_id, sender_email, recipient_email, status, created_at, expires_at, responded_at | Stores invitations and responses. The Pilot dashboard reads counts and statuses from Supabase. Signups are tracked separately in Supabase Authentication → Users. |

## Access rules

_Who can see / do what? Where are the auth boundaries?_

Anyone can view the deal catalogue and use the valuation calculator. Creating and viewing invitations requires signing in. Supabase row-level security limits invitations and saved valuation cases to records whose user_id matches the signed-in user. Saved memos and comparable selections inherit access from their valuation case. The prototype calculates valuations and prepares memos in the browser.

Recipients can accept or decline using a valid, unexpired invitation link. If two responses are saved before expiry, the last valid save wins.

## Edge cases hardened

| Case | Before | After |
|---|---|---|
| Empty / first-run state | Missing valuation inputs and an empty invitation list showed text prompts. | Get Started focuses the first missing valuation input or the recipient email field. |
| Bad / malicious input | The valuation checked numeric inputs. Invitation access was based on the sender’s email address. | Valuation inputs are validated. Supabase checks invitation recipients and response tokens, and enforces ownership using the signed-in user’s ID. |
| Failure / offline | A catalogue failure prompted a page refresh. Invitation failures appeared as status messages. | Loading skeletons show while records load. Inline errors offer Retry. These changes passed browser testing in the updated build. Verification on the public Display.dev page is pending. |

## Stress test results

_What you threw at it, and what held / broke._

Offline recovery

Before: When the connection dropped, the sign-in form had no Retry button. Users had to submit the form again manually.

After: I opened the live app, switched Chrome DevTools to Offline, and submitted the sign-in form. The app showed an inline connection error and a Retry button. The form stayed responsive. I restored the connection and clicked Retry. Supabase responded with the expected invalid-credentials message for the test account, confirming that the request reached the server again.

Result: Passed. The app recovered from a lost connection without a page reload.
