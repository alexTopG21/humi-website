---
title: "Should Humanoid Joints Measure Force or Estimate It? The Dividing Line Between Torque Sensing and Sensorless Estimation"
date: 2026-12-02
description: "This article maps the design fork in humanoid joints between dedicated torque sensors and estimating external force from motor current and encoders, drawing on materials from GENTO, Honpine, HIGEN RNM and others."
translation: /ja/blog/humanoid-joint-torque-sensing-vs-sensorless/
templateEngineOverride: md
---

## Introduction

Engineers are beginning to disagree on how humanoid robots should sense force at their joints. One camp argues for building a dedicated torque sensor (a component that directly measures the rotational force acting on a joint) into every joint. The other holds that external force can be estimated well enough from motor current and two encoders (position sensors that read rotation angle).

This choice affects the cost per joint, inertia (the mass of rotating parts and how hard they are to move), wiring, and control design. Component makers are already selling products in each of these areas.

This article reviews sources that discuss direct sensing, two companies that build torque sensors into their joint modules, one company that promotes sensorless estimation, and an academic paper. It then compares what each source actually measures, and considers what the findings may mean for Japanese component suppliers and adopters, to the extent the sources support.

The sources differ in how recent they are. Only the Robot Report article (November 30, 2026) falls within the past two weeks. GENTO's announcement is dated November 13, Honpine's is about 27 days old, HIGEN RNM's is dated August 31, 2026, and the academic paper is from 2023. I include older material for comparison, and each date is stated where it appears.

## The Core Issue: Position Sensing Cannot See External Force

Humanoids are regularly subjected to outside forces during walking, grasping objects, and physical contact with people. Many earlier robots were controlled mainly through position information from encoders.

The Robot Report article argues that humanoid developers need to look beyond conventional position feedback. Position sensors are essentially blind to external mechanical loads. The article contends that direct force and torque sensing should be evaluated for how much it could improve walking, dexterity, safety, and real-time control.

This article reads the sources' claims in three groups:

