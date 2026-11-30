---
title: "PACT Prototype Deviated From Predictions by Up to 24.5%: Tendon Drive and Transmission Loss in Humanoid Hands"
date: 2026-11-30
description: "Comparing papers on remote tendon-driven hands that move motors from the fingers to the forearm or hub, this post examines the gap of up to 24.5% between predicted and measured performance that PACT reported, and where tendon and sheath friction fits in."
translation: /ja/blog/remote-tendon-hand-transmission-loss-pact/
templateEngineOverride: md
---

## Introduction

When designing a humanoid hand, one of the first decisions is whether to put the motors inside the fingers or outside them. Recent arXiv papers show a growing number of "remote tendon-drive" designs, in which the motors move to the forearm, a hub, or the torso, and force is carried to the fingers by tendons (wire-like tension members) or Bowden cables (cables in a outer sheath).

This post reviews several papers on this trend, then focuses on a result reported by PACT (arXiv:2611.05302), submitted on November 3, 2026: its prototype deviated from the design-stage predictions by up to 24.5%. The authors attribute the main cause of this gap to transmission loss that was not included in the model. This post argues that friction and routing in the tendons and sheaths should be treated not as mere implementation details, but as factors that create the gap between simulation and hardware.

The main sources here are preprints and prototype reports. They do not show mass production, pricing, or shipment records. For many of the papers, this review relies on abstracts or search snippets rather than full texts. Numbers are presented as each paper reports them, and any points I could not verify are noted as such. The implications for Japanese industry are my own inferences, not claims made by the papers.

## Background: Why Move the Motors Out of the Fingers?

The MM-Hand paper lists three problems with conventional designs, in which actuators are packed inside the hand:

- They occupy space inside the hand.
- They increase the mass of the end effector.
- They trap heat near the hand.

One answer is to move the drive source outside the hand. The papers I reviewed place the motors differently. MM-Hand uses a separate motor hub, SoftHand Model-W places them in the forearm, and a lightweight hand that uses Bowden cables puts them in the torso. Ruka-v2 also pulls tendons from motors in the forearm.

The locations differ, but the direction is the same: keep mass and motors away from the fingers. In general, the less mass and inertia at the distal end, the less load on the arm and wrist. However, this set of papers does not quantitatively compare that effect.

On the other hand, if the motors are moved away, force has to travel a long path to reach the fingers. That is where friction becomes the main issue. In other words, this design trades the benefit of moving mass and heat out of the hand for accepting losses along the path.

## Tendon Drive Basics and "Transmission Loss"

In tendon drive, a motor reels in a tendon to bend a joint. There are two main ways to return the joint:

- A passive element, such as a spring, returns it.
- Antagonistic tendons actively drive it in both directions.

Tendons often run through sheaths (tubes that guide the tendons). Friction between the tendon and the sheath, along with tendon length changes that depend on the routing, affects how force and motion are transmitted. In this post, I use "transmission loss" to refer collectively to the force lost, and the drop in response, between the motor output and the finger.

MM-Hand treats this friction loss and the variation in tendon and sheath length as subjects of analysis. SoftHand Model-W also uses PTFE sheaths to deal with friction. PACT identifies the loss not being included in its model as the main cause of the gap between prediction and measurement. The three papers use different designs, but they all treat friction and loss as key design variables.

## PACT: The Gap Between Prediction and Hardware

PACT (Pose-Robust Actuation Co-Design for Tendon-Driven Robotic Hands) is a co-design paper that optimizes tendon routing, moment arm (the distance from the joint center to the tendon), and capstan (a pulley-like part around which the tendon wraps) dimensions at the same time.

The target is a four-degree-of-freedom finger. The actuators use quasi-direct drive (a method that keeps the gear ratio low to approach direct-drive characteristics), and the tendons are arranged in an asymmetric N+1 topology.

The main reported figures are as follows:

- Task-force coverage across eight poses: 0.88 to 1.00
- The **predicted** minimum bandwidth of a single joint within the 70th-percentile human-size range: 5 Hz
- The gap between the measured performance of the prototype and the prediction: up to 24.5%

