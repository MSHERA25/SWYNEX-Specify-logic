# SWYNEX-Specify-logic
# Task 01: Specify Logic — Simulated Digital Controller

## 1. Overview & Tools Used
* **Project:** Simulated Digital Controller (SWYNEX VLSI Design Internship, Curriculum V2 / Task 01)
* **Tools Used:** Spreadsheet Editor (Microsoft Excel / Google Sheets) and plain-text CSV/Markdown editor.
* **Environment:** Local sandbox environment using synthetic practice data only. No personal data, credentials, or production systems were used.

## 2. Input Files & Field Definitions
* `practice-data.csv` (Original input, unchanged): 16 records (`T01`–`T16`) and 6 fields.
* `data-dictionary.csv` (Reference): Field definitions and units.

| Field Name | Type / Domain | Description |
|---|---|---|
| `case_id` | String (`T01`–`T16`) | Unique identifier for each test vector |
| `reset` | 1-bit Binary (`0`, `1`) | Controller reset signal |
| `enable` | 1-bit Binary (`0`, `1`) | Controller enable signal |
| `input_a` | 1-bit Binary (`0`, `1`) | Primary logic data input A |
| `input_b` | 1-bit Binary (`0`, `1`) | Primary logic data input B |
| `expected_output` | 1-bit Binary (`0`, `1`) | Controller logic output |

*Note: All sample data is synthetic. Additional edge-case inputs (`S01`, `S02`) created for validation are explicitly labeled as synthetic.*

## 3. Clock, Reset, and Input Assumptions
1. **Clock Behavior:** Synchronous, **rising-edge triggered**. Inputs are sampled and `expected_output` updates only on the rising edge of the clock.
2. **Reset Priority (`reset`):** **Active-high** (`reset = 1`). Has the highest priority—when `reset = 1`, `expected_output` is forced to `0` regardless of `enable`, `input_a`, or `input_b`.
3. **Enable Behavior (`enable`):** **Active-high** (`enable = 1`). When `reset = 0` and `enable = 0`, the controller is disabled and outputs `0`. When `reset = 0` and `enable = 1`, the controller performs a 2-input **AND** operation on `input_a` and `input_b`.
4. **Input Domain Constraint:** All logic signals must be strictly 1-bit binary (`0` or `1`). Missing/blank values are **never** silently replaced with `0`, and non-binary values are rejected as constraint violations.

## 4. Logic Specification & Truth Table
**Boolean Equation:**
`expected_output = (NOT reset) AND enable AND input_a AND input_b`

### Compact Truth Table (`X` = Don't Care)
| reset | enable | input_a | input_b | expected_output | Behavior |
|---|---|---|---|---|---|
| 1 | X | X | X | 0 | Reset Override (`T09`–`T16`) |
| 0 | 0 | X | X | 0 | Disabled (`T01`–`T04`) |
| 0 | 1 | 0 | 0 | 0 | Active AND (`T05`) |
| 0 | 1 | 0 | 1 | 0 | Active AND (`T06`) |
| 0 | 1 | 1 | 0 | 0 | Active AND (`T07`) |
| 0 | 1 | 1 | 1 | 1 | Active AND (`T08`) |

## 5. Original-to-Output Workflow (Reproducibility Steps)
1. **Preserve Originals:** Opened `practice-data.csv` and `data-dictionary.csv` and saved a separate working copy (`working-truth-table.csv`) without modifying the original input file.
2. **Analyze Input Vectors:** Grouped all 16 rows (`T01`–`T16`) by `reset` and `enable` states to derive the governing Boolean rule.
3. **Document Assumptions:** Recorded clock, reset, enable, and binary domain constraints before running tests.
4. **Validate Edge Cases:** Added two clearly labeled synthetic test cases (`S01` for missing input, `S02` for non-binary input) alongside normal case `T08` and logged expected vs. observed results in `validation-template.csv`.

## 6. Validation Summary
Full results are recorded in `validation-template.csv`:
* **T01 (Normal input — Row `T08`):** `reset=0, enable=1, input_a=1, input_b=1` -> Expected `1`, Observed `1` (**PASS**).
* **T02 (Missing/empty input — Synthetic `S01`):** `reset=0, enable=1, input_a=1, input_b=[blank]` -> Expected missing-input error flag (no silent default to `0`), Observed `ERROR: Missing input_b` (**PASS**).
* **T03 (Constraint violation — Synthetic `S02`):** `reset=0, enable=1, input_a=2, input_b=1` -> Expected rejection for violating `{0, 1}` constraint, Observed `ERROR: Non-binary value (input_a=2)` (**PASS**).

## 7. Limitations
* **Combinational Snapshot Only:** `practice-data.csv` does not include explicit clock timestamps or multi-cycle state transitions, so synchronous rising-edge timing is documented as an assumption rather than measured from waveforms.
* **No Physical Timing Data:** Propagation delays, setup/hold times, and metastability are outside the scope of this CSV dataset.
* **Edge Cases Are Synthetic:** Because `practice-data.csv` contains only clean binary inputs, missing-value and out-of-range tests rely on synthetic test vectors (`S01`, `S02`).
