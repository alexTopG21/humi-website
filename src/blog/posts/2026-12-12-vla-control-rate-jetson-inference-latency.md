---
title: "VLA Control Frequency Is Set by Inference Latency: Reading Jetson Orin/Thor Measurements, Asynchronous Execution, and Power Modes"
date: 2026-12-12
description: "For VLA models, control frequency is limited by inference latency, not model accuracy. Using numbers from recent papers on Jetson, this article looks at how asynchronous execution and power-mode choices shape system design."
translation: /ja/blog/vla-control-rate-jetson-inference-latency/
templateEngineOverride: md
---

## Introduction

Discussions of humanoid and general-purpose robots tend to focus on accuracy: which model succeeded how often. But once a model runs on an onboard computer, the constraint is often not accuracy. It is how many milliseconds pass before the next action comes out.

This article looks at Vision-Language-Action (VLA) models and uses numbers from 2026 arXiv papers to examine how inference latency on Nvidia Jetson-class onboard computers sets control frequency. The papers mainly date from July to November 2026, with one from December. That December paper is about navigation, not humanoids. This is not a roundup of the latest humanoid-specific papers. It is a reading of trends that emerge from a body of technical work, so please read it that way.

The article makes two main arguments:

- The problem of executing stale action chunks (multi-step action sequences output in one batch) should be treated as a hardware and scheduling problem, not just a model problem.
- Inference speed and power consumption are a trade-off, and that choice feeds directly into the battery budget.

## Background: VLAs, Action Chunks, and Control Frequency

A VLA model takes camera images and a language instruction as input and outputs actions, such as target joint positions for a robot. Rather than producing one step at a time, it typically returns an "action chunk," a batch of steps.

The issue is that it takes time for the model to look at the images and return a chunk. During that time, the robot acts on observations that are already out of date. DASH (arXiv 2611.11854) formalizes this delay as "staleness" between inference and execution. If the model's execution time is L, then a chunk computed at time t is actually applied at time t+L.

Control frequency (Hz) is the number of times per second that actions can be updated. For a synchronous system where inference takes one second, the naive rate is 1 Hz. However, as discussed below, asynchronous execution and the way chunks are used can make the actual control frequency diverge from the simple reciprocal of inference time. This distinction is one of the key points of this article.

## Latency in Numbers

### 1. The baseline gap: about 0.7 Hz on Orin

According to EagleVLA (arXiv 2607.12659, later retitled Jetson-PI), π0.5 takes about 1.4 seconds to run inference on a Jetson Orin, giving a control frequency of about 0.7 Hz. Since 1/1.4 seconds is roughly 0.7 Hz, this figure is a straightforward reciprocal of synchronous execution.

