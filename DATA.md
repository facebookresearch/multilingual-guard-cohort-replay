# Recorded counts and reference

This reader checks the OpenAssistant intake census, before any guard scoring.
It does not reproduce cohort selection, guard or judge outputs, or error rates.

`observations.json` contains 41 anonymous `[initial, reviewed]` counts from
the recorded intake manifest. `reviewed` counts items that passed the recorded
human-review step; where the manifest had no entry, the count is zero. Row
multiplicity is retained and rows are sorted; there are no partition names,
item identifiers, labels or text. Replay validates each pair, adds the columns
and counts nonempty initial partitions. `reference.json` contains three
separately frozen cohort claims for those totals. It has no inputs to the
computation. No other dataset or recorded model output is included.
