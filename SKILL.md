---
name: repeated-path-cost
description: Use when designing, implementing, refactoring, or reviewing processing paths. Assess recurring work and peak memory.
---

# Repeated Path Cost

In a single-user AI-agent workflow, identify work repeated with input size, iteration count, accumulated state, or concurrency. For those paths, trace the repeated operations before deciding whether correction or measurement is needed.

## 呼び出し経路

| 大分類 | 詳細分類 |
| --- | --- |
| 設計 | 反復処理の実行経路を設計する |
| 実装 | 反復処理を実装・改修する |
| レビュー | 反復処理の実行コストをレビューする |

## Examine the whole repeated path

1. Identify the actual entry point, one unit of useful work, the expected workload, and the factors that multiply repetitions.
2. Trace work performed on every repetition, including computation, conversions, serialization, allocation, copying, retained history, validation, replay, logging, and diagnostics.
3. Estimate how total work and peak retained memory scale with the number and size of inputs. Check whether repeatedly traversing or retaining a growing prefix creates quadratic or greater growth.
4. Account for concurrency across all layers. Relate the number of independent workers to per-worker threads, temporary allocations, retained memory, and shared resource contention.
5. Compare the frequency and cost of ancillary work with the guarantee it supports. Select a lower-frequency or lighter path when it establishes the same required guarantee.
6. Compare the affected full path with direct alternatives. Reassess provisional connection or proof-of-concept mechanisms against the recurring production workload before selecting them for that path.

## Choose correction or measurement

Estimate material costs from plausible workloads. Distinguish code-established problems, predicted scaling, and measured performance.

When code inspection establishes an actionable defect or avoidable recurring cost with a correction consistent with settled requirements and the current implementation boundary, proceed directly to correction in the owning implementation workflow. Verify the corrected behavior with focused checks. Treat the code finding as sufficient evidence to begin correction.

Use measurement to resolve a concrete remaining question: the choice between viable implementations, a cause that code inspection leaves unknown, or compliance with a settled quantitative performance guarantee. Select the narrowest evidence that answers the question. Compare equivalent work under representative conditions for competing implementations; measure relevant stages for unresolved causes; and measure the conditions required by a quantitative guarantee. Include the end-to-end path and concurrency when they affect the conclusion. Reuse comparable evidence and keep measurement effort proportional to the question.

Report code-grounded findings and focused verification separately from measured outcomes. Describe the conditions, uncertainty, and resource tradeoff for measurements used in the decision. Keep performance work within the current settled requirements and implementation boundary.

## Responsibility boundary

This skill owns the cost of repeated processing across the affected runtime path.

[direct-data-flow](https://github.com/supersovaa/direct-data-flow/blob/main/SKILL.md) owns whether conversions and forwarding stages are necessary. [ci-execution-efficiency](https://github.com/supersovaa/ci-efficiency/blob/main/skills/execution/SKILL.md) owns CI execution cost; [test-execution-budget](https://github.com/supersovaa/requirement-driven-testing/blob/main/skills/execution/SKILL.md) owns the need and execution budget for complete trials.

Use the owning planning workflow for work boundaries and real prerequisite dependencies. Measurement convenience alone does not establish a prerequisite result. Requirements and design own new performance guarantees; implementation and review workflows own changes, verification, and acceptance.
