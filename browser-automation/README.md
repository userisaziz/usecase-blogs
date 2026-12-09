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

Other results with Lightpanda: Google Careers returned links but empty titles. Bayt showed a Cloudflare check. Reddit returned a stub page. LinkedIn returned zero job cards.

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
