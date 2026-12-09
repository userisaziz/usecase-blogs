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

One logged-out run per site, plain launch. "Pass" means we counted links, elements or text. We did not check that individual job cards or PR rows are usable.

| Area | Site | Lightpanda | Patchright | Agent Browser |
|---|---|---|---|---|
| Jobs (India) | Foundit | **Pass** (22 links, 5 s) | Access Denied | Access Denied |
| | Wellfound | **Pass** (37 links, 6 s) | **Pass** (10 s) | **Pass** (30 s) |
| | Instahyre | Loads, 30 links (not verified as job cards) | Cloudflare | Cloudflare |
| | Indeed India | Cloudflare | Blocked | Blocked |
| Jobs (Saudi) | Bayt | **Pass** (56 jobs found) | not tested | not tested |
| | NaukriGulf | **Pass** (79 links) | not tested | not tested |
| | stc careers | Loads, only 4 job links | not tested | not tested |
| | Aramco careers | Landing page, 0 job links | not tested | not tested |
| | GulfTalent | Cloudflare | not tested | not tested |
| | Indeed Saudi Arabia | Cloudflare | not tested | not tested |
| GitHub | Profile, PR list, repo search, repo page | **Pass**, all 4 | not tested | not tested |
| Reddit | www and old subreddit pages | Empty, then a stub | not tested | not tested |
| | New-posts page, user page | **Pass** | not tested | not tested |
| LinkedIn | Job search | Zero job cards | not tested | not tested |

Results are inconsistent: Bayt hit Cloudflare in one run and passed in another, and the same subreddit returned an empty page once and a full page once. Google Careers returned links with empty titles. Obscura was not run on these sites.

**Which tool each site uses:** Naukri, Foundit and Wellfound use a Lightpanda scan with a signed-in browser fallback. Bayt and NaukriGulf use Lightpanda with a retry. GitHub uses `gh`. Reddit uses the connected Reddit app. LinkedIn uses the real browser. Foundit, Instahyre, Indeed and GulfTalent need a human in a real browser.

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
