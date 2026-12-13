# Chained Proxy Diagnostics

## Isolate before rebuilding

- Start from the smallest test that can fail. Pick one exit node, one front proxy, and a manual select group before building any url-test or fallback group.

- Verify the front proxy alone first with a real page load. A green front with a red chain points at the chain, not at the front.

- Change one variable per rebuild. Record what changed and what the client showed, so a red result narrows the cause instead of restarting the guessing.

- Check the client version and kernel before blaming them. Confirm what the user actually runs instead of assuming an old build.

## Keep DNS and health checks out of the deadlock

- Never route DNS nameserver traffic through an unverified proxy group. A group that needs DNS to dial and DNS that needs the group will deadlock and every node shows red.

- Match the url-test address protocol to the proxy type. An HTTPS proxy that only accepts CONNECT needs an https test address, not http.

- Cap health-check concurrency when the front is slow. Testing many exit nodes at once through a narrow front can kill tunnels that would survive one at a time.

- Treat a handshake that completes and then dies seconds later as a load or timeout problem first. Lower concurrency and raise timeouts before rewriting the whole config.

## Verify on the real path

- Run the syntax check, then verify the way the user will actually use it. Syntax passing proves nothing about dialing, DNS, or tunnel survival.

- Ask for a debug-level log with logcat enabled, captured during a fresh speed test on the failing group. An export with only app setup lines cannot diagnose dial failures, so say exactly which capture is needed.

- Include cold latency in acceptance. A first request that takes far longer than later ones can time out on the phone even when warm tests pass, so warm up with a page load before speed testing and report both numbers.

- Check platform limits before designing around them. A host without a tun device cannot build an OpenVPN tunnel, and a proxy-only host cannot run raw socket probing, so confirm those capabilities before promising a gateway or screening design.

## Deliver and maintain

- Deliver config files as chat attachments when link import has failed on the user's client. Warn plainly that configs and import links carry proxy credentials and must not be shared.

- Stop or update any patrol or watchdog before switching its country or filter standard. A patrol still running the old standard can delete the new work.

- Refresh candidate pools during long screening runs and skip already eliminated candidates. Screening a stale pool wastes thousands of tests with no passes.

- State what was verified, what only passed syntax, and what still needs the user's client test. Never present an untested rebuild as a fix.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Shrink to a diagnostic config with only proven nodes when a full config stays red. Fewer moving parts find the fault faster than another full rebuild.

- Re-screen for a faster front or exit when cold latency stays high after warm-up. Tuning timeouts cannot fix a front that is simply too slow.
