# We Benchmarked the "Deadly Combo" for Browser Automation. Here's What Actually Worked

*Tested 2026-12-10 on a Mac, logged out, single runs. Timings are rough.*

A popular stack for browser automation is going around: Claude Code to build, Agent Browser to map flows, Patchright to run them, Browser Use as a self-healing fallback, and Lightpanda or Obscura as a fast path. It looks great on paper. We tested it for a real job: scanning public job lists and applying to jobs, with five AI agents sharing one person's accounts.

The short version: **the idea is right, but half the tools lost on real sites.**

## The idea worth keeping

Explore a flow once with a model, compile it into a script, and call the model again only when the script breaks. Daily reruns then cost zero tokens. This part of the stack held up.

## The benchmark

Each tool loaded each page once. Naukri needed to return 20 job cards with title, company and link.

| Tool | Naukri | GulfTalent | Time per page |
|---|---|---|---|
| **Lightpanda** (via browser-use) | **Pass**: 20 cards | Passed once, Cloudflare check the next time | ~11 s (includes startup) |
| **Patchright** (Chromium 148) | Fail: "Access Denied" | Cloudflare check | 10 to 18 s |
| **Agent Browser** 0.45.0 | Fail: "Access Denied" | Cloudflare check | 2 to 6 s |
| **Obscura** 0.2.8 (plain build) | Fail: script crashed, 3 links, no jobs | Cloudflare check | 3 to 5 s |

## Every site we tried (2026-12-10)

Logged out, plain launch, no stealth, one run per tool per page unless noted. Counts are links or elements, not validated job cards or PR rows. Every Cloudflare, "Access Denied" or "Prove your humanity" page was treated as a stop.

| Site | Lightpanda | Agent Browser | Patchright | Obscura |
|---|---|---|---|---|
| Foundit | Pass (22 links) | Access Denied | Access Denied | not run |
| Wellfound | Pass (37) | Pass (37, 30 s) | Pass (37, 10 s) | not run |
| Instahyre | Loads, 30 links (unverified) | Cloudflare | Cloudflare | not run |
| Indeed India | Cloudflare | Blocked | Blocked | not run |
| Bayt | Cloudflare in 2 of 3 runs, one pass | Cloudflare | Cloudflare | Cloudflare |
| GulfTalent | Cloudflare | Cloudflare | Cloudflare | Cloudflare |
| NaukriGulf | One pass (79 links), then an empty page | Site can't be reached | HTTP2 error | JS-disabled shell |
| Indeed Saudi Arabia | Cloudflare | Blocked | Blocked | Cloudflare |
| Aramco careers | Loads, no job cards | Timed out | Timed out | Loads, no job cards |
| Humain careers | Page shell only | Cloudflare | Cloudflare | Cloudflare |
| GitHub repo, issues | Pass (1 to 3 s) | Pass (slow) | Pass | Repo pass, issues failed |
| GitHub PR, trending | Pass | Failed (empty page) | Pass | PR pass, trending partial |
| Reddit | Inconsistent: one page empty, two pages pass | Blocked ("Prove your humanity") | 0 post links | Timed out or failed |
| LinkedIn job search | 0 job links | **Pass** (60 links, 10 s) | Pass (60, 17 s) | Partial |
| LinkedIn company page | Timed out | **Pass** (3 s) | Pass | Pass |
| LinkedIn public profile | Pass | Pass | Pass | Partial (sign-in form) |

### GitHub detail (2026-12-10)

One pass per page per tool, logged out, plain launch, no stealth. No login wall, Cloudflare check or CAPTCHA appeared. Counts are regex counts on the rendered HTML.

| Tool | Page | Time | Result |
|---|---|---|---|
| Lightpanda | Repo vercel-labs/skills (file rows) | 3 s | Pass, 38 |
| Lightpanda | PR Overclocked1999/dualstack-mcp/pull/5 | 2 s | Pass, 4 comment blocks |
| Lightpanda | Issues list vercel-labs/skills | 1 s | Pass, 25 |
| Lightpanda | github.com/trending | 2 s | Pass, 12 cards (title came back with an odd prefix, probably from the wrapper; timings may be low because the server was already running) |
| Agent Browser 0.45.0 | Repo | 33 s | Pass, 38 (slow) |
| Agent Browser 0.45.0 | PR | 6 s | Fail: empty HTML, daemon "EOF while parsing" |
| Agent Browser 0.45.0 | Issues | 23 s | Pass, 25 (slow) |
| Agent Browser 0.45.0 | Trending | 5 s | Fail: empty HTML, daemon EOF |
| Patchright | Repo | 10 s | Pass, 38 |
| Patchright | PR | 13 s | Pass, 4 |
| Patchright | Issues | 8 s | Pass, 25 |
| Patchright | Trending | 8 s | Pass, 12 |
| Obscura 0.2.8 | Repo | 32 s | Pass, 38 |
| Obscura 0.2.8 | PR | 32 s | Pass, 4 |
| Obscura 0.2.8 | Issues | 35 s | Fail: a V8 core module timed out |
| Obscura 0.2.8 | Trending | 15 s | Partial, 12 cards, did not run cleanly |

