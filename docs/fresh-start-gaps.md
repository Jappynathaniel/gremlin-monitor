# fresh-start against the Gate 1a pilot: gaps

For the engineer. Compares the `fresh-start` branch of the session platform (as its README describes it, 2026-12-01) with the pilot in [cofounder-handover.md](cofounder-handover.md) and [repo-screening.md](repo-screening.md). Not checked against the code.

## Verdict

`fresh-start` is a sound capture harness: per-session isolation, an assistant gateway that holds the real key, Wakapi behind the ingest door, egress allowlist, consent first, submit to a collector. It is aimed at a hiring product. What Gate 1a measures (hidden-test scoring, rubric, blind reviewer verdicts, the four habits) is not built yet.

## Gaps, in build order

| # | Gap | Why it blocks Gate 1a | Smallest fix | Done when |
|---|---|---|---|---|
| 1 | No hidden tests, no rubric | The 90% agreement target compares our scores with reviewers'. No scores, no comparison | A package format (codebase ref, flaw list, hidden tests, rubric) and a runner that applies the submitted diff to a fresh clone and runs the hidden tests offline, writing one result per flaw | One package scores a known-good and a known-bad diff correctly, three runs in a row |
| 2 | Terminal commands not recorded | Habits 1 and 2 (tests after an assistant change; checking a claim) happen mostly in the terminal. Reviewers need time pointers. The consent draft also says the terminal is recorded | Record the editor's terminals (for example `script` or asciinema per shell) and send the record through ingest like a submission | A reviewer can find "ran pytest at 00:41" in the packet |
| 3 | No 10-minute code snapshots | Promised in the consent draft; gives reviewers the path, not just the end state | A timer in the editor container committing the working tree to a hidden ref (or diffing to the collector) every 10 minutes | Snapshots for a full test session are in the record |
| 4 | One planted change per task | A pilot package needs 6 to 10 flaws, about 3 of them doc contradictions | Allow a task's starting change to carry many flaws, each tied to its hidden test and rubric item; keep folding it into the last commit | A package with 8 flaws starts Ready and its history shows none of them |
| 5 | Catalogue repos fail the screening checklist | FastAPI template, PetClinic (Apache-2.0) and Express Boilerplate are famous, two need databases, only one is Python | Replace with the 3 repos picked from the co-founder's shortlist (due Fri 4 Dec). Repo name and URL stay out of anything the volunteer sees | 3 screened entries, Python, offline tests passing |
| 6 | No reviewer packets | Rule 3: reviewers never see a name, our results or an experience band. Step 2 is sent only after step 1 is back | An export that builds the step 1 and step 2 plain-text forms from a session record, with the label, AI review, hidden-test results and usage left out | The co-founder has a sample of both forms (handover job 4) |
| 7 | Links only work on the console's computer | Volunteers are remote | SSH local port forward to the server, using the keys volunteers already send. Test the cookie and host-name behaviour through the tunnel | One volunteer finishes a session through the tunnel |
| 8 | Consent and data handling | No retention period or audience in the text; no deletion tooling; India's DPDP Act review pending | Consent text from the co-founder's draft after the lawyer reads it (bump the version). A command that deletes one session's raw data, and one that deletes everything 90 days after the Gate 1a report | Lawyer-approved text live; deletion tested |
| 9 | Pilot settings | Plan is 90 minutes and one pause of up to 10 minutes; up to 3 volunteers on their own Claude login | Default the live limit to 90. Decide whether a pause is needed or the "clock keeps running" rule is enough. Own-login sessions are not supported: build it or drop it from the plan | Settings agreed and set |
| 10 | Assistant providers | DeepSeek (stores data in China) and Together widen what the lawyer has to clear | For the pilot, allow one provider. Pick it before the consent text is finalised, because the text names it | One provider in `.env`, named in the consent |
| 11 | The word "gremlin" | Banned with volunteers | Check that it does not show inside the editor (hostnames, env, paths, window titles) | Grep of the editor's environment shows none |

## What fresh-start already settles

- **Assistant.** OpenCode behind our own gateway, not Claude Code. That makes question 1 to Anthropic (Claude Code for candidates) low priority. Questions 3 (naming, if the provider is Anthropic) and 4 (high-risk employment use) still matter.
- **AI review** gives no score and needs consent v5. Keep it out of reviewer packets (gap 6) so it cannot bias them.
- **Usage record** gives cost per session for the Gate 1a report.

## Open questions

- Is the pilot run on `fresh-start`, or does it stay a manual setup until Gate 1a and `fresh-start` is the product after it? The order above assumes the pilot runs on it.
- Who owns the `cyberhades21/gremlin-monitor` repository, and does the handover point to it?
