Below is a detailed breakdown of the `vulncov` JSON structure:

### `summary`
The `summary` object provides an overview of the entire analysis:

- **semgrep_input_file**: The name of the JSON file with Semgrep scan results (`semgrep_vulns.json`).
- **coverage_input_file**: The name of the JSON file with code coverage data (`coverage.json`).
- **uid**: A unique identifier (UUID) for this analysis session.
- **timestamp**: The date and time when the analysis was conducted.
- **number_vulnerabilities_input**: The total number of vulnerabilities detected in the Semgrep input file.
- **number_vulnerabilities_matched**: The number of vulnerabilities from Semgrep that were matched with executed lines in the test coverage data.

### `matched_results`
The `matched_results` array contains detailed information about each detected vulnerability that was matched with executed test cases. Each object in this array includes the following:

- **semgrep**: An object detailing a specific vulnerability identified by Semgrep.
  - **fingerprint**: A unique identifier for the vulnerability, often a hash value representing the location and nature of the issue.
  - **check_id**: The ID of the Semgrep rule that detected the vulnerability.
  - **rule_category**: The category of the rule, usually indicating the type of security issue (e.g., "security").
  - **vulnerability_class**: A list of classes that describe the nature of the vulnerability (e.g., "SQL Injection", "Cross-Site Scripting").
  - **impact**: The severity level of the vulnerability (e.g., "MEDIUM", "HIGH").
  - **message**: A detailed description of the vulnerability, its potential impact, and suggested remediation.
  - **lines**: The specific line of code in the source file where the vulnerability was detected.
  - **vuln_lines**: An array indicating the exact line numbers in the source code that are vulnerable.
  - **llm_suggested_fix**: A fix suggestion provided by the LLM. It includes a code fix and also a detailed explanation.

- **test_cases**: An array of test case objects that were executed and matched with the vulnerability identified by Semgrep.
  - **name**: The name of the test case.
  - **executed_lines**: An array of line numbers that were executed during the test case.
  - **matched_lines**: An array of line numbers that both correspond to the vulnerability and were executed during the test case.
  - **coverage_match_percentage**: The percentage of vulnerable lines that were covered by the test case.