Lightpanda is best on all four GitHub pages (about 1 to 3 s), with Patchright as fallback. For PR status, `gh pr view --json` is faster and more accurate than any browser. Not tested: signed-in pages, search, code view, Actions, repeat runs (no variance), rate limiting.

**What this shows:** no tool wins everywhere. Lightpanda is fastest and best on GitHub and some job boards but unreliable on Reddit, LinkedIn and Cloudflare sites. Agent Browser is best on LinkedIn. Results also vary between runs: Bayt and NaukriGulf passed once and failed on a later run.

**Which route each site uses:** GitHub uses `gh` (Lightpanda for public pages). Reddit uses the connected app. LinkedIn uses Agent Browser, with Patchright as fallback. Naukri, Foundit and Wellfound use a Lightpanda scan with a signed-in browser fallback. Bayt, GulfTalent, NaukriGulf and Indeed need a human in a real browser. Not tested: signed-in pages, repeat runs, Obscura's scrape and mcp modes, and individual job or listing pages.

## Fallback candidates (2026-12-10)

Camoufox (modified Firefox) and Nodriver (custom Chrome over CDP) tried on pages that blocked the other tools. One pass per page, headless, logged out, read-only, fresh browser each time; times include launch. Stagehand, Skyvern and Crawlee were not run: they don't address bot blocking. Nodriver was not run on LinkedIn, since it would duplicate Patchright.

| Site / page | Camoufox | Nodriver |
|---|---|---|
| LinkedIn job search (AI engineer, Bengaluru) | Pass, 43.3 s: 9,000+ roles title, 120 card elements (Lightpanda returned zero here) | Not run |
| LinkedIn company page (Microsoft) | Pass, 26.2 s | Not run |
| LinkedIn public profile | Fail, 32.1 s: HTTP 999, sign-up wall | Not run |
| Naukri search | Inconsistent: 32.7 s loaded title and 1,391 chars but 0 job cards (selector may be wrong); 50.1 s returned an empty page | Fail, 8.0 s: Access Denied |
| Naukri public job page | Pass, 51.0 s: full title and 3,529 chars of job text, no login wall | Fail, 7.9 s: Access Denied |
| Reddit r/coolgithubprojects listing | Pass, 23.2 s: 32 post links, no wall | Fail, 7.6-11.2 s: "Prove your humanity" |
| Reddit r/programming listing | Pass, 24.5 s: 5 post links, no wall | Fail: "Prove your humanity" |
| Reddit post page | Partial, 52.1 s: title and author, 718 chars of body, probably no comments (may be render delay) | Fail: "Prove your humanity" |

Verdicts:
- **Camoufox:** read-only third fallback after Agent Browser and Patchright. Works on Reddit listings and single Naukri job pages. Does not help on LinkedIn public profiles and is unreliable on Naukri search, so Lightpanda stays the Naukri read route.
- **Nodriver:** blocked on every page it ran on (Naukri, Reddit). Dropped.
- **Routing unchanged:** LinkedIn Agent Browser then Patchright; Reddit the connected app; Naukri Lightpanda logged out. None of this was tested on signed-in sessions or apply runs.

Caveats: all single passes. Rerun the Naukri search (selector check) and the Reddit post page (longer wait) before treating them as settled. Setup: the ~1.2 GB Camoufox download stalled in its own fetcher and was fetched by hand with curl; Nodriver needs Python 3.10+ (run under 3.12 with system Chrome).

## Why the Chromium tools lost

Naukri refused the plain headless Chrome that Patchright and Agent Browser launch. Lightpanda got through only because the site doesn't recognise it. That is luck, not a feature, so keep a fallback.

## What we deliberately did not do

We did not run the stealth features of Patchright or Obscura. Their purpose is to defeat bot detection, and the accounts at risk (Naukri, LinkedIn, Reddit) belong to a real person. A Cloudflare, hCaptcha or "Access Denied" page is a stop sign for us. A human does that step.

## The stack we actually run

1. **Claude Code:** explores a flow once, then saves it as a script.
2. **Lightpanda:** daily scans of public, logged-out list pages only. Naukri works today. GulfTalent needs a retry and a keyword filter.
3. **Plain Playwright on the user's own signed-in Chrome:** applying and anything behind a login.
4. **Browser Use:** fallback when a saved script hits a pop-up or a changed layout.
5. **Agent Browser:** mapping flows in the real signed-in Chrome.
6. **Patchright and Obscura:** installed, benchmarked, parked.

Per site, the right tool is often not a browser at all: **`gh`** for GitHub, the **connected app** for Reddit, the **real browser** for LinkedIn.

## Rules for a multi-agent team

- Anything that applies, posts, comments or messages goes through the signed-in browser, and the person sees the exact text first.
- Every application gets a row in a record, so nothing is applied to twice.
- No agent bypasses a bot check.

## Caveats

Single runs, one machine, one day. Sites change, and GulfTalent already behaved differently between two runs. Re-run the benchmark before trusting a result for long.
