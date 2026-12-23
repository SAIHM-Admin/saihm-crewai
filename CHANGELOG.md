# Changelog

## 0.1.4

- Require `saihm-adapters` 0.1.4 or later. The local copy of your memories on your device is now
  encrypted under your key, including the one that an earlier release left there. A plan paid by
  card or M-PESA is found by itself, with nothing to set.
- Node.js 24.13.1 or later is needed. An older one raises `SaihmStartupError` with a message that
  says what to install. If other programs need the one you have, keep both and pass the full path
  of the new one as `node=`. If you must stay on Node.js 20 or 22 for now, keep
  `saihm-crewai==0.1.3` with `saihm-adapters==0.1.3`: that release writes its copy unencrypted,
  so set `SAIHM_RECALL_CACHE=0` and delete the copy that is already there,
  `~/.saihm/recall.*.json`. Keep the files with `.sealed` in their name: your AI clients use them.
  Each recall there then reads all your memories, from your allowance.

## 0.1.3

- Require `saihm-adapters` 0.1.3 or later. With `mcp` 2.x installed, 0.1.2 passed a call the
  service refused off as a success; 0.1.3 raises it. 0.1.3 also reports an unfinished
  free-join at start-up with `SaihmNoIdentityError`, raises `SaihmStartupError` for every
  start-up failure, and pins sidecar dependencies that had no known vulnerabilities when it
  was built.
- The README follows the `@saihm/mcp-server-pro` README: start free, add SAIHM to your app,
  what it costs (with the [pricing page](https://saihm.net/pricing)) and support. It now
  shows a runnable CrewAI registration (`set_memory_storage_factory`, then `Memory(storage="saihm")`).
- Package links add Issues and Changelog.
- With the default free-join key file, `saihm-adapters` 0.1.2 and later keep a local copy of
  your memories beside your key file, or in the file that `SAIHM_RECALL_CACHE_PATH` names, so
  recall is fast. That copy is not encrypted, and only your user account can read it. Setting
  `SAIHM_RECALL_CACHE=0` in every app that uses this key, MCP hosts included, stops new copies
  and leaves the existing one in place. To remove it, delete `~/.saihm/recall.*`, or
  `recall.*` in `SAIHM_HOME` if you set it; with `SAIHM_RECALL_CACHE_PATH`, delete that file
  and its `.lock` and `.tmp.*` files too. The README now says this.

## 0.1.2

- Require `saihm-adapters` 0.1.2 or later, which raises a clear `SaihmNoIdentityError` when
  live mode has no identity and bundles the current SAIHM client.
- Links point to https://saihm.net, this repository, the saihm-adapters repository and
  https://saihm-admin.github.io/saihm-demos/. The README says how to go live.
- This repository now holds the forwarding package itself. The earlier adapter code stays in
  its history and lives on in saihm-adapters.

## 0.1.1

`saihm-crewai` moved into the consolidated `saihm-adapters` package. Installing it pulls
`saihm-adapters[crewai]`; import from `saihm_adapters` (was `saihm_memory`).

