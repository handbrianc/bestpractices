# Design

## Numbering verification (proposal-time)

| Domain | Corpus max at proposal time | Assigned | Note |
| --- | --- | --- | --- |
| DS-G | 30 | DS-G31 | |
| SC-G | 45 | SC-G46 | |
| EV-G | 31 | EV-G32 | |
| AI-P | 32 | AI-P33 | Review initially suggested AI-P20; taken (Vol 7 §2.1 AI-P1-P3, series reaches AI-P32). Renumbered. |
| AR-G | 18 | AR-G19 | |
| QA-G | 43 | QA-G44 | |
| UI-G | 35 | UI-G36 | |
| DF-G | 51 | DF-G52 | |
| AI-G | 101 | AI-G102 | |

Tasks 1.1 re-verifies at apply time.

## Placement rationale

- **DS-G31 → Vol 2 §4.2**, not §7 (threat controls) or §8 (vulnerability management): §4.2 already owns abandonment as a certainty ("projects die, maintainers burn out... licenses flip"); the missing piece is precisely the watching that turns that certainty into a managed event. DS-G11 and the license-flip rule trigger on health events; DS-G31 owns the trigger source.
- **SC-G46 → Vol 3 §3.3**: recovery/reset is authentication surface by function, and §3.3's conservative framing ("the control the rest of the system trusts") is the right home. The grounding paragraph ties it to §3.3's own asymmetry argument.
- **EV-G32 → Vol 6 §5**: §5 owns processing quality and ends on the three-guards synthesis (lag/error/reconciliation). EV-G32 adds the fourth verification discipline - replay/contract exercise - as acceptance evidence, the eventing counterpart of DA-G5's restore drill. Inserted before the closing paragraph so the synthesis still closes the section.
- **AI-P33 → Vol 7 §2.1**: the adaptation choice is a placement decision (what enters the system to adapt the model), and §2.1 is the placement section. The existing "three principles" interlock paragraph is left byte-identical; the new statement follows it with its own bridge, framed as the decision the three principles set up but do not state. Ownership stays clean: Vol 2 §9 owns models as dependencies (versioning, pinning); AI-P33 owns only the choice among adaptation methods, citing Vol 2 rather than restating it.
- **AR-G19 → Vol 8 §6**: the styles section's pricing vocabulary scales naturally to the estate level; §7 (governance) supplies the record-and-review machinery by citation. Placed after §6's selection miniature, which ends on single-system extraction - the estate statement completes the ladder upward.
- **QA-G44 → Vol 10 §2.2**: QA-G1 already requires "coverage targets by risk" in the strategy without ever bounding what coverage means; the statement lands next to the strategy statements it interprets.
- **UI-G36 → Vol 11 §4**: extends §4's ownership through-line (UI-G9's shadow-copy prohibition) to the storage layer and adds the offline degradation path the volume never names. Appended after UI-G34 (the most recent appended generation) to keep the original statement sequence untouched.
- **DF-G52 → Vol 12 §7**: the learning loop captures failures reactively (DF-G24) and changes rules (DF-G25/G26); outgoing sampling is the proactive counterpart - the factory auditing its own shipped output. Inserted between DF-G26 and DF-A5 so the anti-pattern still closes the section.
- **AI-G102 → Vol 15 §3.1**: the audit marked it borderline; verified against Vol 7 §5.2, which carries delegated-authority identity and loop bounds (AI-P10-P12) but never the ask-versus-proceed split. §3.1 is the contract family (AI-G65-G67, AI-G98-G101); AI-G102 is the same contract discipline applied to the agent-principal boundary - the human-facing counterpart of AI-G67, placed beside it.

## Interaction with the narrative punch-up (applied separately, no change proposal needed)

The narrative additions were applied as purely additive prose under the existing "Statement volumes carry section narrative" requirement (byte-identical statement lines; two run-on statements, OP-G28/29 and SC-G34/40, left verbatim with clause walkthroughs added beneath them). This change's statements are new lines only; at apply, `git diff --numstat` must show additions exclusively. Where narrative passages reference a round-2 subject (e.g., the QA coverage table's framing), the apply pass checks the narrative cites the new identifier rather than leaving the rule unnumbered.

## Checklist convention

Volumes differ: some checklists mirror every guardrail of their section (Vol 13's §6 mirrors its G-statements one-to-one), others are selective. Tasks 3.1 follows each volume's own convention rather than forcing nine new C-items.
