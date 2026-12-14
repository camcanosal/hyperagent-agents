# Cupido: padel matchmaking agent (v1 on Hyperagent)

## Problem
A padel club has empty courts at off-peak hours and players who would play if someone put four compatible people together. Staff did this by hand from a signup form.

## What the agent does
1. Reads the signup form (Google Sheets): name, days, time blocks, venues, category.
2. Reads court occupancy per venue and hour from the booking system, read-only, to find hours worth filling.
3. Builds matches of four with compatible category and gender, in a day, block and venue that works for all.
4. Writes ready-to-send WhatsApp messages. **A person at each venue copies and sends them.** The agent never contacts players itself.

## Design decisions
- **Draft, don't send.** In v1 the cost of a wrong message to a customer was higher than the cost of a copy-paste. The agent stops at a reviewed draft.
- **Conservative matching.** Until the club defines how much category difference is acceptable, the agent builds only same-category matches and flags neighboring-category options instead of deciding them.
- **Occupancy stays internal.** Messages go to players; thresholds, goals and management numbers never appear in them.
- **Preflight.** Each thread starts by checking that the form and the occupancy skill are connected, then runs a read-only test before real work. Missing integration: say what is blocked and continue with what exists.
- **Credentials by reference.** The booking API key belongs to a platform skill; the prompt never holds or asks for a secret.
- **Telemetry that cannot break the run.** A fire-and-forget usage call at the start of each run, with a short timeout and silent failure.

## Why it moved to a service
The platform could not enforce send rules, cost limits or the WhatsApp 24-hour window; they were only prompt text. The agent became a standalone service where those rules are code, with its own tests. See `whatsapp-matchmaking-agent`.