I have not confirmed a precise definition of task-force coverage for this review. Also, based on the abstract alone, I cannot determine which metric the 24.5% gap refers to (whether it concerns bandwidth or includes other performance quantities). This needs to be checked in the full paper.

What matters most is that the authors themselves attribute the main cause of this gap to "transmission loss not included in the model." The 5 Hz figure is a prediction, not a measurement. It would therefore be a mistake to read the 5 Hz bandwidth as having been achieved on the hardware.

The conclusions that can be drawn are limited, but the implication is not small. Even if routing and dimensions are optimized to raise theoretical performance, insufficient modeling of friction can leave a non-trivial gap with the real hardware. In developing a tendon-driven hand, it seems necessary to build into the design process a step of measuring sheath friction and tendon behavior and feeding those results back into the model. This point is my interpretation drawn from the results, not a claim made by the paper.

## MM-Hand: A Motor Hub and Friction Analysis

MM-Hand (arXiv:2604.17245, submitted April 19, 2026) is a 21-degree-of-freedom remote tendon-driven hand. Its motors are grouped into a separate motor hub.

According to the paper, it analyzes tendon and sheath length variation and friction loss, and uses the results as guidance for routing design and closed-loop joint control. A notable feature is that it tries to handle the loss at both the design stage and the control stage.

On performance, the paper reports that a force of 25 N was produced at the fingertip through 1 m of remote sheath transmission. The sensing is said to include joint angle, tactile sensing, and motor-side feedback. Because the configuration can capture signals from both the joint side and the motor side, it seems easier to evaluate and compensate for the effects of loss. However, this is my inference from the sensor configuration. I have not confirmed whether the paper states the same purpose.

Note also that an alphaxiv summary page of the abstract says the hub drives 22 motors over CAN (a communication standard used in vehicles and elsewhere). I could not confirm this in the PDF text, so if you cite it as a figure, check the original paper first.

On manufacturing, MM-Hand is described as featuring 3D printing and a modular structure.

## SoftHand Model-W: A Carpal-Tunnel-Inspired Route and PTFE Sheaths

SoftHand Model-W (arXiv:2604.00738, April 1, 2026) is a 3D-printed, anthropomorphic, underactuated hand. It uses a tendon route inspired by the carpal tunnel (the narrow passage in the wrist through which tendons run). Placing the motors in the forearm is said to reduce inertia at the distal (fingertip) end.

To address friction, the paper says it uses PTFE tendon sheaths in the section that passes through the carpal tunnel. PTFE is a type of fluoropolymer known for its low coefficient of friction. Here, creating a route close to the human anatomy and suppressing friction through material choice are combined in a single design.

However, the snippet I could access cuts off partway through, so I have not confirmed the overall design rationale or a quantitative evaluation of friction. In this post, I treat it only as an example in which routing design and material selection are inseparable.

## Contrasting Examples: Spring Return and Active Bidirectional Drive

Tendon-driven designs are not all the same. Here are three examples.

**Bowden-cable hand (arXiv:2512.24657, December 2025)**
Each joint is controlled antagonistically by a single motor. The paper reports that deviations in cable length are negligible. The actuator module weighs 690 g, and the authors moved it to the torso. This is not a topic from the last two weeks; it is research from late 2025.

**Ruka-v2 (arXiv:2603.26660, March 2026)**
Each abduction joint is driven by tendons from motors in the forearm. Springs handle the return of the fingers, and the authors say this reduces the actuator requirements for bidirectional control.

**17-degree-of-freedom bidirectional hand (arXiv:2609.36241, September 2026)**
It does not use passive return springs. Antagonistic tendons actively drive flexion and extension, and abduction and adduction. The hand's weight is reported as 220 g.

A spring-return design needs fewer actuators, but leaves the return behavior to the spring. An antagonistic bidirectional design can control the return as well, but adds tendons and control complexity. Either way, friction between tendon and sheath remains. I think that in active bidirectional drive in particular, the effects of friction and tendon length variation should feed directly into control accuracy, which makes the "gap between prediction and measurement" shown by PACT an even more pressing problem. (This is my inference.)

