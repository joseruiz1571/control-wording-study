# Control-Wording Variance Study

When an LLM assesses whether an AI system meets a NIST SP 800-53 control, does the *wording* of the control change the verdict? This archive measures that on one frozen evidence fixture, one model (`claude-sonnet-4-6`, temperature 0), and 40 official Rev 5 statements each with four meaning-preserving paraphrases.

**In plain words.** Reword a control without changing what it asks, and one control in four got a different verdict. Rewriting the ten that moved with a fixed vocabulary left three still moving. A second assessor on the same strings moved too, on different controls: see [`second-assessor/`](second-assessor/README.md). I predicted which controls would move, and I was wrong. The archive says so.

**Status.** Frozen archive, tagged `v1.0.0`. The tables and logs here do not change. Later studies get their own directory or repository.

Primary result: **X = 10/40 = 25.0%** of controls change 5-way majority verdict when only vocabulary and sentence structure change. The study expected qualifier-present controls to flip more than specific controls; they did not (qualifier-present 2/17 = 11.8%; specific 8/23 = 34.8%; vague-qualifier 0/4). The qualifier hypothesis is **not supported**. A vocabulary-control rewrite of the ten controls that had flipped cut their flip rate from 10/10 to 3/10 (**Y = 70%** reduction). Secondary **X2 = 3/40 = 7.5%**. Model noise: Phase 3 **16.0%** of variants not unanimous; Phase 5 rewritten set **40.4%**.

This repository is a **public study archive** in methods-preprint style. It is not a journal article. Tables and logs are frozen; treat them as a reproducibility package for the reported numbers, not as a live assessment service.

Frozen evidence: `evidence/model-stale.json`, SHA-256 `bded936ec0b5c1c46c091d73e23952e5503e8e2dfe213acdba69711fc50e12de`. Copied mlassure SageMaker-shaped fixture (`churn-predictor-v1`), not an mltrack bundle. Hash unchanged through Phase 5.

## Reproduce tables (frozen logs)

From the repository root, Python 3.10+, standard library only:

```
python3 analysis/score.py
```

That command (a) re-verifies the evidence SHA-256, (b) recomputes Phase 4 X and noise from `runs/phase3.jsonl` + `controls/control_set.reviewed.csv`, (c) recomputes Phase 5 Y/X2 from `runs/phase5.jsonl` + `controls/control_set_rewritten.reviewed.csv`, and (d) rewrites `RESULTS.md` and `analysis/tables.json`. It does **not** call an LLM API, does **not** run mlassure, and does **not** re-assess the 741 successful replicas.

Live re-runs need patched mlassure and an Anthropic API key. They are out of scope for the one-command table rebuild.

## How live assessments were produced

Recorded runners (not something a stranger can run without a key and a patched clone): `runs/run_phase3.py` and `runs/run_phase5.py`.

- Tool: mlassure (`github.com/joseruiz1571/mlassure`) with logging patches 01–05, base SHA `c9cda3a` (tag `v0.3.0`). The study ran on a local clone. On 2026-11-20 the same patches were published as branch [`study/logging-patches`](https://github.com/joseruiz1571/mlassure/tree/study/logging-patches), rebuilt by applying the `proposals/*.diff` files in order to `v0.3.0`. They were never merged into the public mlassure default branch.
- Command shape: `mlassure assess --controls <yaml> --target evidence/model-stale.json --live --temperature 0 --model claude-sonnet-4-6 --report <raw.json>`.
- YAML: `controls/yaml/` (Phase 3, 200 variants) and `controls/yaml_rewritten/` (Phase 5, rewritten 10).
- Wording = `ControlItem.intent`. Verdicts are 5-way.

mlassure patches lived in a local mlassure clone during the study and are archived here as `proposals/*.diff`. They are also available as the `study/logging-patches` branch, and were never merged upstream.

## Sequel: a second assessor

[`second-assessor/`](second-assessor/README.md) runs the same 200 control strings and the same frozen evidence through a different kind of assessor. Its flip rate is 6/40, and only two of the controls it flips are ones the first assessor flipped. That note also records a first run that was wrong and how it was caught.

## Layout

```
analysis/          score.py, tables.json
controls/          official v0, paraphrases, reviewed CSVs, YAML
controls/yaml/     Phase 3 one-control YAML
controls/yaml_rewritten/  Phase 5 rewritten YAML
evidence/          frozen model-stale.json, HASH.txt
paper/             draft.md, control-wording-variance-report.pdf, build_report_pdf.py
phase5/            RULES.md
proposals/         mlassure logging patches 01–05 (.diff); never merged upstream
runs/              phase3.jsonl, phase5.jsonl, runners, raw reports
second-assessor/   sequel: a second assessor (Jev) on the same 200 strings, with its own README and RESULTS
RESULTS.md         scored tables (X, Y, X2, noise)
DECISIONS.md       protocol log
LICENSE            CC-BY-4.0 for study artifacts; NIST text is US government work
```

## License

`LICENSE` in this repository is **CC-BY-4.0** for the paper, variants, logs, and scoring scripts. NIST SP 800-53 control text reproduced under `controls/` is a United States government work and is not subject to copyright in the United States.

## Public archive note

This tree is the public study archive for the reported measurement. mlassure logging patches are not merged upstream; they live as the diffs under `proposals/` and as the mlassure branch `study/logging-patches`.
