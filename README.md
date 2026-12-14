
![VoidSec Animation](https://github.com/CypherNova1337/vid/blob/main/VoidSec.gif?raw=true)

### `./scoreboard --top`

> 🥇 **First place — SecureWV 17 CTF — 2026**

---

### `cat /etc/advisories`

Credited finder on five published GitHub Security Advisories in **Perses**, a CNCF Sandbox observability project.

| | Finding | Severity |
|---|---|---|
| [GHSA-58wc-w2cq-7vf3](https://github.com/perses/perses/security/advisories/GHSA-58wc-w2cq-7vf3) | SSRF in the datasource proxy — unauthenticated, reaches loopback, link-local and cloud metadata | **Critical 9.3** |
| [GHSA-9xx5-fhvg-w85w](https://github.com/perses/perses/security/advisories/GHSA-9xx5-fhvg-w85w) | Stored and reflected XSS via dashboard and panel link URLs | **Critical 9.3** |
| [GHSA-j8hv-r356-hfw6](https://github.com/perses/perses/security/advisories/GHSA-j8hv-r356-hfw6) | Unauthenticated full-database deletion via a single request | **Critical 9.1** |
| [GHSA-r457-39g6-wpc6](https://github.com/perses/perses/security/advisories/GHSA-r457-39g6-wpc6) | SQL proxy read-only restriction bypass | High 8.1 |
| [GHSA-63qw-3pm6-j4f3](https://github.com/perses/perses/security/advisories/GHSA-63qw-3pm6-j4f3) | Bypass of the list-endpoint path traversal fix | High |

**Upstream fixes, merged:**

- [PR #4535](https://github.com/perses/perses/pull/4535) — I wrote the patch for the SQL proxy bypass I reported. Rejects the file-writing SELECT forms that execute inside a read-only transaction, with a regression suite covering CTE, newline and whitespace-evasion variants alongside positive controls. Merged to v0.55.1.
- [PR #4512](https://github.com/perses/perses/pull/4512) — the project's security considerations documentation. Authentication-disabled default, datasource proxy behaviour, how referenced secrets attach to proxied requests, secret encryption at rest, least-privilege guidance for SQL backends.

Find it, fix it, document it. Three different skills.

---

### `whoami`

Just another soul who remembers the dial-up handshake and the glow of phosphor green text in dimly lit rooms. Back when knowledge wasn't locked behind paywalls, and #hack channels on IRC were buzzing with actual collaboration, not course advertisements. The landscape's changed, flooded with script-kiddie tutorials and overpriced "secrets."

**My philosophy? Simple:** Information *should* be free. Curiosity shouldn't cost you. If you're genuinely trying to learn, break things, understand systems – ask. I'll share what I know, no strings attached. If I can't help, I'll point you towards someone who might. Gatekeepers aren't welcome here.

---

### `grep // skills`

Been spelunking in the digital trenches for a while. My toolkit includes, but isn't limited to:

- `Web Application Shenanigans`: HTTP/S, authorization logic, injection, SSRF, path traversal and the normalization confusion between proxies and their backends. Most of what I report is a guard that exists and doesn't hold, or a fix that shipped and didn't close the class.
* `RF/SDR Sorcery`: Listening to the airwaves, decoding signals, understanding protocols that don't use TCP/IP.
* `Software Archaeology`: Reversing binaries, debugging, understanding compiled mysteries.
* `Hardware Whispering`: Talking to silicon via JTAG/UART, dumping firmware, bending hardware to do unintended things.

Still learning, always probing. Complacency is the enemy.

---

### `tail -f /var/log/writeups`

Longer-form work that won't fit in a repo — tooling teardowns, tradecraft I'd have wanted handed to me early on, and the occasional unflattering look at how this industry actually operates. **No paywall, no member-only posts — same as everything else here.**

[![Medium](https://img.shields.io/badge/medium-@cyphernova1337-000000?style=flat-square&logo=medium&logoColor=white)](https://medium.com/@cyphernova1337)

---

### `echo $TIP_JAR`

Everything here stays free. No paywalls, no "premium tier," no gated Discord. That isn't changing.

But if something of mine was actually useful to you — a tool you run, a repo I tore into and handed the findings back on, an answer that got you unstuck — and you feel like it, the jar's over here:

[![Buy Me a Coffee](https://img.shields.io/badge/buy_me_a_coffee-%E2%98%95-FFDD00?style=flat-square&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/Cyphernova1337)

> **Never required, never expected.** I won't ask for it in an issue, a PR, a DM, or a repo README — this page is the only place it lives. Ask me for help either way; the answer costs nothing.

---

### `nc cyphernova 1337`

Telegram is where I answer directly. Questions, findings, or a repo you want a second pair of eyes on — it's open.

[![Telegram](https://img.shields.io/badge/telegram-@Cyphernova1337-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/Cyphernova1337)

> **This is the only account that's me.** Anyone else using this handle isn't — and per the section above, I will never DM you asking for money, credentials, or access.

---

### `// System Message`

> "The best hacks are the ones that make people think, not just the ones that grant access."

---

`exit 0`
