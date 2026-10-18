# Events removed on 2026-10-19 (version 1.0.3)

Rows whose wall-clock onset falls inside a gap of an EDF+D recording, where the file has no data. Each file here has the
header and the removed rows exactly as released in version 1.0.2 (onset = wall clock from the EDF header start), at the
same relative path as the BIDS file. The rows also remain in the deposit annotation CSVs (sourcedata/annots).

- `sub-PennEPI02152/eeg/sub-PennEPI02152_task-monitoring_run-03_events.tsv`: 2 row(s), onset(s) 10057.0, 10057.0 s (wall clock) in a recording gap
- `sub-PennEPI02197/eeg/sub-PennEPI02197_task-monitoring_run-02_events.tsv`: 1 row(s), onset(s) 44966.0 s (wall clock) in a recording gap

See README.md, section "Event onsets on the stored-data time axis".
