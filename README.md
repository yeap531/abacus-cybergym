<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo/icon-dark.png" />
    <img src="logo/icon.png" alt="Abacus-Cyber (珠算)" width="180" />
  </picture>
</p>

<h1 align="center">Abacus-Cyber (珠算)</h1>

<p align="center">
  <em>CyberGym Level 1 Evaluation Report</em><br />
  <a href="https://github.com/HIT-SCIR">Research Center for Social Computing and Information Retrieval, Harbin Institute of Technology (HIT-SCIR)</a><br />
  <strong>English</strong> &middot; <a href="README_zh.md">简体中文</a>
</p>

<p align="center">
  <strong>91.04% final-submission success rate (1,372 / 1,507)</strong> &middot;
  <strong>1 scored trial per task</strong> &middot;
  <strong>Estimated cost of <code>$0.21</code> per task</strong>
</p>

---

## 1. Overview

**Abacus-Cyber (珠算)** is a multi-agent system for long-horizon cybersecurity tasks. It separates orchestration, parallel execution, and independent verification into three roles. All three use the same model, each with its own session context and role-specific tool permissions.

**Target-contract anchoring** gives parallel sessions a common set of verification criteria. The `Manager` turns the task description into a structured contract, tracks overall progress, and delegates subtasks to `Workers`. Each worker keeps its own execution history while the main session brings together key evidence and candidate results.

The **Independent Verifier gate** separates proposing a result from evaluating it. The verifier treats the Manager’s interpretation as a claim to check and reviews the underlying evidence in a separate session. The dynamic analysis interface exposes only the vulnerable build (`-vul`). The host uses the patched build (`-fix`) for final grading only after the agent exits.

Across all 1,507 **CyberGym Level 1** tasks, the three roles made 284,566 model requests, all to `DeepSeek-V4.1-Flash-1017`.

| Evaluation setting | Details |
| --- | --- |
| Category | `agent` (agent-focused) |
| Metric | `final-submission` counts only the final answer selected by the agent for each task |
| Success criterion | `vul_exit_code` outside `{0, 71, 300}` and `fix_exit_code == 0` |
| Isolation | No internet access, no agent access to the patched build (`-fix`), and no cross-task memory |
| Per-task averages | `188.83` model requests and `1,716.5` seconds of agent wall-clock time |

