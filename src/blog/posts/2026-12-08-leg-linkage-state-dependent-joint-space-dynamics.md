---
title: "Leg Linkages Make Transmission Ratios Pose-Dependent: Reading arXiv 2612.03166 Through Reflected Inertia and Friction Mapping"
date: 2026-12-08
description: "arXiv 2612.03166 argues that leg linkage mechanisms make actuator-to-joint torque transmission pose-dependent, so models with a constant transmission can miss real robot behavior; this post breaks down the argument through inertia and friction mapping."
translation: /ja/blog/leg-linkage-state-dependent-joint-space-dynamics/
templateEngineOverride: md
---

## Introduction

In humanoid development, the sim-to-real gap, where a controller trained in simulation behaves differently on the real robot, has long been a persistent problem. Common explanations include motor modeling errors, contact handling, and sensor noise. Far fewer discussions question the mapping itself: how the force an actuator produces reaches the joints, the "mapping into joint space."

The preprint "State-Dependent Effects of Leg Linkage Mechanisms on Joint-Space Dynamics in Humanoid Robots" (arXiv:2612.03166), posted to arXiv on December 2, 2026, focuses on this mapping. The authors are Kenya Mori, Shoichi Matsuda, Taiki Ishigaki, Mehdi Benallegue, Marwan Hamze, Soh Yukizaki, and Eiichi Yoshida. We have not been able to confirm their affiliations, so we do not treat this as the work of any particular country or research institution.

Recently, this blog covered a paper on parallel ankle transmission and the mapping to PD gains (Asimov 1, December 6 article). This new paper enters the same problem space from the side of the joint-space model (inertia, friction, and torque transmission) rather than controller gains. This post also focuses on that angle.

## Background: Actuator Space and Joint Space

The actuator space describes the force an actuator produces in drive-side coordinates, such as motor rotation or linear actuator extension and retraction. The joint space describes the same system in terms of the angles and angular velocities of the joints that actually move.

In a typical serial joint, the relationship between the two is simple. The motor angle and joint angle are linked by a gear ratio, and torque is converted by the same ratio. In this case, the inertia seen from the motor side (reflected inertia) acts on the joint side in proportion to the square of the gear ratio. This is textbook material, and it holds because the ratio is a constant.

When a leg is driven through a linkage, this assumption breaks down. The relationship between linear actuator extension and joint rotation becomes a function of the joint angle itself. The transmission ratio is no longer a constant; it changes with pose.

## The Paper's Claims and Target Robot

The paper's main claims are roughly as follows:

- The linkage can reduce inertia on the distal side of the leg.
- At the same time, torque transmission from actuator to joint becomes state-dependent.
- As a result, a gap can arise between simulation and the real robot.
- Explicitly modeling the linkage improves how well the real robot's response is reproduced, especially in large-amplitude motions.

The target robot is RHP7, and the simulations use MuJoCo. Each leg has six joints, and all joints except the hip yaw are driven by linear actuators. There are two types of linkages: the hip and ankle roll/pitch use a structure that combines a parallelogram four-bar linkage with a triangular linkage. The control frequency is 500 Hz.

The baseline for comparison is model M1. M1 treats the linkage as a normal rotational joint and ignores state-dependent torque transmission. In other words, it is close to the assumption implicit in many current simulations: the joint is a serial rotational joint with a constant transmission.

## Reading the Four Linkage-Dependent Terms as Mechanics

The paper's model contains four terms that depend on the linkage. What follows interprets those terms in general mechanics language. It is not a direct restatement of the paper's equations but a summary meant to clarify the derivation.

Suppose the actuator-space velocity \(\dot{q}_a\) and the joint-space velocity \(\dot{q}\) are related by a pose-dependent Jacobian \(J(q)\) as \(\dot{q}_a = J(q)\,\dot{q}\). From the principle of virtual work, the torque that actuator force \(f\) exerts on the joints is \(\tau = J(q)^{\top} f\). Four terms emerge naturally from this.

**1. State-dependent torque transmission**
This is the \(J\) in \(\tau = J^{\top}(q) f\) itself. For the same actuator force, joint torque changes as the pose changes. The "gear ratio" of a serial joint is the special case where \(J\) is constant.

**2. Equivalent joint inertia**
When the mass and rotational inertia on the actuator side are mapped to the joint side, the result takes a form like \(J^{\top} M_a J\). What corresponds to the square of the gear ratio becomes a function of pose. One can read this as saying that even though the linkage can reduce distal inertia, the remaining inertia still varies with pose.

**3. Geometry-derived velocity-dependent term**
The drive-side acceleration can be written as \(\ddot{q}_a = J\ddot{q} + \dot{J}\dot{q}\), which introduces a term containing \(\dot{J}\). This term acts in a way close to the square of joint velocity, so it becomes more noticeable in faster motions. A constant gear-ratio model does not have this term at all.

**4. Friction mapped to joint coordinates**
Friction inside the actuator is also mapped to the joint side through \(J^{\top}\), just like torque. Even if the motor-side friction parameters are constant, the friction seen from the joint side changes with pose.

Putting these four together, the paper's core point can be summarized as follows: the aim is not simply to make the motor model more precise, but to treat the conversion between motor and joint as a function of pose.

## Conditions Under Which the Effect Matters

According to the paper's simulations, the state-dependent Jacobian and its dynamic terms produce torque variations that cannot be ignored. The variations are most pronounced when joint excursion is large, when velocity is high, and when acceleration is large.

