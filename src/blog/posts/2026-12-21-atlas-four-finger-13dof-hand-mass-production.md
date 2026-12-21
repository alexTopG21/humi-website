---
title: "Atlas's New Hand Has Four Fingers and 13 Degrees of Freedom: Reading the Design Choice to Drop the Pinky and Prioritize Mass Production and Maintenance"
date: 2026-12-21
description: "Using the four-finger, 13-DOF hand for Boston Dynamics' Atlas, announced in October 2026, as a case study, this article separates confirmed facts from inference to examine the omitted pinky, the single-actuator design, sealed joints, and their relationship to sim-to-real."
translation: /ja/blog/atlas-four-finger-13dof-hand-mass-production/
templateEngineOverride: md
---

## Introduction

Coverage of humanoid robots tends to focus on footage of walking and whole-body motion. But when it comes to picking up, carrying, and assembling parts in a factory, the hand is what ultimately does the work. This article looks at the new hand for Atlas that Boston Dynamics unveiled on October 1, 2026, and reads its design decisions from a technical standpoint.

More than ten weeks have passed since the announcement, so this is not breaking news. Still, the approach is clear: the shape was chosen based on manufacturability, serviceability, and compatibility with simulation, not on imitating the human hand. I think that makes it a useful reference point for comparing future hands. Below, I separate what was confirmed in reporting from my own inferences and interpretations. I should also note that the sources I could consult were mostly secondary coverage, and I did not directly verify Boston Dynamics' own primary materials.

## What Was Announced

According to TechQuire, the new hand was announced on October 1, 2026. Boston Dynamics is a robotics company within the Hyundai Motor Group. The key points are as follows:

- Four fingers (including the thumb), with no pinky
- 13 degrees of freedom (DOF: the number of joints that can move independently)
- Direct drive using a single type of actuator
- Designed with mass production in mind

RobotHOT reports this as a direct-drive, 13-DOF design intended for mass production.

## From 7 to 13: Degrees of Freedom and the "No Pinky" Choice

According to reports, the degrees of freedom nearly doubled, from 7 to 13. A mirror of the Boston Dynamics article (via Google News) describes the thumb as having 4 DOF and each of the other three fingers as having 3 DOF. That adds up to 4 + 3 + 3 + 3 = 13, which matches the description of four fingers. The article also explains that a spreading motion between fingers (finger abduction, or "spread") has been added.

It would be risky to read a change in degrees of freedom directly as a change in dexterity. More DOF means more actuators, wiring, reducers, and control computation. Adding one more finger also means more weight, higher power consumption, more potential failure points, and more assembly labor.

Regarding the decision to drop the pinky, Dylan Thrush, a mechanical engineer on Atlas, is reported to have said that the extra dexterity a pinky provides does not justify the additional three DOF, the larger size, the higher power consumption, and the extra actuators.

In my reading, this reflects a goal of a hand that performs defined tasks reliably over a long period, rather than a "hand identical to a human's." Losing the function of the pinky is certainly a cost. But if the parts and power saved by dropping three DOF are worth more to the system as a whole, the trade-off makes sense on a cost-benefit basis. Public information does not show which tasks need the pinky or how much, so whether this line was drawn correctly will have to be judged by results in the field.

## Unified Drive System, Sealing, and Cable-Free Design

The most distinctive aspect of this hand is less the number of fingers and more its approach to the drive system. The reported features are as follows:

- A single type of actuator throughout
- Fully sealed joints
- No fragile cables that cross joints
- Actuators that are back-drivable (they can be turned in reverse by external force) and are described as having a transparent drive system

