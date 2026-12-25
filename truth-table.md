# Task 1 - Digital Controller Logic

## Controller Logic
After checking all 16 rows in `practice-data.csv`, the logic is straightforward: the output (`expected_output`) becomes `1` only in one case (T08), when `reset` is 0, `enable` is 1, and both `input_a` and `input_b` are 1. In all other 15 cases, the output stays `0`.

Boolean equation:
`expected_output = (~reset) & enable & input_a & input_b`

## Clock & Reset Assumptions
- **Clock:** Assuming a rising-edge (`posedge clk`) synchronous design where inputs are checked and output updates on the positive clock edge.
- **Reset:** Active-high (`reset = 1` forces output to `0` regardless of other inputs), synchronous with the clock.
- **Enable:** Active-high (`enable = 0` keeps output `0`; `enable = 1` lets the AND logic work).
- **Input rules:** All four inputs (`reset`, `enable`, `input_a`, `input_b`) should only be `0` or `1`. If any value is missing, I will flag it instead of guessing or filling it with 0.

## Truth Table (from `practice-data.csv`)

| case_id | reset | enable | input_a | input_b | expected_output |
| :--- | :---: | :---: | :---: | :---: | :---: |
| T01 | 0 | 0 | 0 | 0 | 0 |
| T02 | 0 | 0 | 0 | 1 | 0 |
| T03 | 0 | 0 | 1 | 0 | 0 |
| T04 | 0 | 0 | 1 | 1 | 0 |
| T05 | 0 | 1 | 0 | 0 | 0 |
| T06 | 0 | 1 | 0 | 1 | 0 |
| T07 | 0 | 1 | 1 | 0 | 0 |
| T08 | 0 | 1 | 1 | 1 | 1 |
| T09 | 1 | 0 | 0 | 0 | 0 |
| T10 | 1 | 0 | 0 | 1 | 0 |
| T11 | 1 | 0 | 1 | 0 | 0 |
| T12 | 1 | 0 | 1 | 1 | 0 |
| T13 | 1 | 1 | 0 | 0 | 0 |
| T14 | 1 | 1 | 0 | 1 | 0 |
| T15 | 1 | 1 | 1 | 0 | 0 |
| T16 | 1 | 1 | 1 | 1 | 0 |