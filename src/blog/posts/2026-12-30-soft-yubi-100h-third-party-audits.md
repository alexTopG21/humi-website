---
title: "Reading Third-Party Audits of Lute's soft-yubi-100h: 215 Duplicate Episodes and 779 Gripper Signals That Don't Match the Video"
date: 2026-12-30
description: "We walk through two GitHub audits of the public robot dataset soft-yubi-100h (215 exact duplicate episodes and 779 gripper signals that disagree with the video), and consider what they mean for data quality check design and for teams working in Japan."
translation: /ja/blog/soft-yubi-100h-third-party-audits/
templateEngineOverride: md
---

## Introduction

In robot imitation learning, the training material is demonstration data: recordings of a human performing a task. Public datasets are being used more and more, but users have little visibility into how far the creator's filters actually guarantee quality.

This article looks at two audits published on GitHub by third-party developers of "soft-yubi-100h," a soft-finger grasping dataset released by Lute. The first flags fully duplicated episodes and stale (non-updating) stream data. The second flags 779 demonstrations in which the hand is grasping and carrying an object while the gripper sensor value stays constant.

First, a caveat. All figures below come from public information such as GitHub READMEs and have not been peer reviewed. The author has not checked the full analysis or the original files, and we could not find any response from Lute. With that in mind, this article summarizes the technical content and what it suggests for teams that collect their own data.

## Overview of the Dataset

soft-yubi-100h is a grasping dataset in UMI format, recorded with a handheld collection device. According to the original paper (arXiv 2611.03779), the device is based on YUBI, with soft, angled fingers attached. About 99.7 hours of data were collected across 53 objects. For policy training, 49 objects are used, and 4 are held out for evaluation. The paper states that the finger design, the dataset, and the data processing code are published on the project site.

The audit repository, however, describes the dataset as 51,118 bimanual episodes, 99.2 hours, 54 tasks, in LeRobot v3.0 format. This does not match the paper's "99.7 hours, 53 objects." The difference may come from counting methods or versions, but we have not confirmed this.

LeRobot is an open-source project that provides data formats and tools for robot learning. An episode refers to a single execution of a task.

## The Dataset's Own Filters

The creators built in safeguards to protect quality. According to the paper, they store a per-frame "freshness flag" for every stream. They then exclude episodes that meet either of the following conditions:

- A stream repeated the same value for 3 or more consecutive frames (about 0.1 seconds)
- Fewer than 95% of the hand pose and gripper frames were fresh

The public repository pipeline describes the same intent. It excludes episodes in which a stream stalled for more than 0.098 seconds, and episodes in which the hand pose or jaw stream was fresh in 95% or fewer of its frames.

The data was also recorded with yubi-sw, a version that outputs the gripper as a calibrated opening value from 0 to 1, and the values are clipped to [0, 1]. Clipping can hide real saturation, but we found no material that examines the effect of this.

## Audit 1: Exact Duplicates and Stale Streams (mgierlach/robot-data-curation)

This repository analyzes the 51,118 episodes of soft-yubi-100h and provides a set of filters for finding bad episodes. Detection uses a discontinuity score and a per-episode variability score. The author explains that these reproduce two filters from Lute's article "From the noise to the useful signal."

The main reported findings are two:

- There are 215 fully copied episodes that are not documented
- In one task, 22.9% of frames are copies on the duplicate side

The author also says they added checks that look for stale or missing stream data.

Let's put the numbers in scale. 215 episodes is about 0.4% of the total 51,118. That is a small share overall, but at the task level some tasks reach 22.9%. In other words, looking only at the overall average hides bias in specific tasks. If duplicated demonstrations end up in a task's evaluation split, they can make generalization look better than it really is. This is a general concern, however, and the materials do not tell us how these particular duplicates affected training or evaluation.

## Audit 2: Gripper Signals That Don't Match the Video (Ilniczak/ghost-grasps)

This repository states that in 779 demonstrations, the hand grasps an object and carries it away, yet the gripper sensor keeps reporting a single constant value. The author's premise is that "the camera sees the grasp, but the data does not record it." 779 is about 1.5% of 51,118 (we have not confirmed that both figures refer to the same version).

The author's tool overwrites the right gripper signal in these 779 episodes with values read from the camera footage. The author warns that the per-episode statistics in meta/ are not updated. Anyone training after a repair needs to recompute those statistics. The v1.0 release is dated December 27.

If the statistics are not recomputed after repair, normalization and other steps will use stale values, and the training inputs will shift silently. Tools for correcting data need to be designed so that derived metadata is updated along with the corrected values.

## "Arriving" vs. "Changing"

This section includes the author's own reasoning. The paper's freshness flag checks whether a message has newly arrived. If a sensor keeps sending updates while its value stays stuck, this kind of check can let the problem through. The ghost grasps case looks close to this type of defect.

However, this reading has unconfirmed parts. The paper's rules also include "exclude if the same value repeats for 3 or more frames." If that rule were implemented as a check on repeated values, a constant gripper signal should have been caught. The materials do not tell us why the 779 episodes remained in the public release. We also have not confirmed which of these factors is involved: the implementation of the freshness flag, the handling of gripper values, or the effect of clipping.

With that caveat in place, the core point of Audit 2 lies elsewhere. A health check on a sensor by itself can confirm that the sensor is "working normally," but it cannot confirm that the value matches reality. A mismatch, such as a grasp visible on camera while the gripper value does not move, only becomes apparent when you cross-check against another modality.

