# Julieta: AI marketing director (Hyperagent)

## Problem
A small property-services company with 15+ service lines, a monthly test budget and no marketing team needed consistent output: a daily read on what is working, weekly reporting, on-brand content and research on referral partners.

## What the agent does
- Answers questions about the business using two reference skills: brand and service reference, and a 90-day plan (three channels, budget split, 30/60/90 day benchmarks).
- Drafts copy, researches the market and referral sources, builds a weekly dashboard.
- Runs on a schedule: a weekday brief to Slack, and a Monday dashboard plus memo with a week-over-week verdict.

## Evolution (the useful part)
| Version | Change | Why |
|---|---|---|
| v1 | Two skills; dual approval from both owners for everything | Start strict while trust is built |
| v2 | Any one of three people can approve; brand rules become a hard rule for every deliverable; added a playbook skill; scheduled briefs | Dual approval blocked work when one owner was unavailable; off-brand output appeared when a request did not mention branding |
| v3 | Content publishes without approval; **ad spend still needs one approval** | Approvals on content were friction with no real risk, while spend commits the client's money and had been promised explicitly in a meeting |

## Lessons
- **Approval should follow risk.** Gate money, not words.
- **Duplicated rules drift.** In v3 a bug surfaced: the old approval rule survived inside an embedded skill after the prompt was updated. Fix: the rule now has one source and an audit step across every place it is stored (prompt, embedded skill, standalone skill, scheduled invocations).
- **Brand as a non-negotiable rule** worked better than brand as a suggestion, because the agent applies it even when the request is silent about it.
- **Be honest about unconnected tools.** Ads, business profile and field-service integrations were still pending, so the spend gate was preventive rather than blocking a live integration, and the changelog says so.
