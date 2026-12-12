# Muffet (A2 web (fork))

Registered for free Muffet v2.11.10 link checking. Canonical package, hardened runner, Cloudflare Pages template and the 230-repository registry live in `kingdarkmn/agent-skills-hub` under `tools/muffet-package/`.

Activate: set `TARGET_URL` in `muffet.env` to the published URL, or wire the Pages-build gate from the canonical template into this project's build output. Internal-link gate in the build is preferred; external crawl stays warn-only, rate-limited, retries=0, 429 = stop.
