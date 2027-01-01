# Horizon Zero Dawn — Playbook template

Copy this file into your own workspace and keep it dated, newest first.
A path is "working" only after a real end-to-end test; otherwise label it
unverified. Never write tokens, credentials, or private identifiers here.

## YYYY-MM-DD — baseline (skill installed)

Working paths, in priority order:
1. **Domestic messenger bot bridge** — bot username, poller interval, who it
   answers, live tests passed (text / voice / media / relay).
2. **International messenger bot bridge** — bot username, poller, live tests.
3. **Agent app chat** — what access it needs.
4. **Email** — last-resort trickle channel.

Health system: lightweight check every 30 minutes (heartbeat age, unanswered
queue, bot identity check), silent when healthy, wakes the agent to repair on
failure. Sibling agents run the same for their own bridges.

Known platform limits: list API methods that do not exist, quirks found by
live tests, and the workaround in use.

Next verifications: the real tests still owed before claiming health.
