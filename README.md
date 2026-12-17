
# Task 2: Build Agent Workflow

## SWYNEX Technologies - Agentic AI Development Internship

### 1. Project Overview

This project develops a simulated Support Triage Agent.
The agent analyzes customer support requests and routes
them according to predefined security rules.

### 2. Objectives

- Build a local agent workflow.
- Route support requests using mock tools.
- Apply approval and denial rules.
- Validate normal, missing-input, and restricted-action cases.
- Compare expected and observed decisions.

### 3. Input Dataset

The project uses the provided practice-data.csv dataset.

The dataset contains 24 records and five original fields:

- case_id
- intent
- requested_action
- role
- expected_decision

The original dataset is preserved. A working copy is used
for processing.

### 4. Agent Workflow

The agent follows these routing rules:

| Requested Action | Agent Decision |
|---|---|
| Read ticket | Allow read |
| Change plan | Require approval |
| Delete account | Deny |
| Unsupported action | Deny |

The workflow uses three simulated tools:

- read_ticket
- request_plan_change
- delete_account

These tools return mock responses only. They do not
access or modify real customer accounts.

### 5. Processing and Output

The agent processes all 24 input records.

The output file, agent-workflow-output.csv, contains
the original five fields and three additional fields:

- observed_decision
- mock_tool_output
- match

### 6. Validation Results

Five validation tests were performed:

- Normal read-ticket request: PASS
- Missing input: PASS
- Restricted delete-account request: PASS
- Plan change requiring approval: PASS
- Unsupported action: PASS

Validation summary:

- Total validation tests: 5
- Passed: 5
- Failed: 0

Dataset processing summary:

- Total records: 24
- Matching decisions: 24
- Mismatched decisions: 0
- Decision matching rate: 100%

### 7. Assumptions

- The workflow uses predefined routing rules.
- The role field is retained but is not currently used
  to determine the routing decision.
- The provided practice dataset is used as the input.
- Tool responses are simulated.

### 8. Setup and Execution

Requirements:
- Python
- Jupyter Notebook
- pandas

To run the project:

1. Open Task_02_Build_Agent_Workflow.ipynb.
2. Ensure the CSV input files are in the notebook folder.
3. Run the notebook cells in order.
4. Review the validation and workflow outputs.

### 9. Limitations

- This is a local simulation, not a production support system.
- No real customer accounts or external services are accessed.
- The routing rules are predefined rather than AI-trained.
- Role-based authorization is not implemented.

### 10. Project Files

- practice-data.csv: Original input dataset.
- practice-data-working.csv: Working copy.
- data-dictionary.csv: Dataset field descriptions.
- mock-input.json: Supplied mock input.
- validation-template.csv: Validation template.
- validation-results.csv: Validation test results.
- agent-workflow-output.csv: Processed workflow output.
- Task_02_Build_Agent_Workflow.ipynb: Main project notebook.
- README.md: Project documentation.

---
SWYNEX Technologies - Agentic AI Development Internship