The table below summarizes what each type of check can and cannot see.

| Check | What it catches | What it misses |
|---|---|---|
| Freshness and stall checks | Data that stops arriving or stalls | Data that keeps arriving with a stuck value |
| Value change and variability | Signals that don't move | Signals that move but disagree with reality |
| Duplicate detection | Copies of the same episode | Separately recorded but similar trajectories |
| Cross-check with video | Mismatches between sensor and reality | Defects on the video side (blur, exposure) |

This table is the author's own summary of the audits. The fact that two audits found defects from different angles shows that one family of checks is not enough.

## Quality Standards from Other Sources

The following examples of quality standards come from other materials we consulted during this research.

**Duplicates.** One pipeline compares wrist positions in the world frame at corresponding keyframes and treats trajectories within 2 cm as near-duplicates. None of the sources we checked state that Lute's release has been deduplicated.

**Thresholds.** One guide recommends excluding episodes with more than 2% missing frames or timestamp jitter above 10 milliseconds. Another paper excludes episodes in which more than 3% of frames are flagged. Lute's rule uses 95% freshness. As far as we could verify, none of these thresholds has been validated against policy performance. When setting thresholds for your own data, it is safer to record the rationale and the effect on training results.

**Video failures.** One paper's video filter detects frames that are entirely black or nearly uniform, extreme under- or overexposure, motion blur, and stretches where the manipulating hand, the gripper, and the relevant objects are not visible from any viewpoint. Another paper excludes demonstrations in which a human body occupies a large part of the robot camera's view, the robot arm is not visible, or strong blur is caused by sudden movements of the operator.

## A Contrasting Example: Face Blurring in RoboCap-10k

In another egocentric dataset, RoboCap-10k, a custom face detector trained on roughly 1,000 hours of manual labels is applied to every frame of all six streams. The reported values are 77.3% recall and 92.4% precision. The comparison method, RetinaFace, is reported at 25.1% (check the original source for the metric behind this figure).

The paper also notes that false positives may blur hands and objects, which are exactly the signals the dataset is meant to capture. A missed face is a privacy failure, while a false positive is a failure that degrades the learning signal. Both have costs, and detector settings are a trade-off between them. This is an example of a technical countermeasure, however, not a legal conclusion.

## Implications for Japan

The materials do not mention Japan. The following is our own analysis.

**Companies recording their own factory or worksite data.** A recording pipeline needs sensor health checks and an audit trail (a record of when data was captured, which data it was, and how it was processed). Treat stuck sensor values, missing logs, and duplicated sessions as things that will happen, and check for them before training. Verify recorded gripper and force values against video.

**Companies reusing public data.** License review is required. The mgierlach repository states that the target is LuteCorp/soft-yubi-100h, that it is under PolyForm Noncommercial 1.0.0, and that the repository itself is used for non-commercial research. Commercial use requires checking these terms. We have not reviewed the license text itself.

**The Act on the Protection of Personal Information (APPI).** None of the materials we consulted mentions Japan's APPI. The materials do not let us determine how the act applies to video of workers. Confirm this against primary legal sources.

**Consistency after repair.** When you repair data, update the derived statistics at the same time. This is also the point that the author of ghost grasps warns about in particular.

## Uncertainties

- **Mismatched figures.** The paper reports 99.7 hours and 53 objects. The repository reports 99.2 hours, 54 tasks, and 51,118 episodes. We have not confirmed the cause.
- **No peer review.** The 215 and 779 figures come from the READMEs. We have not checked the original files.
- **Dates.** We could not confirm the date of the mgierlach repository. We could only confirm the release date of ghost grasps (December 27).
- **Relationship to the filters.** It is unclear why the 779 episodes passed Lute's filters.
- **Clipping.** The materials do not discuss the effect of the [0, 1] clipping.

## Summary

- Third parties have reported 215 fully duplicated episodes (about 0.4% of the total, and 22.9% of frames in one task) and 779 gripper-signal episodes that disagree with the video (about 1.5%) in soft-yubi-100h.
- Freshness and stall checks may miss stuck values and mismatches with reality. Checks from a different family, such as cross-checking against video, fill that gap.
- Duplicate and mismatch checks are worth examining per task, not only as overall averages.
- After repair, recompute the derived statistics.
- Thresholds differ between sources, and we found none validated against policy performance.
- Before commercial use, check the license at the primary source. If you handle worker video, check your compliance with Japan's APPI, also at the primary source.

## Sources

- [Robot-Matched Soft Fingers for UMI Data Collection: Lessons from 100 Hours of Pick and Place (arXiv 2611.03779)](https://arxiv.org/html/2611.03779)
- [GitHub - lute-corp/soft-yubi](https://github.com/lute-corp/soft-yubi)
- [GitHub - mgierlach/robot-data-curation](https://github.com/mgierlach/robot-data-curation)
- [GitHub - Ilniczak/ghost-grasps](https://github.com/Ilniczak/ghost-grasps)
- [RoboCap-10k: A Metrically Accurate Egocentric Dataset for Robot Learning (arXiv 2611.26916)](https://arxiv.org/html/2611.26916)
- [groundedsi/RoboCap-10k · Datasets at Hugging Face](https://huggingface.co/datasets/groundedsi/RoboCap-10k)

---

*HUMI builds [HUMI Inspect](/inspect/), software that checks first-person and robot-camera training video and tells you which footage is usable. To try it on your own data, [request a pilot](/inspect/#pilot).*
