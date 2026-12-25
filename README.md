# Task 1: Specify Logic (Digital Controller)

## What I Did
For this first task, I analysed the given `practice-data.csv` file to figure out the logic for the simulated digital controller, wrote down the truth table with clock/reset assumptions, and tested three validation cases.

## Tools Used
- **VS Code** for viewing the raw CSV files and writing the Markdown/CSV outputs.
- **Local folder (`Task1_Specify_Logic`)** to keep the original files separate from my new output files.

## Workflow (Original to Output)
1. Copied `practice-data.csv`, `data-dictionary.csv`, and `validation-template.csv` into my working folder without changing anything in them.
2. Checked all 16 rows of `practice-data.csv` and found that the controller acts as an active-high enabled AND gate with an active-high reset (`output = (~reset) & enable & input_a & input_b`).
3. Wrote the full truth table and clock/reset assumptions in `truth_table.md`.
4. Tested one normal case from the dataset (T08) and two synthetic edge cases (missing input and non-binary input `2`), then logged the results in `validation-results.csv`.

## Limitations
- Right now this only covers basic functional logic. Timing delays, setup/hold checks, and actual Verilog simulation will be done in the upcoming tasks.
- Since all 16 rows in `practice-data.csv` are clean binary values, I created synthetic examples for T02 and T03 to test missing and invalid inputs.
