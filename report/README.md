# Smart Environment Report — Deliverables

Academic report aligned with the Smart Sustainable Cities course rubric (6 sections).

## Main document

- [`Smart_Environment_Report.md`](Smart_Environment_Report.md) — full report (~25–35 pages when exported to PDF/Word)

## Supporting assets

| Asset | Description |
|-------|-------------|
| [`metrics.json`](metrics.json) | KPI baselines from latest pipeline run |
| [`meter_summary.csv`](meter_summary.csv) | Per-meter totals and anomaly counts |
| [`kpi_ei_rank.csv`](kpi_ei_rank.csv) | Energy Intensity ranking (O4) |
| [`kpi_waste_by_meter.csv`](kpi_waste_by_meter.csv) | Waste fraction by meter |
| [`figures/`](figures/) | EDA plots, model scatter, DSS mockup |

## Regenerate figures and metrics

From repo root:

```bash
python3 scripts/generate_report_assets.py
```

Then re-run the notebook for interactive exploration:

```bash
jupyter notebook smart_campus_smart_environment_modelling.ipynb
```

## Export to PDF

Open `Smart_Environment_Report.md` in VS Code / Typora / Pandoc:

```bash
pandoc Smart_Environment_Report.md -o Smart_Environment_Report.pdf --resource-path=.
```
