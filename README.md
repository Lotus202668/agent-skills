# agent-skills

Practical skills for personal AI agents, distilled from real day-to-day agent work: claiming free cloud/API resources end to end, and diagnosing chained proxy configurations on the real client path.

## Skills

### [free-resource-claim-and-wire](skills/free-resource-claim-and-wire/SKILL.md)

Claim a free server, API, or credits offer end to end and wire it into the user's tools. Verify the offer against the provider console and terms before announcing it, register without bouncing steps back to the user, prove the claim with a live check (SSH login, API call, balance read), wire it into dashboards and chat tools in the same turn, and schedule daily check-ins or expiry watches when the offer needs tending.

### [chained-proxy-diagnostics](skills/chained-proxy-diagnostics/SKILL.md)

Diagnose and build Mihomo/Clash chained proxy configs (front proxy plus exit node) that verify on the real client path. Isolate before rebuilding, keep DNS nameservers out of unverified proxy groups to avoid the DNS/tunnel deadlock, match url-test protocol to proxy type, cap health-check concurrency through narrow fronts, and verify cold latency the way the user actually connects — not just config syntax.

## License

MIT
