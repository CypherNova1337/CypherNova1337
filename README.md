
![VoidSec Animation](https://github.com/CypherNova1337/vid/blob/main/VoidSec.gif?raw=true)

### `./scoreboard --top`

>  **First place (SecureWV 17 CTF) 2026**

---

### `cat /etc/advisories`

Five advisories in **Perses** (CNCF Sandbox, observability) with my name on them as finder.

| | Finding | Severity |
|---|---|---|
| [GHSA-58wc-w2cq-7vf3](https://github.com/perses/perses/security/advisories/GHSA-58wc-w2cq-7vf3) | SSRF in the datasource proxy - unauthenticated, reaches loopback, link-local and cloud metadata | **Critical 9.3** |
| [GHSA-9xx5-fhvg-w85w](https://github.com/perses/perses/security/advisories/GHSA-9xx5-fhvg-w85w) | Stored and reflected XSS via dashboard and panel link URLs | **Critical 9.3** |
| [GHSA-j8hv-r356-hfw6](https://github.com/perses/perses/security/advisories/GHSA-j8hv-r356-hfw6) | Unauthenticated full-database deletion via a single request | **Critical 9.1** |
| [GHSA-r457-39g6-wpc6](https://github.com/perses/perses/security/advisories/GHSA-r457-39g6-wpc6) | SQL proxy read-only restriction bypass | High 8.1 |
| [GHSA-63qw-3pm6-j4f3](https://github.com/perses/perses/security/advisories/GHSA-63qw-3pm6-j4f3) | Bypass of the list-endpoint path traversal fix | High |

I also got two PRs merged upstream:

- [PR #4535](https://github.com/perses/perses/pull/4535), the fix for the SQL proxy bypass I reported. It blocks the SELECT forms that can still write files inside a read-only transaction, plus tests for the CTE / newline / whitespace tricks. Went out in v0.55.1.
- [PR #4512](https://github.com/perses/perses/pull/4512), their security considerations doc. Auth being off by default, how the datasource proxy behaves, how secrets get attached to proxied requests, encryption at rest, and what permissions to give SQL backends.

Reporting the bug is half of it. I'd rather hand back the fix too.

---

### `whoami`

Just another soul who remembers the dial-up handshake and the glow of phosphor green text in dimly lit rooms. Back when knowledge wasn't locked behind paywalls, and #hack channels on IRC were buzzing with actual collaboration, not course advertisements. The landscape's changed, flooded with script-kiddie tutorials and overpriced "secrets."

**My philosophy? Simple:** Information *should* be free. Curiosity shouldn't cost you. If your genuinely trying to learn, break things, understand systems - ask. I'll share what I know, no strings attached. If I can't help, I'll point you towards someone who might. Gatekeepers aren't welcome here.

---

### `grep // skills`

Been spelunking in the digital trenches for a while. My toolkit includes, but isn't limited to:

- `Web Application Shenanigans`: HTTP/S, authz logic, injection, SSRF, path traversal, and proxies that parse a URL differently than the app behind them. A lot of what I find is a check that's there but doesn't actually hold, or a fix that patched one payload and not the bug.
* `RF/SDR Sorcery`: Listening to the airwaves, decoding signals, understanding protocols that don't use TCP/IP.
* `Software Archaeology`: Reversing binaries, debugging, understanding compiled mysteries.
* `Hardware Whispering`: Talking to silicon via JTAG/UART, dumping firmware, bending hardware to do unintended things.

Still learning, always probing. Complacency is the enemy.

---

### `tail -f /var/log/writeups`

Stuff too long for a repo. Tool teardowns, things I wish someone had told me when I started, and now and then a not so flattering look at how this industry works. No paywall, no member-only posts, same as everything else here.

[![Medium](https://img.shields.io/badge/medium-@cyphernova1337-000000?style=flat-square&logo=medium&logoColor=white)](https://medium.com/@cyphernova1337)

---

### `echo $TIP_JAR`

Everything here stays free. No paywalls, no "premium tier," no gated Discord. That isnt changing.

But if something of mine actually helped you out and you feel like it, the jar's here:

[![Buy Me a Coffee](https://img.shields.io/badge/buy_me_a_coffee-%E2%98%95-FFDD00?style=flat-square&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/Cyphernova1337)

> Not required, not expected. I'll never bring it up in an issue, PR or DM, this is the only place it lives. Ask for help either way, it's free.

---

### `nc cyphernova 1337`

Telegram is the best way to reach me. Questions, something you found, a repo you want another set of eyes on, whatever.

[![Telegram](https://img.shields.io/badge/telegram-@Cyphernova1337-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/Cyphernova1337)

> This is my only account. If someone else is using the name it isn't me, and I'm never going to DM you asking for money, creds or access.

---

### `// System Message`

> "The best hacks are the ones that make people think, not just the ones that grant access."

---

`exit 0`
