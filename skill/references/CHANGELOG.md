# lead-loop changelog

- 2026-12-01 The hand-over window after 4 compactions moved from 50-70% to 30-50% context: a session that has been compacted 4 times hands over to a fresh session at the first safe point from 30%, and by 50% at the latest, never a 5th compaction.
- 2026-11-30 Improving this skill now uses a lessons log (references/LESSONS.md): log one tagged line the same turn, fold at 3 and before a compaction or handover. Field notes stay in references/FIELD-NOTES.md.
