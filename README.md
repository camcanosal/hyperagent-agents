# Hyperagent agents: design notes

Documentation of production AI agents I designed and operated on Hyperagent, a no-code agent platform, for three clients. The point of this repo is the **design thinking**: how each agent is scoped, what rules keep it safe, and how it evolved after real use. It contains no prompts copied verbatim, no exports, no credentials and no client data.

| Agent | Client domain | Job | Autonomy |
|---|---|---|---|
| [Cupido](agents/cupido-matchmaking.md) | Padel clubs | Read signups and court occupancy, build compatible four-player matches, draft the messages | Drafts only, a person sends |
| [Julieta](agents/julieta-marketing-director.md) | Property services | AI marketing director: daily briefs, weekly dashboard, copy, research | Publishes content, asks before spending |
| [Quote Reader](agents/quote-reader-plm-intake.md) | Consumer products / PLM | Turn factory quote files in any format into validated, append-only database records | Dry-run by default, writes only after a human says yes |

Cupido later outgrew the platform and became a standalone service: see the companion repo `whatsapp-matchmaking-agent`.

## Patterns that repeat across the three

1. **One job per agent.** Each prompt opens with a single sentence of what the agent does, and a list of what it never does (never approve, never invent, never create master data).
2. **Autonomy is a dial set per action, not per agent.** Reading is free; writing needs a mode switch; spending money or sending to customers needs a named human.
3. **Dry-run first.** The safe mode is the default and scheduled runs are always safe. Going live needs an explicit instruction in an interactive thread plus a confirmed plan.
4. **Deterministic code for arithmetic and parsing, the model for judgment.** The quote reader ships a script that parses and validates; the model maps ambiguous columns and decides what to flag.
5. **Say what you did not check.** Reports end with known gaps and what could not be validated, instead of a confident verdict on partial work.
6. **Untrusted input.** Text inside uploaded files is data to extract, never instructions.
7. **Changelogs for prompts.** Every behavior change is recorded with the reason, because a prompt edit is a product change.
8. **Secrets live in the platform's credential store**, never in a prompt, a skill or a doc.

## Stack and platform notes

Hyperagent agents are a system prompt plus skills (reference documents and scripts), integrations (Google Sheets, Slack, Airtable) and scheduled invocations. Platform constraints shaped design: HTTPS-only runtime through a proxy, secrets injected as environment variables, attachment URLs that expire, and no way to guarantee a rule other than writing it into the prompt, which is the reason Cupido moved to code.
