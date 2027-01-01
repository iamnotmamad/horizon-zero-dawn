# Horizon Zero Dawn — Playbook

Dated findings from the daily horizon scan. Newest first.
A path is "working" only after a real end-to-end test; otherwise it is labeled unverified.

## 2027-01-01 — baseline (skill created at Taha's order in Bale)

Working paths, in priority order:
1. **Bale bot bridge** `@persia_bot` («پایدی») — domestic internet, 5s poller hook
   `bale-bot-chat`, answers only Taha's user id, voice auto-transcribed, agent switch
   `/paydi` `/nila` `/echo` via Muse relay. Live-tested: text, voice, Echo relay.
2. **Telegram bot bridges** — Paydi/Nila/Echo each own bot, 5s pollers, group
   «گروه توسعه جغد». Live reply path after 2027-01-01 fix still awaits Taha's test.
3. **Muse app chat** — needs working international access (Tomato VPN).
4. **Email** — Gmail connected; last-resort trickle channel.

Health system: hook `bot-hook-health-check` every 30 min (heartbeat, unanswered
queue, getMe for Bale+Telegram), silent when healthy, wakes agent to repair on
failure. Nila (`nila-telegram-health`) and Echo run the same for their Telegram bots.

Known limits:
- Bale API: no reaction/seen method, no profile-photo setter, typing needs string chat_id.
- Nila relay through Bale not yet live-tested.

Next to verify:
- Telegram end-to-end reply after fix; Nila Bale relay; Tomato VPN installed-installer
  test on Windows/Linux; per-app routing on Taha's Android.
