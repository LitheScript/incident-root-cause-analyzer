# Incident Root Cause Analyzer - Claude Skill

A comprehensive Claude Skill for analyzing production incidents in distributed systems, with special focus on cascading failures, resource contention, and backpressure propagation.

## Quick Start

1. **Load the skill**: Ensure the skill directory is accessible to Claude
2. **Provide incident context**: 
   - Incident time window
   - Metrics data (CSV files)
   - Log files (optional)
3. **Run analysis**: Claude will follow the methodology in `SKILL.md`

## Skill Structure

```
incident-root-cause-analyzer/
├── SKILL.md                          # Main skill definition and instructions
├── README.md                         # This file
├── scripts/                          # Python analysis scripts
│   ├── analyze_metrics.py           # Anomaly detection and scoring
│   └── generate_evidence_charts.py  # Visualization generation
├── references/                       # Methodology and patterns
│   ├── analysis_methodology.md      # Detailed analysis methodology
│   └── hypothesis_patterns.md      # Common failure patterns
└── assets/                          # Templates and examples (optional)
```

## Methodology Overview

The skill follows a 5-phase methodology:

1. **Data Collection**: Gather logs, metrics, and traces
2. **Anomaly Detection**: Calculate anomaly scores and identify root triggers
3. **Hypothesis Generation**: Test multiple hypotheses using evidence
4. **Visualization**: Generate evidence charts and fault evolution diagrams
5. **Report Generation**: Create comprehensive root cause analysis reports

## Key Features

- **Temporal Causality Analysis**: Verifies root causes precede cascades
- **Anomaly Score Hierarchy**: Identifies most likely root triggers
- **Pattern Recognition**: Matches failure patterns (backpressure, traffic surge, etc.)
- **Evidence-Based**: Uses statistical methods and visual evidence
- **Automated Visualization**: Generates evidence charts and Mermaid diagrams

## Example Use Case

**Incident**: 685 HTTP 504 Gateway Timeout errors at 07:00:00

**Analysis Result**:
- Root Cause: Ctlgo-Center memory pressure (anomaly score 2316.86)
- First Cascade: Smart-Infer cut phase latency spike at 06:55:00
- Second Cascade: Detection phase latency spike at 06:56:00
- Mechanism: Memory pressure → Backpressure → Resource starvation
- Timeline: 5-minute cascade from root trigger to incident

## Output Structure

The skill generates:

1. **Root Cause Analysis Report** (`ROOT_CAUSE_REANALYSIS.md`)
2. **Evidence Visualizations** (6 PNG charts)
3. **Fault Evolution Diagram** (Mermaid format)
4. **Evidence Index** (`root_cause_evidence/README.md`)

## Scripts

### analyze_metrics.py
Calculates anomaly scores for metrics using baseline vs. incident comparison.

```bash
python scripts/analyze_metrics.py <metrics_dir> <output.json> [baseline_start] [baseline_end] [incident_start] [incident_end]
```

### generate_evidence_charts.py
Generates evidence visualization charts.

```bash
python scripts/generate_evidence_charts.py <metrics_dir> <anomaly_results.json> <output_dir> [incident_time]
```

## Methodology Details

See `references/analysis_methodology.md` for:
- Core principles (temporal causality, anomaly scores, etc.)
- Analysis workflow steps
- Common failure patterns
- Evidence quality criteria

See `references/hypothesis_patterns.md` for:
- Detailed pattern descriptions
- Hypothesis evaluation framework
- Scoring criteria

## License

MIT

## Version

1.0.0

