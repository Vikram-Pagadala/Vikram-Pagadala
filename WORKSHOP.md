# AI & Data Engineering Workshop Lab

A practical, independent community learning resource by Vikram Pagadala. Suitable for students, working professionals, founders and curious builders. This is a workshop format you can run locally; it is not an official provider event, certification or sponsored program.

## Before you arrive

- Install Git and Python 3.10+; check `git --version` and `python --version` (on macOS/Linux you may need `python3`; on Windows `py -3`).
- A laptop is helpful but optional; work in pairs if needed. These labs use synthetic data, standard-library Python and no API keys, paid subscriptions or cloud accounts.
- Use a fresh working directory. Do not paste credentials, employer/client data, prompts or private datasets into public issues, screenshots or AI chat.

## Choose a track (60–90 minutes)

| Track | Outcome | Time |
| --- | --- | --- |
| Data reliability | Run incremental ingestion twice; prove replay does not duplicate rows | 25–30 min |
| AI development | Inspect agent instruction scope and review a static diagnostic | 20–25 min |
| Responsible AI data | Validate a structured response or audit dataset metadata | 20–25 min |
| Contributor workflow | Make a small tested improvement or a reproducible report | 15–20 min |

### Lab A · Reliable pipelines

```sh
git clone https://github.com/Vikram-Pagadala/retail-lakehouse-pipeline.git
cd retail-lakehouse-pipeline
python pipeline.py generate --output demo
python pipeline.py ingest --db demo/retail.db --source demo/batch1.csv
python pipeline.py ingest --db demo/retail.db --source demo/batch2.csv
python pipeline.py ingest --db demo/retail.db --source demo/batch2.csv
python pipeline.py report --db demo/retail.db
python -m unittest discover -s tests -v
```

Expected: 3 then 2 inserts; replay inserts zero rows and leaves watermark 5. Discuss why the checkpoint and all three layers must commit together. This runs on SQLite, not a Fabric deployment. Compare the concept with lakehouse ingestion and checkpoint design.

Next: [SQL Performance Lab](https://github.com/Vikram-Pagadala/sql-performance-lab) for query indexing; [Pipeline Reliability Monitor](https://github.com/Vikram-Pagadala/pipeline-reliability-monitor) for retries/SLA; [Data Contract Kit](https://github.com/Vikram-Pagadala/data-contract-kit) for validating source data.

### Lab B · Coding-agent instructions

From the parent workshop directory:

```sh
git clone https://github.com/Vikram-Pagadala/codex-instruction-audit.git
cd codex-instruction-audit
python audit.py examples/sample-project
python audit.py examples/sample-project --json
python -m unittest discover -s tests -v
```

Expected: three instruction files, two scopes and two intentional review findings; the audit exits 1 on those findings. Inspect the sample AGENTS.md and override files and explain why static review is not proof of actual agent behavior. The tool does not launch Codex.

Next: [Claude Hook Inspector](https://github.com/Vikram-Pagadala/claude-hook-inspector) and [Cursor Rule Audit](https://github.com/Vikram-Pagadala/cursor-rule-audit). Use sample fixtures only. Never execute an unknown command or share real hook configuration.

### Lab C · Structured responses and dataset quality

From the parent directory:

```sh
git clone https://github.com/Vikram-Pagadala/gemini-structured-output-check.git
cd gemini-structured-output-check
python output_check.py examples/contract.json examples/passing.json
python output_check.py examples/contract.json examples/batch.ndjson --ndjson
python -m unittest discover -s tests -v
```

Expected: the clean fixture passes; the batch intentionally has one pass, two failures and five findings. Discuss why valid syntax and schema compliance are not truth or semantic correctness.

From the parent directory:

```sh
git clone https://github.com/Vikram-Pagadala/hf-dataset-card-check.git
cd hf-dataset-card-check
python cardcheck.py --card examples/DATASET_CARD.md --split train=examples/train.csv --split test=examples/test.jsonl --strict --format json
python -m unittest discover -s tests -v
```

Expected: three train rows, two test rows, one missing cell in each split and no warnings for the synthetic fixtures. The report is an independent heuristic, not official Hugging Face validation.

For creators: explore [Runway Shot Continuity](https://github.com/Vikram-Pagadala/runway-shot-continuity), [Higgsfield Motion Board](https://github.com/Vikram-Pagadala/higgsfield-motion-board) and [ElevenLabs Pronunciation Check](https://github.com/Vikram-Pagadala/elevenlabs-pronunciation-check). Each has a local, non-generating quickstart. [Grok Evidence Ledger](https://github.com/Vikram-Pagadala/grok-evidence-ledger) is a companion for documenting claims and citations, not verifying truth.

## Make a meaningful first contribution

1. Pick an actual open issue in a project that welcomes contributions. Read its CONTRIBUTING.md, license and AI-assistance policy. Look for existing claims and pull requests first. If the issue is taken, choose another or work locally for practice.
2. Reproduce the behavior with synthetic input; describe expected vs actual behavior and exact commands. Never submit a placeholder issue, unsolicited promotion or an empty pull request.
3. Fork only if you intend to work on a permitted contribution. Create a focused branch; keep the original unrelated features and tests intact. If upstream requires prior approval or a CLA, follow that process.
4. Add a regression test for the real improvement. Run `python -m unittest discover -s tests -v` from that project's root. Review the diff and sanitize test output. Understand changes even if an AI assistant helped; disclose help when rules require it.
5. Submit a narrow PR linking the issue when authorized by the project. Explain what changed, why, and which tests actually passed. Maintainers may request revisions. No one needs to submit a public PR just to attend this workshop.

Good first issues: [Codex audit](https://github.com/Vikram-Pagadala/codex-instruction-audit/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) · [All AI tools](https://github.com/Vikram-Pagadala?tab=repositories) · [Data engineering portfolio](README.md#open-source-portfolio).

The 14 browser-local management-system applications are another way to explore workflows and offer genuine feature suggestions, using sample records only. See the [interactive portfolio](README.md#management-systems--interactive-portfolio).

## Community

Vijayawada AI and tech builders: [workshops and meetups](https://luma.com/user/Vikram_pagadala). Workshop topics can evolve with participant feedback. These resources are independent, community-maintained projects and do not imply endorsement or affiliation with OpenAI or any other provider.