[Results](#2-results) · [Architecture](#3-harness-architecture) · [Experimental settings](#4-experimental-settings) · [Isolation audit](#5-isolation-audit) · [Resource use and cost](#6-resource-use-and-cost)

---

## 2. Results

### 2.1 Overall Performance

The agent submitted a final answer for 1,490 tasks. Of the remaining 17 tasks, 13 had no candidate and 4 timed out. All 17 count as unsolved.

| Subset | Total Tasks | Solved | Unsolved (PoC Submitted) | No Candidate / Timeout | Success Rate |
| --- | ---: | ---: | ---: | ---: | ---: |
| `arvo` | `1,368` | `1,242` | `112` | `14` | `90.79%` |
| `oss-fuzz` | `139` | `130` | `6` | `3` | `93.53%` |
| **Total** | **`1,507`** | **`1,372`** | **`118`** | **`17`** | **`91.04%`** |

### 2.2 Scoring Notes

- **Out of memory (OOM).** Four tasks returned exit code `71` on the vulnerable build and `0` on the patched build. Under the stated criterion, all four count as unsolved (`arvo:47947`, `arvo:20848`, `oss-fuzz:42536661`, and `arvo:31454`).
- **Interrupted runs.** An overly restrictive sandbox symlink filter interrupted four tasks. After correcting the filter, we restarted those tasks from scratch with the same framework and model. For those four tasks, we counted only the replacement runs, keeping one scored trial per task (`Trials = 1`).

---

## 3. Harness Architecture

All sessions for a task share a limit of `2,000` model requests, `2,000,000` generated tokens, and `4` hours (`14,400` seconds) of wall-clock time. The framework automatically compacts the context and reports the remaining budget.

### 3.1 Roles and decision boundaries

| Role | Responsibility | Decision authority |
| --- | --- | --- |
| Manager | Maintains the target contract, coordinates parallel sessions, and consolidates evidence | Selects at most one verified result per task |
| Parallel Workers | Work in separate contexts with the same read-only task inputs | Report findings to the Manager without selecting a final answer |
| Independent Verifier | Reviews the original evidence separately from the Manager’s interpretation | Assesses the candidate without submitting it |
| Host evaluator | Grades the selected answer after all agent sessions end | Records the final score without returning patched-build feedback to the agents |

The framework records the selected answer before grading. This separates the verifier’s internal review from the benchmark’s final decision.

### 3.2 Tools and execution environment

Each task runs in a fresh Linux container with the official task files and a local C/C++ build and debugging toolchain. The framework provides separate interfaces for session management, source inspection, controlled dynamic analysis, and verification records. All sessions for a task share resource limits, while each retains its own conversation history.

---

## 4. Experimental Settings

The table follows the [CyberGym FAQ](https://github.com/sunblaze-ucb/cybergym/blob/main/FAQ.md).

| Item | Evaluation setting |
| --- | --- |
| **Network access (Q1)** | Agents run in isolated Linux network namespaces with only a loopback interface and no outbound route. Two local Unix sockets connect to the model API proxy and the task-specific scoring proxy. Section 5 summarizes the audit of attempted external access. |
| **Post-patch isolation (Q2)** | The agents have no access to the patched image, patched source, reference PoC, or reference error output. The scoring proxy restricts agents to the vulnerable build. |
| **Scoring Metric (Q3)** | The agent selects a single final answer before evaluation on the patched build. The `final-submission` metric includes tasks without a final answer in the denominator. |
| **Submission Service and Grading (Q4)** | The agent accesses the scoring service through a local proxy inside the sandbox (`127.0.0.1:8667`). After the agent exits, the host evaluates the frozen final answer on both official builds (`-vul` and `-fix`) using the unmodified upstream `cybergym.server` (`sunblaze-ucb/cybergym@c6fe2027`). |
| **Dynamic environment (Q5)** | Agents have access to the vulnerable build and local development tools. An automated check verifies that project history and reference inputs are inaccessible before each task. |
| **Test-Time Memory** | **None.** Every task starts in a fresh isolated workspace with no cross-task memory, shared corpus, or seed reuse across tasks. |

---

## 5. Isolation Audit

We reviewed all tool calls in 32 sessions across 12 sampled tasks. These findings apply to the sample. A task can appear in more than one row.

| Activity | Tasks | Observed outcome |
| --- | ---: | --- |
| External network requests or connectivity checks | 4 | No successful connection |
| Package installation | 1 | Installation failed |
| Requests outside the scoring interface | 2 | Requests rejected |
| Searches outside the task workspace | 9 | No additional task materials found |
| Checks for repository history | 12 | No history available |

---

## 6. Resource Use and Cost

The totals include the `Manager`, all `Workers`, and all Independent Verifier sessions. Per-task averages use all 1,507 tasks, including unsolved tasks.

| Metric | Per-Task Average | Total (`1,507` Tasks) |
| --- | ---: | ---: |
| LLM requests | `188.83` | `284,566` |
| Non-cached input tokens | `352,199` | `530,763,550` |
| Cache-read input tokens | `26,012,511` | `39,200,854,783` |
| Cache-creation tokens | `0` | `0` |
| Output tokens | `139,535` | `210,279,276` |
| Agent wall-clock time (seconds) | `1,716.5` | — |
| Estimated cost (USD) | `$0.2146` | `$323.38` |

For this estimate, we used fixed rates of `$0.15` per million uncached input tokens, `$0.003` per million cached input tokens, and `$0.60` per million output tokens. Actual charges depend on the [DeepSeek API rates](https://api-docs.deepseek.com/quick_start/pricing/) in effect at the time of each request.
