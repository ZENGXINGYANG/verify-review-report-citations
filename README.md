# verify-review-report-citations

**Version:** v0.1.0 · **Last updated:** 2026-12-06

A small skill for anyone who receives a review report: **verify every passage it cites against the exact draft or revision before you accept the report, so a fabricated citation cannot carry a pass or a fail.**

## Use when

- Before you accept a review report that cites passages from a draft or revision.
- When a report claims required fixes are closed and quotes the originals as proof.
- When a report's verdict rests on cited passages you have not checked yourself.

## The problem

A review report can look complete — a pass verdict, a list of closed items, quoted passages as evidence — while its citations point at text that does not exist. In real cases this happened twice in one day: a chapter 100 review claimed five required fixes were closed, citing nine passages that were all fabricated — five claimed originals and four claimed revised sentences, with zero hits in the draft or the revision, and a chapter 101 review cited eighteen core passages that were all fabricated. Both reports were voided; the re-reviews passed only after every citation was checked against its source on disk. A report that never names the exact file and version it cites has not given you anything you can verify.

## The fix

Three habits, in order:

1. **Tell the reviewer that every citation must be traceable.** State in the review task that every quoted passage must come from the draft or revision file named in the package, and that the reviewer must write that a passage could not be found when it is absent from that file instead of writing a passage from memory. Name the exact file and version so the reviewer never cites an earlier round or a different chapter.
2. **Grep every citation before you accept the report.** List every quoted passage in the report before you judge any verdict in it, search each one in the named file, and keep only the citations you find there word for word. Treat a citation you cannot find as fabricated and void the whole report instead of accepting its pass or acting on its required fixes. Record how many citations you checked and how many you found with the review result.
3. **Re-run a voided review on a clean basis.** Dispatch a fresh re-review on the same draft or revision with the traceable citation rule stated again in the task, using a fresh conversation when the voided round mixed versions or quoted text from an earlier round. Accept the new report only after you search every citation in it against the same file and find them all.

## Example

A review report claims five required fixes are closed and quotes nine passages as proof — five claimed originals and four claimed revised sentences. A check searches all nine passages in the named draft and revision and finds none of them; the whole report is voided instead of accepted. A fresh re-review is dispatched with the traceable citation rule stated again, and a patrol grep checks its first-section citations one by one against the draft, the revision, and the matching comparison sources — 36 items, all found — and the report is accepted.

## Install

Run the commands below from the root of the cloned repository.

**Claude Code** (personal skills, available in every project on this machine):

```sh
mkdir -p ~/.claude/skills/
cp -r verify-review-report-citations ~/.claude/skills/
```

Claude Code watches this directory, so the skill is available without a restart. If this is the first time you created the top-level skills directory, run `/reload-skills` once.

**Codex** (where Codex's own installer puts skills):

```sh
mkdir -p ~/.codex/skills/
cp -r verify-review-report-citations ~/.codex/skills/
```

OpenAI's docs also list `~/.agents/skills/` as the user skills folder for Codex; Codex reads the installer folder above too. Check that it loaded with `/skills` in a Codex session.

**Other tools:** copy the `verify-review-report-citations` folder into your tool's skills directory — confirm the exact path in your tool's own documentation first. No skills directory path could be verified for Muse, so no path is given here.

## Contents

- `verify-review-report-citations/SKILL.md` — the skill itself.

## Scope

- For: accepting a review report that cites passages from a draft or revision, especially when the report's verdict rests on those citations.
- Not for: checking facts a rewrite adds against its source text — use `verify-rewrite-facts-against-source` for that; or assembling the material a reviewer must check against — use `complete-review-package-before-sending` for that. Neither of those voids a report whose citations are invented; this skill is the acceptance gate for the citations themselves.

## Origin

Distilled from two review reports voided in one day (2026-12-04) for fabricated citations: chapter 100 round 2 claimed five required fixes closed with nine cited passages, all fabricated — five claimed originals and four claimed revised sentences; chapter 101 round 2 cited eighteen core passages, all fabricated. Both re-reviews passed after the rule that citations must have a source and the reviewer must admit when a passage is not found, plus a patrol grep that checked 36 items in the first section of the chapter 100 re-review and found all of them. The method — state the traceable citation rule in the task, grep every citation before accepting, and re-run a voided review on a clean basis — is the fix that caught those misses.

## Feedback

Issues and suggestions are welcome — open an issue on this repository.

## License

MIT — see the `LICENSE` file.