- **Direct measurement with dedicated sensors**: the approach of adding a dedicated force or torque measuring device (the Robot Report's argument)
- **Built into the joint module**: integrating a torque sensor into a joint unit that combines motor, reducer, and driver (GENTO, Honpine)
- **Sensorless estimation**: estimating external force from motor current and encoder information without a dedicated sensor (HIGEN RNM)

The first two both use sensors, and their difference is mainly where the sensor is placed.

## Each Company's and Study's Approach

### 1. The Robot Report: Arguing for Direct Sensing

The Robot Report article treats fingertip sensing and joint sensing separately. According to the article, hands need different sensing methods from joints, and it cites capacitive and magnetic tactile arrays as examples. The article's framing is that joint force sensing and hand tactile sensing are distinct engineering problems that should be designed separately.

However, the article does not refer to any specific humanoid model, and it offers no torque sensor cost figures or test data. It is a piece on design principles and cannot be read as evidence from actual machines.

### 2. GENTO and Honpine: Torque Sensors Built into Joint Modules

GENTO, a Chinese company, published an article timed to its debut at CoRL 2026 that explains the design philosophy behind its arms. All of its arms have seven degrees of freedom, and every joint has MEMS (microelectromechanical systems) torque sensing. For its core arm product, the company reports a minimum detectable torque of 0.02 N·m and absolute force control accuracy within 0.3 N·m. It also says its joint module, which integrates the motor, reducer, driver, encoder, and brake, is about 25% lighter than a comparison product. The source does not state what the comparison is against, so this figure cannot be evaluated.

Honpine's TCHL, also from China, is an integrated joint unit for humanoids, collaborative robots, and lightweight robot arms, with a built-in torque sensor on the output side. According to the press release, the torque sensor is built directly into the structure of a harmonic drive (strain wave gearing), measuring the load on the output side in addition to motor-side position.

The notable point here is where torque is measured. Measuring on the output side, after the reducer, captures the load the joint actually experiences. However, integrating the sensor with the gearing likely makes the module harder to design and manufacture. This is my inference; the sources do not say so.

### 3. HIGEN RNM and Academic Research: Sensorless Estimation

Korea's HIGEN RNM, on August 31, 2026, unveiled an actuator platform for humanoids. It says it estimates external force without a dedicated joint torque sensor, using data from two encoders and motor current measurement. The sources do not explain the estimation details, including how the two encoders are used.

The company offers six joint designs, with rated torque ranging from 60 Nm to 348 Nm. It also claims that, based on an axial flux permanent magnet (AFPM) motor structure, it reduced actuator volume by 30% and increased torque density by 30% under reference conditions. These are company claims, and I found no independent verification.

On the academic side, a 2023 paper (arXiv:2309.04138) provides background. The authors note that the contact wrench (the combination of force and moment) at a humanoid's foot can be measured with a force-torque sensor (FTS), but that FTS adds cost, inertia, complexity, and failure risk. They argue that learning-based estimators could reduce these burdens in mass production. However, this is a proposal in a paper and does not show results in the field.

## What the Comparison Shows: The Targets Differ

It is tempting to rank these sources as methods, but a closer look shows that they do not measure the same things.

| Source | Main target | Nature |
|---|---|---|
| Robot Report | Joints (hands treated separately) | Design principles, no figures |
| GENTO | Each arm joint | Company-reported values |
| Honpine TCHL | Load on reducer output side | Product announcement |
| HIGEN RNM | External force estimation at joints | Company-reported values (volume and torque density) |
| arXiv 2309.04138 | Contact force at the foot | Proposal in a paper |

The sensor-side figures (GENTO's 0.02 N·m and 0.3 N·m) are measures of force control precision. The sensorless-side figure (HIGEN's 30%) is a measure of actuator volume and torque density. The paper concerns contact force at the foot, not joint torque. In short, performance indicators such as detection accuracy and responsiveness appear in different sources from burden indicators such as volume and cost. None of the sources provided here compares both approaches on the same robot under the same conditions.

With this caveat in mind, here is what the sources do and do not support on four comparison points.

**(1) Cost**
Dedicated sensors generally add parts, and the paper points to the added cost of FTS. However, the sources give no unit price comparison, so it is impossible to judge how cheaply integrated sensors can be made at volume.

**(2) Inertia**
The paper cites increased inertia for FTS mounted on the foot. That does not necessarily carry over to sensors built into joints. HIGEN's emphasis on smaller volume suggests a design focused on compactness and light weight, but the sources do not establish a causal link to the presence or absence of sensors. GENTO's "about 25% lighter" also lacks a stated comparison basis.

**(3) Wiring**
Adding sensors tends to add signal lines, and the general design view is that signals should be processed inside the module so that only integrated signals leave it. GENTO's integration of the driver and encoder into the joint module fits this direction, but there is no comparative data on wiring volume.

**(4) Control responsiveness**
None of the sources compares whether direct measurement or sensorless estimation has an advantage in force control bandwidth. As a general principle, sensorless approaches depend on the accuracy of the estimation model and the speed of computation, and that is as far as the sources allow.

## Implications for Japan

The following is my analysis of what can be read from the sources. It is not a claim made by the sources themselves.

**Reducer makers**
Honpine's example builds the torque sensor into the structure of a harmonic drive. If this configuration spreads, the value a reducer maker offers at the joint could expand from gear performance alone to an integrated module that includes sensing. For Japanese harmonic and planetary reducer makers, a key decision may be whether to keep sensing in-house or leave it to others. Conversely, if sensorless approaches like HIGEN's become mainstream, the properties required of reducers may shift in another direction, toward volume and torque density.

**Sensor makers**
GENTO explains that it designs its joint MEMS sensors in-house, and the Robot Report positions sensing as a design-stage decision. For Japanese strain gauge and MEMS sensor suppliers, the key question is whether humanoid OEMs will buy sensors from outside or make them internally. The sources do not resolve this.

**Manufacturers adopting humanoids**
The choice of sensing affects safety and tasks involving frequent contact. However, the sources do not address specific applications in Japanese manufacturing. Companies considering adoption can compare vendor specifications more easily if they first define whether their tasks involve contact and how much force accuracy they need.

**Investors**
Sensor-integrated approaches (GENTO, Honpine) and sensorless approaches (HIGEN RNM) are likely to differ in bill of materials (BOM) structure and profit structure. However, the sources do not contain cost data that would show which is more advantageous. Joint unit price, production volume, and serviceability each need to be checked individually.

## Open Questions and Caveats

**The superiority of either approach is unresolved.** HIGEN's sensorless claims, the Robot Report's recommendation of direct sensing, and the 2023 paper's cost argument each address different targets with different metrics. No report here compares both approaches on the same robot.

**Vendor figures are unverified.** GENTO's accuracy, HIGEN's volume and torque density improvements (both 30%), and Honpine's specifications are all company announcements, and I found no third-party verification.

**The sources are skewed.** Only one source from the past two weeks, the Robot Report article, is included, and it is not based on a specific product or test. The rest are company announcements from several weeks to several months ago, plus a 2023 paper. The view that "approaches are currently diverging" is my synthesis of these materials, so please keep that in mind.

**Some figures were excluded.** A February 2026 investor presentation from Schaeffler AG appears to include a note on the BOM share of force-torque sensors. However, because of the slide layout, I could not confirm which component the figure refers to, so I have not used it in this article.

## Summary

- Force handling in humanoid joints can be divided into dedicated sensors, sensors built into the joint module, and sensorless estimation.
- The Robot Report argues that position feedback alone cannot reveal external force and urges consideration of direct force and torque sensing, but it presents no figures or tests.
- GENTO equips every joint with MEMS torque sensing, and Honpine's TCHL integrates an output-side torque sensor into the structure of a harmonic drive.
- HIGEN RNM promotes estimating external force from two encoders and motor current, and claims improvements in volume and torque density.
- The sources do not measure the same targets with the same metrics, so no verdict on either approach is possible at this point. What to watch for is comparison data under identical conditions and third-party verification.
- For Japanese reducer and sensor makers, whether to integrate sensing into their own modules may become a key decision.

## Sources

- [Why humanoids need more than position feedback (The Robot Report)](https://www.therobotreport.com/why-humanoids-need-more-than-position-feedback/)
- [Why Build a Humanoid Robot From the Sensor Up? The Thinking Behind GENTO's CoRL 2026 Debut (Robotics and Automation News)](https://roboticsandautomationnews.com/2026/11/13/why-build-a-humanoid-robot-from-the-sensor-up-the-thinking-behind-gentos-corl-2026-debut/107075/)
- [HONPINE TCHL Joint Module Adds Built-In Torque Sensor for Humanoid Robots (openPR)](https://www.openpr.com/news/4681263/honpine-tchl-joint-module-adds-built-in-torque-sensor)
- [HIGEN RNM Unveils Humanoid Robot Actuator Platform - AI Brief](https://dailyaibrief.com/news/higen-rnm-unveils-humanoid-robot-actuator-platform-AJlyw9nf)
- [HIGEN RNM Targets Humanoid Robotics' Next Bottleneck: The Actuator (AI Journal)](https://aijourn.com/higen-rnm-targets-humanoid-robotics-next-bottleneck-the-actuator/)
- [Proprioceptive External Torque Learning for Floating Base Robot and its Applications to Humanoid Locomotion (arXiv:2309.04138)](https://arxiv.org/html/2309.04138)
- [Schaeffler AG investor presentation "Humanoids at Schaeffler" (February 2026)](https://www.schaeffler.com/remotemedien/media/_shared_media_rwd/08_investor_relations/presentations/20260205_humanoids_at_schaeffler.pdf) (figures not used in this article)
