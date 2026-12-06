# Cortensor Guard — Drop-In Reliability SDK for OpenAI-Compatible AI Agents

> Stop runaway agent loops, silent tool timeouts, and leaked customer data in 3 lines of Python.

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
- **End-to-End Task Suite (`tests/run_test_task.py`)**: `50/50 PASS` (Receipt: `WORM-CORTENSOR-3F8C2839AF07`)
- **Closure & Safety Suite (`pytest tests/test_closure.py`)**: `ALL PASS` (loop guard, VRAM fuse, and 2-Pass ZDR verified)
- **Zero External Lock-In**: Runs completely offline for deterministic testing or connects directly to Cortensor / OpenAI-compatible routers.

## Repository Structure
- `src/runner.py` — Unified drop-in SDK entry point and WORM receipt generator
- `src/engine/` — Multi-agent state synchronization and loop/rollback guard
- `src/kernels/` — Low-latency deterministic safety kernel and 2-Pass ZDR memory wipe
- `tests/run_test_task.py` — 50-case end-to-end stress & reliability verification
- `tests/test_closure.py` — Unit & safety closure test suite

## License & Author
- **Author**: Jack Hu (`HU JIUN REN`, Solo Architect)
- **License**: MIT License
