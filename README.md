SWYNEX – Set Up Repository Workflow

1. Project Overview

This project demonstrates a structured Git and GitHub repository workflow as part of the SWYNEX Technologies Cloud and DevOps Internship – Task 01.

The project focuses on repository management, branch strategies, controlled development, protected release practices, and CSV data validation using Python.

2. Project Objectives

- Understand Git and GitHub repository management.
- Implement a structured branching strategy.
- Maintain protected development and release branches.
- Perform CSV data processing and validation using Python.
- Generate processed output files.
- Maintain project documentation and validation evidence.

3. Tools and Technologies Used

- Git – Version control.
- GitHub – Repository hosting and collaboration.
- Python 3.14.0 – CSV processing and validation.
- Visual Studio Code – Code editing.
- Windows Command Prompt – Executing Git and Python commands.

4. Git Branching Strategy

The project follows a structured three-level branching strategy.

- **main:** Contains the stable release version.
- **develop:** Used for integrating development changes.
- **feature branches:** Used for implementing individual tasks.

Branch Workflow

1. Create and maintain the main branch.
2. Create the develop branch.
3. Create feature branches from develop.
4. Commit changes to feature branches.
5. Push feature branches to GitHub.
6. Create Pull Requests for review.
7. Merge approved changes into develop.
8. Follow the protected release path before merging into main.

The project includes an active GitHub repository ruleset named **Protect main and develop**.

Refer to `docs/branch-worflow.md` for the workflow diagram.

5. Project Directory Structure

```text
SWYNEX-Set-up-repository-workflow/
|
|-- input/
|   |-- practice-data.csv
|   |-- data-dictionary.csv
|   |-- validation-template.csv
|
|-- output/
|   |-- processed-data.csv
|   |-- validation-results.csv
|
|-- docs/
|   |-- branch-worflow.md
|
|-- evidence/
|
|-- process_data.py
|-- README.md
```

6. Data Processing Implementation

A Python program named `process_data.py` is used to read and validate the sample CSV dataset.

Processing Steps

1. Read the input CSV file.
2. Check required fields.
3. Validate duration values.
4. Separate valid and invalid records.
5. Generate the processed output CSV.
6. Generate validation results.

Input Files

- `practice-data.csv` – Contains synthetic sample records.
- `data-dictionary.csv` – Describes the dataset fields.
- `validation-template.csv` – Defines the validation test cases.

Generated Output Files

- `processed-data.csv` – Contains successfully processed records.
- `validation-results.csv` – Contains validation test results.

7. Processing Results

The initial data-processing execution produced the following results:

| Metric | Result |
|---|---|
| Total valid records | 24 |
| Total invalid records | 0 |
| Processed output | Generated |
| Validation results | Generated |

All 24 records in the original sample dataset passed the initial required-field and duration checks.

Note: Separate execution of missing-field and constraint-violation test scenarios is still required.

8. Validation Approach

The project identifies three validation scenarios:

- T01 – Normal input.
- T02 – Missing or empty input.
- T03 – Constraint violation.

The detailed execution results will be updated after all three test scenarios are genuinely executed.

9. Assumptions

- All input records are synthetic practice data.
- The CSV file follows the defined column structure.
- The `run_id` field is treated as a text identifier.
- Duration values are expected to be non-negative integers.
- Required fields must not be empty.

10. Limitations

- The project uses sample CSV data rather than live production data.
- The current implementation performs basic validation.
- It does not use a database or cloud-hosted processing environment.
- Advanced data validation and automated deployment are outside the current implementation scope.
- Additional validation scenarios are required to verify error-handling behaviour.

11. Conclusion

This project demonstrates fundamental DevOps practices through Git and GitHub repository management, structured branching, Pull Request workflows, branch protection, and Python-based CSV processing.

It provides practical experience in version control, controlled development, data validation, and project documentation as part of the SWYNEX Technologies internship.

12. Project Status

Repository setup, branching workflow, branch protection, workflow documentation, and initial CSV processing have been completed.

Further validation testing and evidence collection are part of the remaining project activities.