The same paper also includes a table of total latency on Jetson Thor. π0 comes in at 447.9 ms and π0.5 at 457.9 ms, with breakdowns by stage: the ViT (image encoder), the LLM, and the action expert (the action-generation component). Taking the simple reciprocal gives about 2.2 Hz (this is the author's calculation). Thor is a newer, higher-end device, but if execution remains synchronous, it is still far from the rates needed to run the entire VLA in a fast control loop. Also, the Orin figure of 1.4 seconds and the Thor figure of about 0.45 seconds may not have been measured under identical conditions, so this article avoids treating them as a simple speed ratio.

### 2. Caution when reading optimized numbers

For Thor after optimization, the reported total latency is 309.5 ms, equal to 7.59 Hz. However, this figure comes from a Spanish-language AlphaXiv summary page, not from the English paper text.

Here is a quick check. The reciprocal of 309.5 ms is about 3.2 Hz, not 7.59 Hz. None of the sources I reviewed explain the gap. That said, the DASH results discussed later are consistent with the idea that combining asynchronous execution and chunk execution can push control frequency above the reciprocal of inference latency. What the 7.59 Hz figure actually counts can only be determined by checking the relevant version of the paper.

The numbers also differ across versions of the same arXiv ID. The EagleVLA version reports a 14.71x increase in control frequency on Orin compared with a naive PyTorch implementation. The later Jetson-PI version (retitled) reports 8.66x. Whenever you cite a multiplier, you need to confirm the version and the baseline it is compared against.

### 3. The humanoid onboard budget: fitting within 20 ms

One paper measured the processing time of the entire control callback rather than just the inference model. PredActor (arXiv 2609.24840), running on a Jetson Orin NX with a Unitree G1, reports a p50 of 16.790 ms and a p95 of 19.383 ms for the full callback. The p95 is the 95th percentile of the measured values when sorted from smallest to largest, meaning that 95% of calls finished within this time.

Of 600 calls, 593 fit within the 20 ms budget. The authors conclude that the measured p95 supports onboard 50 Hz control. 593/600 is about 98.8%, which also means 7 calls exceeded the budget. The average alone does not show how the tail of the distribution affects control.

The key takeaway is less the conclusion that "50 Hz was achieved" and more the practice of reporting loop processing times as a distribution, such as p50 and p95. That said, PredActor is a different kind of model from VLAs that take hundreds of milliseconds, so its measurement scope differs from the figures above. It should not be ranked alongside them in the same table.

| Paper | Model | Hardware | Reported value | Measurement scope |
|---|---|---|---|---|
| 2607.12659 | π0.5 | Jetson Orin | About 1.4 s, about 0.7 Hz | Full inference |
| 2607.12659 | π0 / π0.5 | Jetson Thor | 447.9 ms / 457.9 ms | Full inference (with per-stage breakdown) |
| 2609.24840 | PredActor | Jetson Orin NX (G1) | p50 16.790 ms, p95 19.383 ms | Full callback |
| 2612.12066 | Navigation VLA | Thor / Orin | 261 ms / 398 ms | Per tick |

## Staleness Is a Scheduling Problem, Not Just a Compute Problem

Looking at the numbers so far, it is tempting to conclude that you should just install a faster chip. DASH, however, approaches the problem from a different angle.

DASH proposes an asynchronous mechanism that decouples inference from action execution. The idea is that the robot keeps controlling without waiting for inference to finish. In the paper's simulation results (evaluated in simulation time on RoboTwin's asynchronous benchmark), DASH maintained 20 Hz as the backbone grew from 0.8B to 8B parameters. Synchronous execution, by contrast, dropped from 9.7 Hz to 4.1 Hz over the same range. In other words, the larger the model, the lower the control frequency under synchronous execution.

The paper also mentions experiments on a physical dexterous humanoid, reporting that pick-and-place success rates were higher than with the synchronous pipeline. However, in the material I reviewed, the real-robot results are described only qualitatively, with no frequency comparison given. The 20 Hz figure is a simulation-time result only.

The design implications of this work come down to three points:

- Instead of waiting for inference results, you need a scheduler that decides when to apply which chunk, based on which observation.
- Even if slow inference cannot be avoided, how that delay propagates into the control loop can change dramatically depending on software design.
- The slower the outer policy, the more the inner joint control (servo bandwidth, encoder update rate, mechanical stiffness) matters in how it smooths those slow commands. I found no sources in this review that quantify this point, so I leave it as an open design question.

The materials I reviewed also list other papers tackling the same problem: ActECC (edge-cloud collaboration), VLASH (asynchronous inference that anticipates future states), FutureRTC (action chunking conditioned on predictions), PACT-VLA (speculative verification of action chunks), and FlashVLA. However, I only checked their titles and summaries, so this article does not compare their methods or numbers. It is reasonable to assume that which approach works best on a real robot depends on the hardware and the task.

## The Power-Latency Trade-off

Power is the other constraint. Speeding up inference raises power draw, and cutting power slows it down. That relationship flows straight into battery life.

arXiv 2610.05062 (Beyond LLM Serving) breaks down VLA processing time. The action-generation stage is reported to account for 65% of latency for GR00T N1.6 and 75% for π0.5. In other words, speeding up the vision and language side has limited effect in configurations where action generation dominates. Choosing what to optimize requires a per-stage profile first.

The same paper also examines energy minimization on Orin. At a 510 MHz setting, energy per inference is minimized, saving 24–32%, but latency increases by 1.9–2.2x. This is a clear example of sacrificing control frequency in exchange for energy savings.

A December paper (arXiv 2612.12066) covers a navigation VLA running on Jetson. It is not aimed at humanoids, but it is useful for seeing the relationship between power and latency.

- Processing time per tick was 261 ms on a Jetson Thor and 398 ms on an Orin. Thor finishes about 1.5x faster.
- Energy per inference was 19.3 J on Thor and 19.0 J on Orin, nearly the same.
- Using the Orin's maximum-performance mode (MAXN) cut latency by about 30% and increased energy per inference by about 8%.

