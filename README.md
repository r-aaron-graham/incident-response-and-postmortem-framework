# Incident Response and Postmortem Framework

This repository contains templates and a small script to standardize
incident response and postmortem documentation.  The goal is to
encourage consistent, blameless analysis of incidents and capture
lessons learned to prevent recurrence.

## Operational response lifecycle

```mermaid
flowchart TD
    A[Detect and declare incident] --> B[Assign incident lead and severity]
    B --> C[Contain and mitigate]
    C --> D[Validate service recovery]
    D --> E[Build evidence-based timeline]
    E --> F[Identify contributing factors]
    F --> G[Assign corrective actions]
    G --> H[Verify effectiveness]
    H --> I[Close or reopen action]
```

This is a recommended operating process supported by documentation templates, not an automated incident orchestration engine.

| Phase | Recommended evidence |
| --- | --- |
| Declaration | Incident ID, severity, affected services and owner |
| Mitigation | Timestamped decisions and observed effects |
| Recovery | Service-level indicators and validation results |
| Analysis | Timeline, contributing conditions and uncertainty |
| Follow-through | Action owner, due date and measurable acceptance criterion |

For AI systems, include model and prompt versions, retrieval corpus version, policy decisions and trace identifiers when relevant. Redact secrets and sensitive user data before sharing incident artifacts.

## Contents

- **templates/**: Markdown templates for incident reports and
  postmortems.
- **postmortem_cli.py**: A simple script to generate new postmortem
  files with placeholder sections.

## Usage

Install the dependency with `python -m pip install -r requirements.txt`.
Generate a new postmortem:

```bash
python postmortem_cli.py --id INC-12345 --title "Outage in payment service" --output postmortems/INC-12345.md
```

Fill out the resulting file with details of the incident, including a
timeline, contributing factors, impact, and corrective actions. Existing files
are preserved. See the [completed synthetic example](examples/incident-example.md).

## Conventions

All incident reports and postmortems are stored under `postmortems/`
with filenames prefixed by the incident ID.  Encourage a culture of
blamelessness and focus on systemic improvements rather than
individual fault.