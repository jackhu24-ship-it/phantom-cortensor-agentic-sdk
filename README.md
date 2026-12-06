# Cortensor Guard — Drop-In Reliability SDK for OpenAI-Compatible AI Agents

![Cortensor Guard Cover](./03_CoverImage_16x9/cover_image_16x9.png)

> Stop runaway agent loops, silent tool timeouts, and leaked customer data in 3 lines of Python.

## One-Click Navigation (All 10 Engineering Drawers)

| Drawer | Direct Link | What's Inside |
| :--- | :--- | :--- |
| **01 · Specs & Diagrams** | [01_Specs/](./01_Specs/) | [Architecture Spec](./01_Specs/SPEC_PG_MOD_31_CORTENSOR_SDK.md) · [Topology](./01_Specs/01_system_topology.png) · [State Machine](./01_Specs/03_state_machine.png) · [Defense Matrix](./01_Specs/table1_resource_defense_matrix.csv) |
| **02 · Source Code** | [02_SourceCode/](./02_SourceCode/) | [runner.py](./src/runner.py) · [Engine](./src/engine/mod_cortensor_agentic_sdk_engine.py) · [Safety Kernel](./src/kernels/mod_cortensor_agentic_sdk_kernel.py) |
| **03 · Cover Image (16:9)** | [03_CoverImage_16x9/](./03_CoverImage_16x9/) | [cover_image_16x9.png](./03_CoverImage_16x9/cover_image_16x9.png) · [cover_banner_16x9.png](./03_CoverImage_16x9/cover_banner_16x9.png) |
| **04 · Pitch Slides (PDF)** | [04_Slides_PDF/](./04_Slides_PDF/) | [pitch_deck.pdf](./04_Slides_PDF/pitch_deck.pdf) · [Structure](./04_Slides_PDF/pitch_deck_structure.md) |
| **05 · 1440P Demo Video** | [05_DemoVideo_1440P/](./05_DemoVideo_1440P/) | [**Watch Online Directly (1440P MP4)**](https://jackhu24-ship-it.github.io/phantom-cortensor-agentic-sdk/05_DemoVideo_1440P/PHANTOM_GRID_Cortensor_SDK_Demo_1440P.mp4) · [Download Raw MP4](./05_DemoVideo_1440P/PHANTOM_GRID_Cortensor_SDK_Demo_1440P.mp4) |
| **06 · Live App / Dashboard** | [06_LiveApp/](./06_LiveApp/) | [**Open Live Dashboard**](https://jackhu24-ship-it.github.io/phantom-cortensor-agentic-sdk/06_LiveApp/index.html) · [app_dashboard.py](./06_LiveApp/app_dashboard.py) |
| **07 · Submission Package** | [07_SubmissionPackage/](./07_SubmissionPackage/) | [DORAHACKS_BUIDL_SUBMISSION.md](./07_SubmissionPackage/DORAHACKS_BUIDL_SUBMISSION.md) |
| **08 · Audit Receipts** | [08_AuditReceipts/](./08_AuditReceipts/) | [audit_receipt.json](./08_AuditReceipts/audit_receipt.json) · [WORM Receipt](./assets/audit_receipts/WORM-CORTENSOR-3F8C2839AF07.json) |
| **09 · Chaos Reports** | [09_ChaosReports/](./09_ChaosReports/) | [chaos_benchmark_report.md](./09_ChaosReports/chaos_benchmark_report.md) |
| **10 · Releases** | [10_Releases/](./10_Releases/) | [RELEASE_MANIFEST_V1.json](./10_Releases/RELEASE_MANIFEST_V1.json) · [Release ZIP](./10_Releases/202612_Cortensor_Agentic_SDK_Hackathon_5_release_v1.0.0.zip) |

## The Everyday Problem We Solve
When developers ship multi-agent workflows on decentralized or OpenAI-compatible inference networks, three things break in production every week:
1. **Runaway Agent Loops**: A stuck planner retries the same failing tool call 50 times overnight and burns the entire budget.
2. **Stale / Split Agent State**: Parallel worker agents drift out of sync and overwrite each other's outputs.
3. **Sensitive Data Left in Memory**: Customer prompts and API payloads linger in process RAM after a task finishes.

**Cortensor Guard** (`mod_cortensor_agentic_sdk`) wraps any OpenAI-compatible / Cortensor inference endpoint with:
- **Automatic Loop & Budget Breaker**: Detects repetitive or oscillating agent steps and halts/rolls back before tokens are wasted.
- **Deterministic State Sync**: Keeps parallel worker agents aligned under high jitter and packet loss.
- **Zero-Data-Retention Memory Wipe**: Overwrites transient prompt buffers (`0xAA -> 0x00`) immediately after each run (`0.00 MB` residual) and emits a tamper-evident SHA-256 audit receipt.

## 3-Line Reproducible Quickstart
```bash
git clone https://github.com/jackhu24-ship-it/phantom-cortensor-agentic-sdk.git
cd phantom-cortensor-agentic-sdk
python tests/run_test_task.py
```

## Verification Results (Reproduced Locally)
- **End-to-End Task Suite ([tests/run_test_task.py](./tests/run_test_task.py))**: `50/50 PASS` (Receipt: `WORM-CORTENSOR-3F8C2839AF07`)
- **Closure & Safety Suite ([tests/test_closure.py](./tests/test_closure.py))**: `ALL PASS` (loop guard, VRAM fuse, and 2-Pass ZDR verified)

## License & Author
- **Author**: Jack Hu (`HU JIUN REN`, Solo Architect)
- **License**: MIT License