Boston Dynamics explains that a back-drivable, transparent drive system supports proprioception (sensing the position and force of one's own joints). It also says that the fingertips and palm have high-density pressure-tactile sensors that detect small contact signals.

My own summary is that this is a combination of two kinds of sensing. On the joint side, because the drive system yields naturally to external forces, the effects of contact are more likely to show up in the joint state. On the surface side, the tactile sensors pick up minute contacts. However, the accuracy or resolution of neither is given numerically in the materials I reviewed.

### Maintainability

According to TechQuire, each actuator pack is a single unit, and if one is damaged, it can be repaired at the part level rather than replacing the entire hand.

In a factory, downtime translates directly into production cost. The smaller the unit replaced when something fails, the lighter the spare-parts inventory and the repair burden. Sealing the joints and eliminating cables also appear aimed at reducing a failure mode in which thin wires break from repeated flexing.

## Relationship to Sim-to-Real

The other key axis is sim-to-real, the approach of transferring control policies learned in simulation to physical hardware.

When teaching a hand manipulation through reinforcement learning, it is common to run large numbers of trials in simulation. But the physical characteristics of simulation and real hardware never match exactly. A common remedy is domain randomization: during training, parameters such as friction and mass are varied randomly so that the controller becomes robust to small discrepancies.

Boston Dynamics says that solving dexterous manipulation requires reinforcement learning in simulation, and that domain randomization is used during training. It also explains that direct drive, a single actuator type, and a back-drivable transmission were chosen to make sim-to-real training more tractable.

To elaborate on my own view: when tendons or multi-stage transmissions are involved, friction, backlash, and delay differ from one path to another, which increases the number of effects that must be reproduced in simulation. With direct drive and only one type of drive system, the modeling work narrows to the characteristics of a single actuator type, and tuning the model to the real hardware becomes a single task. This is my inference; Boston Dynamics has not specifically described this procedure.

Also, the materials I reviewed contain no quantitative evaluation, such as the accuracy of the simulation model or success rates on real hardware. The design direction is clear, but how large the benefit is has not been verified.

## Size and Strength

According to reports, the hand is roughly the size of a large adult human hand, and it maintains strength comparable to the previous generation.

TechQuire states Atlas's overall payload as 110 pounds at peak and 66 pounds sustained. One pound is about 0.45 kg, so converted, that is roughly 50 kg peak and about 30 kg sustained. This conversion is mine. These figures apply to the whole robot, not to the load borne by the hand alone.

## The Mass-Production Perspective

daily.dev reports that Boston Dynamics aims to produce 100,000 of the new Atlas hands per year, attributing the figure to Alberto Rodriguez, the director of robot behavior. However, this number comes via a summary article and has not been confirmed in Boston Dynamics' public materials. It should be treated as a reference value only, not as a basis for planning.

TechlAntis reports that Boston Dynamics is integrating this hand into a mass-production-ready Atlas being developed together with Hyundai Motor.

Once mass production is the premise, the criteria for evaluating a design change. Research hands tend to emphasize the range of motions they can perform, but for mass production the following points matter just as much:

- Part count and assembly labor
- Replacement unit size on failure and serviceability
- Parts procurement and quality stability
- Reproducibility that keeps the gap between simulation and hardware small

My reading is that this hand's form was shaped along these four lines. This is my interpretation; these four items are not officially stated as goals. Its distinctive feature is that it departs from the premise that a humanoid hand should be as close to a human hand as possible, at least for this application.

## Implications for Japan

The points below are inferences, not facts stated in the materials.

### Reducer and Joint Component Makers

Japanese manufacturers have strengths in strain wave gearing (a reducer that achieves high reduction ratios by exploiting the elastic deformation of thin metal parts). Because this hand uses a single type of back-drivable transmission, joint architectures may move in a different direction from configurations centered on strain wave gearing. However, the materials give no details at all about the reducer or motor types, reduction ratios, or suppliers used in the hand. The effect on Japanese reducer makers therefore cannot be determined at this point.

### Sensor Makers

Placing high-density pressure-tactile sensors on the fingertips and palm suggests a trend toward more sensing points per robot. The materials do not say which sensors were adopted or whether they were developed in-house.

### Harmonic Drive Systems (HDS)

According to a Substack summary article, HDS is focusing on integrated actuators that combine a driver, reducer, motor, and sensor. This has some connection to the direction of the Atlas hand, which uses sealed, single-type actuator packs. However, this description comes from an article summarizing an HDS report, and I have not been able to verify it against a primary source. This article also does not cover HDS's financial results.

### The Share of Actuators in Material Costs

Another Substack article reports, citing a view from Mobis of the Hyundai Group, that about 60% of a humanoid's material cost is related to actuators. This figure is a claim from a single source and cannot be treated as an established industry-wide value. If joint components do account for a large share, then Atlas's decision to standardize on one type of actuator would also matter for procurement. Still, this too remains an inference.

## Confidence Levels

- Confirmed in reporting: the announcement date (October 1, 2026), four fingers, 13 DOF, the increase from 7 to 13, a single drive-system type, sealed joints, cable elimination, and part-level repair.
- Presented as quotations: Thrush's explanation about the pinky, and Boston Dynamics' explanation of reinforcement learning and domain randomization.
- Not verified against primary sources: the target of 100,000 units per year, statements about HDS's strategy, and the figure of about 60% for material costs.
- Not disclosed: actuator types, motors, reduction ratios, suppliers, tactile sensor specifications, and success rates on real hardware.
- My interpretation: the reading that mass producibility was prioritized over human-like form, the view that simulation modeling becomes simpler, and the implications for Japanese companies.

## Summary

- Atlas's new hand has four fingers, 13 DOF, and direct drive with a single actuator type.
- Dropping the pinky is reported to reflect a judgment that the value it adds does not justify the extra degrees of freedom, size, power, and actuators.
- Sealed joints, cable elimination, and part-level repair make up a configuration that emphasizes maintainability.
- Back-drivable direct drive is presented as a choice that makes sim-to-real training more tractable. However, the materials do not include quantitative data demonstrating the effect.
- The target of 100,000 units per year has not been verified against a primary source.
- The impact on Japanese joint and sensor companies cannot be determined yet, because the suppliers of reducers and sensors have not been disclosed. The next things to check are the disclosure of actuator specifications and suppliers.

## Sources

- [Boston Dynamics Drops Pinky on New Atlas Hand Built for Mass Production（TechQuire）](https://www.tech-quire.com/articles/boston-dynamics-atlas-four-finger-hand/)
- [Boston Dynamics unveils four-fingered hand for Atlas humanoid（RobotHOT）](https://www.robothot.com/boston-dynamics-unveils-four-fingered-hand-for-atlas-humanoid)
- [A Robust Robot Hand Engineered for Mass Production（daily.dev）](https://daily.dev/posts/a-robust-robot-hand-engineered-for-mass-production-gwulnpxek)
- [Boston Dynamics drops pinkie on new humanoid hand（Google News経由）](https://news.google.com/read/CBMiiAFBVV95cUxPcldnVVBSMG9Ka2JIM0pSNVdhWmg5ZWphb3p1Uy02WExDZnhsbXJJQ0RBbllPajdzN0oxUkZGdjJEQnA2N2s2RnI0SjRRa0h0Sm82ZTF2VFlreTE3YzNyY29pMlJhVnVfUFB1MnJrZU1NeGhaQkpueUVLdHprV0pBQmtIRFVJMUVV?hl=en-US&gl=US&ceid=US%3Aen)
- [Boston Dynamics drops the pinky on new 13-DOF Atlas hand（AI Weekly、AI支援の要約）](https://aiweekly.co/alerts/boston-dynamics-drops-the-pinky-on-new-13-dof-atlas-hand)
- [Boston Dynamics gave its Atlas robot a four-fingered hand on purpose, and it works better than five（The Techlantis）](https://thetechlantis.com/news/atlas-robot-new-hand-design-boston-dynamics)
- [Harmonic Drive Systems : The Reducer Is the Bottleneck（Substack）](https://constraintalpha.substack.com/p/harmonic-drive-systems-the-reducer)
- [Half the Humanoid Is a Car Part（Substack）](https://automotivecloudwatch.substack.com/p/half-the-humanoid-is-a-car-part)