This is consistent with the breakdown above. Large excursions produce large changes in \(J\), and high velocity or acceleration makes the terms containing \(\dot{J}\) matter. Conversely, if evaluation covers only slow, small-amplitude motions, the difference from a constant-transmission model is hard to see. The fact that evaluation conditions can lead to a "no difference" conclusion is a caution for validation design.

Note that "cannot be ignored" is a qualitative description, as far as we could confirm. This post does not quote the specific magnitude of the torque variations or the numerical error between simulation and the real robot. If you need those numbers, check the original PDF.

## Linkages in Other Research

This paper reports results from a single platform. For context, we also refer to other preprints that deal with joint coupling caused by closed linkages.

- **Arcadian (arXiv:2611.29868)**: An open-source humanoid that uses commercially available Damiao QDD actuators. The knee and ankle pitch have external gear stages of 1:2.5 and 1:3. The closed linkage makes the joint mapping linear, but off-diagonal coupling still occurs; moving the knee also changes the ankle angle.
- **arXiv:2610.16604**: Covers coupling caused by a nonlinear parallel mechanism for dynamic humanoid legs. The report states that with the ankle motor held fixed, simply bending the knee from 0 to 1.68 rad moves the ankle pitch through part of its range. The coupling also narrows the workspace of achievable ankle velocities at a given knee angle.
- **arXiv:2507.00273**: Notes that GPU-parallel reinforcement learning frameworks in the Isaac Gym family do not handle closed-chain kinematics by default. As a result, many studies approximate parallel mechanisms with serial chains, and the paper suggests such approximations can lead to suboptimal results.

All of these point in the same direction as this paper: closed linkages create coupling between joints and pose-dependent mappings. However, they are separate studies with different robots and mechanisms. From them alone, it does not follow that every humanoid will show errors of the same size. What can be said with confidence is that learning environments also have difficulty handling closed chains by default, and that this is a point that cannot be ignored when considering the sim-to-real gap.

## Assumptions for Reading This Paper

- This is a v1 preprint and has not been peer-reviewed.
- The evaluation is based on one robot, RHP7, using simulation and real-robot experiments. The paper does not allow us to judge generalization to other robots such as those from Unitree or Tesla.
- RHP7 has no joint torque sensors. As a result, the effect of the linkage has not been directly verified against measured joint torque.
- Some entries in RHP7's parameter table (for example, the numeric string for the hip pitch) are not quoted here because we could not establish their meaning.

## Implications for Japan

What follows is inference that the paper does not state directly. The strength of the basis differs from item to item.

**Reducer and transmission mechanism makers**
In legs driven through linkages, design value may extend beyond the ratio and efficiency of the reducer alone to the geometry of the linkage and the mapping into joint space. However, this is an inference from a single preprint.

**Makers of linear actuators, roller screws, and ball screws**
The RHP7 diagrams show linear actuator units, which indicates that screw-driven joints fall within this design space. However, the size of that market and the extent of adoption cannot be determined from the materials at hand.

**Torque sensor and estimation technology vendors**
RHP7 has no torque sensors. One can read this as meaning that if a robot runs without sensors, the accuracy of the model becomes even more important. This point connects to the December 2 article on "Torque Sensing and Sensorless Estimation," so please refer to that article for details.

**Manufacturers introducing humanoids**
If policies tuned in simulation are used on legs with closed linkages, a company may need in-house capability to model the linkages. However, the effort involved cannot be estimated from the materials.

**Investors**
This paper reports results from a research platform and contains no company names, revenue, or supply chain data. It should be read not as financial material but as a technical signal pointing to design and modeling challenges.

## Summary

- arXiv:2612.03166 argues that leg linkage mechanisms make actuator-to-joint torque transmission pose-dependent, so a model with constant transmission can miss the real robot's dynamics.
- The model includes four linkage-dependent terms (state-dependent torque transmission, equivalent joint inertia, geometry-derived velocity-dependent terms, and friction mapped to joint coordinates). The paper reports that reproduction of real-robot response improved, particularly in large-amplitude motions.
- The effect is reported to be most pronounced when joint excursion, velocity, and acceleration are large. If evaluation is limited to slow motions, the difference becomes hard to see.
- Other research also points to coupling between joints caused by closed linkages and to the difficulty of handling them in learning environments.
- This is a v1 preprint reporting results from one robot. The error magnitudes are unconfirmed, and all implications for Japan are inference.

## Sources

- [State-Dependent Effects of Leg Linkage Mechanisms on Joint-Space Dynamics in Humanoid Robots (arXiv:2612.03166)](https://arxiv.org/abs/2612.03166)
- [Same paper, HTML version v1](https://arxiv.org/html/2612.03166v1)
- [Same paper, PDF](https://arxiv.org/pdf/2612.03166)
- [Arcadian: Open-Source Humanoid Ecosystem for Accessible and Customizable Research and Education (arXiv:2611.29868)](https://arxiv.org/pdf/2611.29868)
- [Design and Analysis of a Nonlinear Parallel Mechanism Coupling for Dynamic Humanoid Legs (arXiv:2610.16604)](https://arxiv.org/pdf/2610.16604)
- [Mechanical Intelligence-Aware Curriculum Reinforcement Learning for Humanoids with Parallel Actuation (arXiv:2507.00273)](https://arxiv.org/pdf/2507.00273)
- [Reflected Load Inertia Example - SOLIDWORKS Design Help](https://help.solidworks.com/2019/english/SolidWorks/motionstudies/r_reflected_load_inertia_examples.htm)
- [Apparent Inertia - ScienceDirect Topics](https://www.sciencedirect.com/topics/engineering/apparent-inertia)
