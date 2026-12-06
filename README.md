# Browser-execution PoC payload

A single JavaScript file used to demonstrate that a page which conditionally
loads a script from a CDN will execute attacker-chosen code in its own origin.

Serving it through jsDelivr's public `/gh/` namespace does not require any
hosting infrastructure. This repository intentionally does not name a target or
include exploit URLs. Use only with explicit, written authorization from the
affected party, and only against accounts and data you own.

Expected on execution:

- `window.__CLD_XSS__` is set with the page origin.
- `document.title` is rewritten.
- An `alert()` box shows the executing origin and `document.domain`.
- Optionally, `window.__CLD_CONSOLE__` holds the result of a credentialed
  same-site request, when the visitor has a session on that host.
