# agent-skills

Practical skills for personal AI agents, distilled from real day-to-day agent work rather than written from theory. Each skill is a single `SKILL.md` playbook an agent can load when a matching task comes up: what to verify, in what order, and how to prove the result actually works before reporting success.

## Skills

### [free-resource-claim-and-wire](skills/free-resource-claim-and-wire/SKILL.md)

Claim a free server, API, or credits offer end to end and wire it into the user's tools.

- Verify the offer against the provider's own console and terms before announcing it — posts routinely overstate node types, thresholds, and what use is allowed.
- Check eligibility against the user's standing constraints first (payment card, real-name or phone verification, region), and stop at any step the user has ruled out.
- Register without bouncing steps back to the user; ask only for what is truly theirs, such as a captcha, a phone code, or a password they must set.
- Prove the claim with a live check — an SSH login, one real API call with the exact free model, a balance read — then wire it into dashboards and chat tools in the same turn.
- Schedule the tending the offer needs: daily check-ins, expiry watches, and the date or balance at which the user has to decide something.

### [chained-proxy-diagnostics](skills/chained-proxy-diagnostics/SKILL.md)

Diagnose and build Mihomo/Clash chained proxy configs (front proxy plus exit node) that verify on the real client path.

- Isolate before rebuilding: one exit node, one front proxy, a manual select group, and one variable changed per rebuild.
- Keep DNS nameserver traffic out of unverified proxy groups — a group that needs DNS to dial, with DNS that needs the group, deadlocks and every node shows red.
- Match the url-test address protocol to the proxy type, and cap health-check concurrency through narrow fronts so tunnels do not die under load.
- Verify the way the user actually connects, including cold latency — a passing syntax check proves nothing about dialing, DNS, or tunnel survival.
- Stop or retarget any patrol before switching its country or filter standard, so automation running the old standard cannot delete the new work.

## Using a skill

Copy the skill's folder into your agent's skills directory (for example `~/.muse/skills/` or your framework's equivalent), or point your agent at the `SKILL.md` file directly. The skills are plain Markdown with no dependencies, scripts, or credentials.

## Principles

These playbooks share a few rules that came out of the work behind them:

- **Verify before announcing.** A claim, a post, or a passing syntax check is not evidence. Read the console, run the live check, load the real page.
- **Finish the chain.** A claimed resource that is not wired in, or a config that is not tested on the real path, is not done.
- **Report plainly.** What was done, what was left out, and what is blocked — with real numbers, and secrets never in the report.
- **Respect the user's constraints.** Free means no card and no real-name verification when the user says so; their decision on a stated risk is final.

## License

MIT