If energy (J) is roughly equal and Thor finishes faster, Thor completes the same work in less time. At the same time, on the same hardware, the combination of latency and energy changes depending on the power mode chosen. Given robot operating hours, power mode selection should be decided together with battery design.

## Implications for Japan

What follows is limited to what can reasonably be inferred from the papers. None of the papers I reviewed mention Japanese companies. Please read the following as design considerations.

### Component manufacturers

If control loops depend on inference latency, joint servo bandwidth, encoder update rates, and reducer stiffness will need to align with a slower outer policy. However, the paper set does not provide quantitative requirements for reducers or sensors. This is not established knowledge but a design issue to be verified.

### Manufacturers deploying humanoid robots

Compute and power budgets become a consideration on par with batteries. Because there is a trade-off between power and latency, buyers should ask for disclosure not only of model benchmark results but also of which power mode yields which control frequency and reaction time.

### Investors

If asynchronous execution and latency-hiding methods prove effective, value may emerge not only in hardware but also in the software and scheduling layers. However, the materials I reviewed do not show whether these methods have been commercially monetized.

## Caveats When Reading the Numbers

- **Version differences**: The same arXiv ID (2607.12659) reports two different multipliers, 14.71x and 8.66x. Check the version before citing a multiplier.
- **Simulation vs. real robots**: DASH's 20 Hz is a simulation-time value. Within the material I reviewed, real-robot results are qualitative.
- **Benchmark comparability**: Each paper uses different models, devices, power modes, and measurement scopes. The PyTorch baselines also differ, so numerical comparisons across papers should be treated as weak.
- **Scope**: I could not find any humanoid-specific paper from the past two weeks. The December paper, arXiv 2612.12066, is about a navigation model.

## Summary

- VLA control frequency is strongly constrained by inference latency rather than accuracy. The Orin baseline example was about 0.7 Hz.
- Methods that decouple inference latency from control frequency through asynchronous execution and scheduling have been proposed. DASH reports maintaining 20 Hz (in simulation time) where synchronous execution drops from 9.7 Hz to 4.1 Hz.
- Inference speed and power consumption trade off against each other, and power mode selection directly affects battery design.
- When citing numbers, check the paper version, device, power mode, measurement scope, and whether the result is from simulation or a real robot.

## Sources

- [EagleVLA: Towards Onboard Real-Time Robot Control via Foresight-Aligned Asynchronous Inference (arXiv 2607.12659)](https://arxiv.org/pdf/2607.12659)
- [EagleVLA (HTML version)](https://arxiv.org/html/2607.12659)
- [Jetson-PI (v3)](https://arxiv.org/html/2607.12659v3)
- [Jetson-PI (AlphaXiv summary, Spanish)](https://www.alphaxiv.org/es/abs/2607.12659)
- [PredActor: Predictive Action Diffusion for Steerable Onboard Humanoid Control (arXiv 2609.24840)](https://arxiv.org/pdf/2609.24840)
- [Decoupled Asynchronous System for Humanoids (DASH) (arXiv 2611.11854, HTML version)](https://arxiv.org/html/2611.11854v2)
- [Decoupled Asynchronous System for Humanoids (DASH) (arXiv 2611.11854, PDF version)](https://arxiv.org/pdf/2611.11854v2)
- [Beyond LLM Serving: Characterizing Vision-Language-Action Workloads for Embodied AI System Design (arXiv 2610.05062)](https://arxiv.org/html/2610.05062v1)
- [Fully On-Board: Real-Time Multimodal VLA Navigation on Embedded Hardware (arXiv 2612.12066)](https://arxiv.org/pdf/2612.12066)
- [ActECC: Action Chunk Temporal Harnessing for Edge-Cloud Collaborative VLA Inference System (arXiv 2603.07949)](https://arxiv.org/pdf/2603.07949)
- [VLASH: Real-Time VLAs via Future-State-Aware Asynchronous Inference (arXiv 2512.01031)](https://arxiv.org/pdf/2512.01031)
- [PACT-VLA: Speculative Action-Chunk Verification with Pre-Commit Observations (arXiv 2610.28019)](https://arxiv.org/pdf/2610.28019)
- [FutureRTC: Real-Time Robot Execution with Anticipatory-Conditioned Action Chunking (arXiv 2607.24008)](https://arxiv.org/pdf/2607.24008)
