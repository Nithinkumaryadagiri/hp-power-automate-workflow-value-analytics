# Power Automate Workflow Value Analytics

Synthetic-data learning project built to practise the skills in the target job description. Not production or employer work.

Measures low code workflow runs by success rate, cycle time saved, failure reason and rework, so automation value is reported with evidence rather than assumed from launch counts.

## Stack
Power Automate Concepts, Python, SQL, Process Analytics

## Architecture
```mermaid
flowchart LR
 A[Synthetic input] --> B[Validation and scoring]
 B --> C[Guardrails and evaluation]
 C --> D[Ranked output and monitoring]
```

## Run
`python main.py` and `python -m pytest test_main.py -v`

## Limitations
Synthetic examples only; thresholds need real data, stakeholder review and security approval before operational use.