## Implications for Japan (Including Inference)

The following are my inferences, not conclusions the papers draw directly. I indicate how strong the basis is for each item.

**Reducers and motors**
These papers do not quantify how much reducer demand tendon-driven hands would create. What can be confirmed is only that this approach moves mass and motors away from the fingers. Depending on whether the hand's joint drive stays inside the finger or is concentrated in a remote hub, the placement and quantity of parts change. However, the set of papers does not determine which way the design will go. Reducer and motor makers may want to watch this split closely, but I cannot judge whether demand will rise or fall.

**Tendons, sheaths, and polymer materials**
The main engineering variables shared by these papers are friction and transmission loss. These depend on the sheath route and on the materials of the tendons and sheaths (as described for MM-Hand and SoftHand). As a result, technical demands for low-friction liners, precision sheaths, and tendon materials are likely to increase. However, the papers do not mention any Japanese suppliers, and they give no market size or adoption record.

**Sensing**
If transmission loss is the main cause of the gap, as the PACT results suggest, then sensing on both the joint side and the motor side will matter for calibration and compensation. MM-Hand, with its joint angle, tactile sensing, and motor-side feedback, follows that direction. Demand could emerge for measurement technology that evaluates tendon stretch and friction, but at this point that is a hypothesis.

**Manufacturing**
MM-Hand and SoftHand Model-W use 3D printing and modular structures. For hands, this suggests there may be routes that reduce reliance on precision gear machining. However, each is a single prototype model, and neither shows durability or repeatability in mass production.

**An investor's view**
The material I read contains no shipment volume or cost data. These are academic prototype reports and should be treated as technical signals. They do not support any specific company's revenue.

## Caveats and Limitations

- The papers covered here are preprints or prototype reports. In this review, I could not confirm peer review.
- Most of the confirmation is based on abstracts or search snippets, and some statements have not been verified against the full text.
- PACT's 5 Hz is a prediction. The 24.5% gap is based on measurements of the authors' prototype, but the target metric needs to be checked in the full text.
- The Bowden-cable hand (December 2025) and Ruka-v2 (March 2026) are not recent topics.
- The impact on Japanese companies and markets is inference.

## Summary

- Humanoid hands show several examples of remote tendon drive, in which motors move from the fingers to the forearm, a hub, or the torso. The papers cite space inside the hand, fingertip mass, and heat generation as reasons.
- The cost of this approach is transmission loss, including friction in tendons and sheaths. PACT reports a gap of up to 24.5% between prediction and hardware, with unmodeled transmission loss as the main cause. The 5 Hz bandwidth is a prediction.
- MM-Hand and SoftHand Model-W address the loss through control and materials. In active bidirectional drive, this problem is likely to matter even more.
- Implications for Japanese reducers, materials, sensing, and manufacturing remain at the level of inference for now. The papers also contain no shipment or cost data.

## Sources

- [PACT: Pose-Robust Actuation Co-Design for Tendon-Driven Robotic Hands（arXiv:2611.05302）](https://arxiv.org/html/2611.05302)
- [MM-Hand: A 21-DOF Multi-modal Modular Dexterous Robotic Hand with Remote Actuation（arXiv:2604.17245）](https://arxiv.org/abs/2604.17245)
- [MM-Hand（alphaxiv要約）](https://www.alphaxiv.org/abs/2604.17245)
- [SoftHand Model-W: A 3D-Printed, Anthropomorphic, Underactuated Robot Hand with Integrated Wrist and Carpal Tunnel（arXiv:2604.00738）](https://arxiv.org/abs/2604.00738)
- [Antagonistic Bowden-Cable Actuation of a Lightweight Robotic Hand（arXiv:2512.24657）](https://arxiv.org/pdf/2512.24657)
- [Ruka-v2: Tendon Driven Open-Source Dexterous Hand with Wrist and Abduction for Robot Learning（arXiv:2603.26660）](https://arxiv.org/html/2603.26660)
- [Design and Validation of an Antagonistic Tendon-Driven Dexterous Robotic Hand with Bidirectional Operation（arXiv:2609.36241）](https://arxiv.org/abs/2609.36241)
