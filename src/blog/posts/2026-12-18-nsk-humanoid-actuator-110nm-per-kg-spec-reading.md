---
title: "Reading NSK's Humanoid Actuator Specs: The \"110 N·m/kg\" Figure Combines a Repeated Peak Torque with a Mass Ceiling"
date: 2026-12-18
description: "We break down NSK's published \"110 N·m/kg\" figure for a rotary humanoid actuator by looking at how it pairs repeated peak torque with a mass stated as \"1.0 kg or less,\" along with undisclosed items and timing discrepancies."
translation: /ja/blog/nsk-humanoid-actuator-110nm-per-kg-spec-reading/
templateEngineOverride: md
---

## Introduction

NSK, a maker of bearings and ball screws, has published specifications for an actuator (the drive unit that generates power and moves a joint) intended for humanoid robot joints. The company's technical review (No. 2617, dated May 2026 on the page) lists figures for its rotary unit. According to a news aggregator, NSK announced its robot actuators on November 26, 2026, and previewed its exhibit at RoboNext2026 at Intex Osaka on December 2–4, 2026. The company says it is advancing sample supply and targets market launch in fiscal 2027.

The headline number is a torque-to-weight ratio of roughly 110 N·m/kg. That figure, however, rests on two phrasings: "repeated peak torque" and a mass of "1.0 kg or less." This article does not cover NSK's market entry as such. Instead, it focuses on **what the spec-sheet wording does and does not guarantee**.

Note that what I could confirm is limited to search-result excerpts from NSK's technical review and several news and market reports. I could not read the full PDF, and I could not confirm the test conditions. Please read with that in mind.

## NSK's Specifications for the Rotary Unit

Technical review "Actuators for Robotics Applications" (No. 2617) gives the following figures for the rotary unit. They are presented as a result of using NSK's proprietary high-performance bearings.

| Item | Value |
|---|---|
| Repeated peak torque | 110 N·m |
| Torque-to-weight ratio | Approx. 110 N·m/kg |
| Outer dimensions | φ80 × L79 mm |
| Mass | 1.0 kg or less |
| Hollow bore | φ18 mm (allows cables and piping to run through the inside of the joint) |

The review states that actuators for humanoid joints and moving parts face demands beyond the high precision and reliability traditionally required of industrial robots. The three requirements it lists are compactness and light weight, high backdrivability (the ability to be moved back from the output side by an external force), and integration of the mechanical and electrical systems.

Another issue of the same technical review (No. 2620) covers a magnetostrictive torque sensor with dual detection channels, which it expects to be used in electric bicycles, collaborative robots, and humanoids. The review also says NSK developed a rotary actuator for robot joints and a linear actuator for linear motion in cooperation with Delta Electronics, Inc.

## Breaking Down "110 N·m/kg"

The arithmetic is simple: 110 N·m ÷ 1.0 kg = 110 N·m/kg, which matches the published value.

What deserves attention is that the mass is given as "1.0 kg or less." If the actual mass is below 1.0 kg, the torque-to-weight ratio is higher than 110 N·m/kg. In that sense, the figure can be read as a lower-bound-leaning value, meaning "at least this much."

However, the excerpts do not show whether the denominator used in the calculation was the upper-limit 1.0 kg or a measured mass. Given the "approximately 110" wording, the figure may have been calculated using a mass near 1.0 kg, but that is my inference. The "lower bound" reading also holds only if the 110 N·m numerator is consistent with the other stated conditions.

There is another angle from the outer dimensions. A cylinder of φ80 × L79 mm has a volume of about 0.40 L (my rough estimate, without subtracting the roughly 20 cm³ hollow bore). Packing a 110 N·m peak into that envelope suggests a high-density design. Whether the outer dimensions include an external driver or cables, however, cannot be confirmed from the excerpts.

When comparing torque-to-weight ratios across products, at least the following three points need to be aligned:

1. **Type of torque**: peak or rated, repeated or continuous
2. **Definition of mass**: whether it includes the reducer, motor driver, encoder, brake, and cables
3. **Test conditions**: temperature, voltage, and load duty cycle

## "Repeated Peak" Is Not "Continuous"

The term most requiring careful reading this time is "repeated peak torque." Peak torque is the maximum torque that can be produced for a short time, and "repeated" appears to mean that it can be produced multiple times. The excerpts, however, do not say how often or for what durations it can be repeated, or how much the temperature rises in the process. It is a different metric from the torque that can be sustained continuously.

Motors and drivers generate heat when energized, so short-duration peak capability and continuous operating capability are fundamentally different. Humanoid motion includes situations where high torque is needed for a moment and situations where a steady load persists for a long time. The required specification changes substantially depending on which situation dominates. I covered the thermal analysis in an earlier article, so I will not repeat it here. The point to make is that **you should not reinterpret "peak" as "capability usable continuously."**

For reference, a GitHub issue (a proposal for a framework that evaluates robot joint capability against the required range of a task) makes the point that manufacturers' published specifications are not independent measurements of continuous operation, but remain material for packaging and peak-value comparisons. However, this is an opinion from an individual or community source with weak standing as a reference, not an explanation from NSK itself. It does not refute NSK's figures, so I cite it only as a caution for reading them.

