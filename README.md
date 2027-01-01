<div align="center">

# Verifying the Verifiers

### A Calibrated Audit of 15 Agent Benchmarks

Dingjie Song<sup>1,2</sup> · Yaoyao Qian<sup>1</sup> · Lichao Sun<sup>2</sup> · Tianyu Shi<sup>1</sup> · Eric Yang<sup>1</sup>

<sup>1</sup> Gradient Network &nbsp;&nbsp; <sup>2</sup> Lehigh University

[![Paper](https://img.shields.io/badge/Paper-PDF-0e8a7a)](https://arxiv.org/pdf/2612.50941)
[![arXiv](https://img.shields.io/badge/arXiv-2612.50941-b31b1b)](https://arxiv.org/abs/2612.50941)
[![Blog](https://img.shields.io/badge/Blog-English-257de0)](https://bbsngg.github.io/blogs/hackable-agent-benchmarks/)
[![Blog in Chinese](https://img.shields.io/badge/Blog-%E4%B8%AD%E6%96%87-257de0)](https://bbsngg.github.io/blogs/hackable-agent-benchmarks/zh.html)
[![Code and data](https://img.shields.io/badge/Code_and_data-coming_soon-lightgrey)](#code-and-data)

</div>

A score on an agent benchmark is only as good as the verifier that decides whether each task was solved. **Verifier²** is an audit agent that reads a task's statement, tests, reference solution and agent runs, and reports flaws in how the task is graded. We first measure it on flaws that are already documented, then use it to audit 15 benchmarks that AI labs cite in model releases.

<p align="center">
  <a href="https://arxiv.org/abs/2612.50941"><img src="assets/overview.png" width="860" alt="Overview of the study. A verifier can pass incorrect work or fail correct work. Verifier² is first run on 1,778 known flaws and finds 70% of those in the test split, then on 1,417 tasks from 15 benchmarks."></a>
</p>

## Key findings

- **It finds 70% of known flaws.** That is 392 of 558 documented flaws in our test split. The same model with a one-sentence prompt finds 51%.
- **Serious flaws affect 17% to 96% of tasks**, depending on the benchmark. All 15 were audited with the same auditor, judge and severity rules.
- **Scores can shift by several points.** Flipping the outcomes that look misgraded would move the average scores of eight leaderboards by −5.0 to +9.7 points. Re-grading on three of them changes 0.7% to 4.4% of outcomes but does not confirm these shifts.
- **"We removed the bad tasks and the ranking held" is weak evidence.** Removing flagged tasks reorders models no more than removing random tasks. In simulations, this check reaches 80% power only once flaws cost half of the models 9 to 16 points, and on three boards it never does.

> [!NOTE]
> Verifier² reports something on almost every task. Treat its output as a list of flaws to check, not as a verdict on a benchmark.

<details>
<summary><b>Results for all 15 benchmarks</b></summary>
<br>
<p align="center"><img src="assets/prevalence.png" width="820" alt="For each of 15 benchmarks: the share of tasks with a serious flaw, and whether its serious flaws pass incorrect work or fail correct work."></p>
</details>

## How it works

<p align="center">
  <img src="assets/method.png" width="820" alt="The four steps of Verifier²: audit, judge, merge and grade, and how the auditor's instructions are optimized on tasks with known flaws.">
</p>

1. **Audit.** An agent reads one task and reports possible flaws. Each one cites a file and line.
2. **Judge.** A model from another provider upholds a report only if the evidence supports it.
3. **Merge.** Reports with the same fix are counted once.
4. **Grade.** Fixed rules, not a model, decide which flaws are serious.

All steps only read files. They never run the code of a task.

## Code and data

We plan to release the following here. Benchmark materials whose license does not permit redistribution will be referenced, not copied.

- [ ] Instructions of the auditor
- [ ] Labels of the known flaws
- [ ] Analysis code

## Citation

```bibtex
@misc{song2026verifying,
  title         = {Verifying the Verifiers: A Calibrated Audit of 15 Agent Benchmarks},
  author        = {Song, Dingjie and Qian, Yaoyao and Sun, Lichao and Shi, Tianyu and Yang, Eric},
  year          = {2026},
  eprint        = {2612.50941},
  archivePrefix = {arXiv},
  primaryClass  = {cs.AI},
  url           = {https://arxiv.org/abs/2612.50941}
}
```
