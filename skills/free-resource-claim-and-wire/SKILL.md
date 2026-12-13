# Claim and Wire Free Resources

## Verify the offer before announcing it

- Treat the post, link, or repository the user sends as a claim to check, never as the fact. Read the provider console, pricing page, and terms before you tell the user what the offer includes or ask them to decide anything.

- Check eligibility against the user's standing constraints first. Confirm whether registration needs a payment card, real name verification, phone verification, a domain, or a region the user cannot use, and say so plainly before starting.

- Verify what the free tier actually is. For a server, confirm the machine type, whether it gives root and SSH access, TUN support, open ports, and whether it is a real virtual machine or a narrower container or game server. For an API, confirm the exact free model names, quota, rate limits, and expiry, and note paid near name variants that would deduct balance.

- Read the terms for allowed use before planning around the resource. Check bans on proxy or VPN use, port scanning, automation, and multiple accounts, plus credit burn rate, idle deletion, and what happens when the balance runs out.

- State the verified facts and the trade offs in one short report. Separate what the console confirmed from what only the post claimed, and never announce a node type, price, or permission you have not seen in the console or terms.

## Register without bouncing steps back

- Do every step yourself that the saved login and the browser allow, including clicking through Google or other saved account sign in. Ask the user only for what is truly theirs, such as a captcha, a phone code, or a password they must set.

- State the exact password requirements before the user sets one, including minimum length and character rules, so one attempt succeeds. Route passwords and keys through the secure credential flow the product provides, never through chat or a file you write.

- When a key or token is masked or a first call fails, retry the self serve path once before asking the user to act. Copy what the console lets you copy, reissue where the provider allows it, and only then name the single manual step that remains.

- Stop at any card binding, payment, or real name step the user has ruled out. Report that the offer needs it and leave the account uncreated or unpaid rather than working around the constraint.

## Prove it live and wire it in

- Prove the claim with a live check before reporting success. Log in over SSH, call the API once with the exact free model, or read the balance and quota in the console, and report the numbers you actually saw.

- Wire the resource into the place the user asked for in the same turn, such as a chat room member, a dashboard, or a tracker. Update every existing dashboard or list that tracks this kind of resource before you report, so nothing claimed is missing until the user asks.

- Check whether the offer needs daily check ins, reward claims, or renewal to stay alive. When it does, schedule the quiet recurring claim and name the date or balance at which the user needs to decide something, such as creating a server once points reach the threshold.

- When activation waits on manual review, a waitlist, or an email, say what you are watching and schedule the check. Do not treat a pending application as a claimed resource.

## Report and tend it

- Report plainly what was claimed, what was verified live, what was left out, and what is blocked, with balances, quotas, and expiry dates as numbers. Name any terms risk once with its trade off, then follow the user's decision without raising it again.

- Keep secrets out of the report. Refer to a key by its last four characters at most, and never forward a link that carries proxy or account credentials.

- Watch burn rate on credit based resources and warn before the balance ends, not after. When a resource is exhausted, hibernated, or refused, report the state and the deletion deadline if one exists.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Compare two or three similar free offers on eligibility, allowed use, and burn rate before registering, when the user has not already picked one. One verified claim beats three pending applications.

- When the free tier cannot do the job the user wants, say which constraint blocks it and offer the nearest workable route, such as waiting for points to reach a creation threshold or using the resource for the narrower job it allows.