## Items Not Confirmed in the Excerpts

Within what I could confirm, most of the specifications needed for selection are not provided.

- Reduction ratio, rated torque, continuous torque, maximum rotational speed, rated voltage
- Quantitative backdrivability values (such as back-driving torque or friction). These are listed as a requirement, but I could not confirm any numbers.
- Test conditions (temperature, duty, measurement method)
- Whether the mass includes the driver and encoder

Although NSK lists backdrivability as a requirement, the excerpts do not quantify it. For applications that prioritize compliance against external forces, this is the value most worth comparing. Once sample supply begins, it is also something that can be measured on actual hardware.

## What the Φ18 mm Hollow Bore Means

The hollow bore is a feature for routing cables and piping through the inside of a joint. If wiring can be housed within the joint axis, it becomes easier to organize compared with external harnesses. In this respect, the φ18 mm bore is an important design item.

Whether this bore diameter is enough for actual wiring, however, depends on conditions on the robot side: the number and thickness of power, communication, and sensor lines, and the lines routed to fingertips or wrists, along with the required bend radius. NSK's materials do not allow those judgments to be made. The service life of wiring under continuous rotation and repeated flexing is also not presented here. Robot makers considering adoption will need to run pass-through tests with their own harnesses.

## Implications for Japan (What the Materials Support)

**For component makers**
NSK is a maker of bearings and ball screws, and it has begun offering products at the joint-unit level, one layer higher. The materials state that the actuator uses NSK's proprietary bearings. According to a news aggregator, an ultra-compact ball screw for robot hands is scheduled for release in 2027. For domestic bearing and screw suppliers, NSK may be both a component competitor and a supplier that can provide complete units. However, the sources I checked do not say where NSK sources its reducers.

**For robot makers (integrators)**
A repeated peak torque figure alone does not tell you whether a unit will work at your duty cycle. A practical approach is to obtain samples and measure temperature rise, backdrivability, and the wiring margin of the φ18 mm bore under your own motion patterns.

**For investors**
What has been published is a sample-supply plan and a target timing for market launch. The materials do not provide the timing or scale of revenue. Sources also disagree on timing (see the next section). It is safer not to treat these as confirmed dates.

## Points of Uncertainty

- **Discrepancy in launch timing**: NewsMinimalist states that the robot actuators announced on November 26, 2026 (rotary, QDD, and linear) are targeted for market launch in fiscal 2027. Meanwhile, the market report from Mordor Intelligence says NSK aims to enter the market in 2028. Fiscal 2027 runs from April 2027 to March 2028, so the two may not actually conflict, but this is my inference, and neither source describes it that way.
- **Linear actuator figures**: Mordor mentions a linear actuator with a mass of 0.9 kg or less and a motor controller with a conversion efficiency of 97% or more. These come from a secondary source, however, and I could not confirm them in NSK's primary materials. I also have not been able to read Section 2.2 of the technical review, which covers linear actuators.
- **Details of the Delta collaboration**: The fact that the two companies developed products together is stated in NSK's technical review. By contrast, the information that they signed an MoU (memorandum of understanding) in May 2026 appears only in an OpenPR press release and could not be confirmed in a primary source.

## Summary

- For its rotary unit, NSK lists a repeated peak torque of 110 N·m, approximately 110 N·m/kg, dimensions of φ80 × L79 mm, a mass of 1.0 kg or less, and a φ18 mm hollow bore.
- 110 N·m ÷ 1.0 kg matches the published value. Because the mass is "1.0 kg or less," the actual ratio can be read as leaning toward a lower bound, but how the denominator was defined is unclear from the excerpts.
- "Repeated peak" does not mean continuous torque. Within what I could confirm, the reduction ratio, continuous torque, backdrivability values, and test conditions are not disclosed.
- Whether the φ18 mm hollow bore is sufficient depends on each company's harness and durability requirements. Evaluation with samples in-house is a prerequisite.
- Market launch information is mixed between "fiscal 2027" and "2028," so it cannot be treated as a confirmed schedule.

## Sources

- [NSK Technical Review No.2617 "Actuators for Robotics Applications"](https://www.nsk.com/tools-resources/research-and-development/technical-review/2026/actuators-for-robots/)
- [NSK Technical Review (formerly NSK Technical Journal)](https://www.nsk.com/tools-resources/research-and-development/technical-review/)
- [NSK to Showcase Robot Actuators and Thin-Section Bearings at RoboNext2026 (NewsMinimalist)](https://www.newsminimalist.com/articles/nsk-to-showcase-robot-actuators-and-thin-section-bearings-at-robonext2026-a3e1d725)
- [Humanoid Robot Actuator Market Size, Share & 2032 Growth Trends Report (Mordor Intelligence)](https://www.mordorintelligence.com/industry-reports/humanoid-robot-actuator-market)
- [MISSION-CONDITIONED-JOINT-CAPABILITY-001 (GitHub Issue #6230)](https://github.com/Luminous-Dynamics/symtropy/issues/6230)
