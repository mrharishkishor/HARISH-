# Project report — Student Task Manager

## Problem statement
Students need one place to track assignments and deadlines rather than scattered notes.

## Objectives
Deliver a responsive, accessible and dependency-free local web app with validated records and meaningful summaries.

## Methodology
1. Define record schema and validation rules.
2. Build responsive input form and dashboard.
3. Persist records in browser storage and update summary.
4. Implement filters, search, deletion and JSON export.
5. Run automated model tests and outline manual UI verification.

## Expected outcomes
Create and delete tasks; mark completed or reopen; subject, deadline and priority; status and text filters; browser persistence and JSON export.

## System design
User → browser UI → model validation → browser local storage → dashboard. No network service is required.

## Security and privacy
Input is rendered as text rather than raw HTML; user data stays in browser storage. Local storage is not encrypted and can be accessed by other scripts on the same origin. Export files may contain private data. No authentication or audit log.

## Future scope
Optional encrypted backup, import, user accounts, analytics and cloud sync.

## Demo checklist
- Launch the app and add a valid record.
- Show a rejected invalid record and update summary.
- Demonstrate filtering and record deletion.
- Reload to show persistence; export JSON.

## Evidence
Add your own screenshots, demo recording, team information and rubric mapping after running the project. No unverified evidence is claimed.
