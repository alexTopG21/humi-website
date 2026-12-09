---
title: "Reading China's MIIT Humanoid Standards SJ/T 12356 and 12357: A \"Comparison Baseline\" for Joints and Hands, and the Numerical Requirements We Still Can't See"
date: 2026-12-09
description: "A look at China's MIIT standards for integrated electric-drive joints (SJ/T 12356) and dexterous hands (SJ/T 12357), issued in November 2026, covering what press reports confirm, what remains unverified, and what it means for Japanese component makers."
translation: /ja/blog/china-miit-humanoid-joint-hand-standards-sjt-12356/
templateEngineOverride: md
---

## Introduction

Discussion of humanoid robots tends to focus on whole-body control and AI models. From the perspective of companies that assemble finished robots, however, much of the competition is happening at the component level. At the center of that layer are integrated joint units, which combine a motor, reducer, encoder (a sensor that detects rotation angle), and driver (the circuit that drives the motor), along with dexterous hands. These are also areas where Japanese component makers compete.

In November 2026, China's Ministry of Industry and Information Technology (MIIT) issued five humanoid-related standards. This article focuses on two of them: SJ/T 12356-2026 for integrated electric-drive joints, and SJ/T 12357-2026 for dexterous hands. I separate what can be confirmed from press coverage from what cannot, and then outline the issues for Japanese component makers and the companies that deploy these robots.

To be clear up front, my sources are English-language news reports and analysis articles. I have not read the standard documents themselves, and I have not been able to confirm any numerical requirements. For that reason, this article focuses less on "what the standard requires" and more on "what the standard is trying to align."

## What Was Published

humanoid.guide, citing 36kr, reports that MIIT issued five humanoid-related standards on November 16, 2026. Pebblous identifies them as "MIIT Announcement No. 30" and explains that the five standards take effect from the date of publication.

The five standards, by number and subject, are:

- SJ/T 12353: training grounds
- SJ/T 12354: training data
- SJ/T 12355: intelligence capability grading
- SJ/T 12356: integrated electric-drive joints
- SJ/T 12357: dexterous hands

The set covers training environments, data, capability assessment, and two component standards. Of these, 12356 and 12357 bear directly on component makers' products.

## The Joint Standard (SJ/T 12356): What It Aims to Align

According to 36kr, the integrated electric-drive joint standard unifies interfaces, performance metrics, and test methods, creating a "comparable and verifiable foundation for product evaluation" that companies and test institutions can use. The appendix summary that Pebblous cites lists the covered items in five areas, along with test methods for each:

- Shape and structure
- Interfaces
- Performance
- Safety
- Electromagnetic compatibility (EMC)

What stands out is that the standard covers not just the names of performance items but also the test methods. Numbers on a datasheet cannot be meaningfully compared if the measurement conditions differ. If test methods are standardized, it becomes possible to compare joints from different manufacturers using figures obtained under the same conditions. I read this as the meaning behind the phrase "comparison baseline."

At the same time, much remains unclear:

- From the appendix summary alone, I cannot tell whether torque, efficiency, precision, and similar items have numerical minimums or maximums.
- Pebblous notes that the appendix does not make clear which standard covers performance testing for finger joints.

In other words, whether this standard is a "benchmark" that determines pass or fail, or a "framework" that aligns how things are measured, cannot be determined until the full text is read.

## The Hand Standard (SJ/T 12357): A System from Design to Delivery

36kr describes the dexterous hand standard as a system of technical specifications covering "design, testing, evaluation, and delivery." The problems it targets include the lack of unified interfaces and the low efficiency of integrating hands into finished robots.

Where the joint standard emphasizes unifying test methods and evaluation items, the description of the hand standard extends to "delivery" and shows awareness of integration into finished robots. Hands are generally fitted by the finished-robot maker in the final stage of assembly, so whether interfaces are standardized would affect the effort involved in procurement and assembly. That said, the information I could access does not specify which mechanical or electrical interfaces are defined.

## Capability Grades (L0 to L5) Are a Separate Issue from Component Standards

According to humanoidapac.ai, SJ/T 12355 defines capability grades from L0 to L5. These grades describe a robot's capabilities; they are not a certification for use in any particular workplace. Pebblous also argues, in its headline, that MIIT has made the grade definitions hard to find in public materials. I have also been unable to confirm the criteria for L0 to L5.

At this point, there is no information on how the joint and hand standards relate to the capability grades. Whether component test results feed into the grading of finished robots, or whether the two are independent systems, remains a point to confirm later.

## Between "Recommended Standard" and "Procurement Tool"

A TrendForce document dated December 3, 2026 describes these standards as recommended (non-mandatory) for now. It also says the standards could help OEMs (finished-robot makers) compare suppliers and scale up production, while noting that alignment with international standards remains an issue for overseas expansion.

It may seem contradictory for something that is not mandatory to be usable in procurement. One plausible route to reconciling the two is for finished-robot makers to cite the standard in their own purchase specifications or incoming inspections, making it a de facto common language. This is my own inference, though, and the information I found does not show how far such a move has actually progressed. About two weeks after publication, the path to adoption is still unclear.

## Implications for Japan (Inference)

None of the sources I reviewed directly address the impact on Japan. The following is my inference from the confirmed facts.

**Component makers (reducers, motors, sensors, and so on).** If Chinese OEMs begin requesting test reports that reference the SJ/T standards, Japanese companies selling joints or hands into China may need to map their own test data to the standard's items. In that case, the first task would likely be not to run new tests from scratch, but to analyze the differences between the conditions of existing data and the standard's test conditions.

**Manufacturers deploying humanoids.** A common testing language could help when comparing integrated joints from multiple vendors. However, because the standard is recommended, buyers will need to verify individually whether a vendor claims compliance and for which items.

**Exports.** TrendForce's point that alignment with international standards remains an issue suggests that companies targeting both Chinese and Western buyers may need to meet two sets of specifications. How heavy that burden is will depend on the content of the standards.

**Investment perspective.** One can hypothesize that once test methods are defined, suppliers with accredited testing capabilities will gain an advantage. However, the sources I reviewed do not discuss this, so it remains a hypothesis that needs to be verified.

## Checklist for When You Obtain the Standard

Since I have not been able to review the full text, I believe the following points will be decisive in practice. These are not claims about what the standard says; they are a checklist for reading it.

1. Do the performance metrics include numerical requirements? If so, how are rated and peak values distinguished, and how are test conditions (load, temperature, operating pattern) defined?
2. How far do the interfaces extend across mechanical mounting, power, and communication?
3. Which standard covers performance testing for hands? (Where is the boundary between 12356 and 12357?)
4. Do the safety and EMC tests cite existing domestic or international standards, or do they use original methods?
5. Are there accreditation requirements for testing bodies? Are reports from in-house testing by manufacturers accepted?

Items 1 and 5 in particular will determine whether Japanese manufacturers can use their existing data as is or need additional testing.

## Limitations and Unverified Items

- I have not read the full text of the standards; this is based on the appendix summary and analysis articles.
- I have not been able to confirm numerical requirements for joints or hands, or the definitions of capability grades.
- The relationship between the "recommended" status and use in procurement is unclear.
- The standards were issued only recently, and I have not tracked their subsequent implementation or revisions.
- I have not checked how Japanese technology media have covered them.

## Summary

- Reports say China's MIIT issued five humanoid-related standards on November 16, 2026.
- SJ/T 12356 (integrated electric-drive joints) and SJ/T 12357 (dexterous hands) align interfaces, performance metrics, and test methods to create a foundation on which products can be compared and verified.
- Numerical requirements and the definitions of capability grades cannot be confirmed at this time.
- The standards are currently recommended, and it is uncertain whether their use in procurement will spread.
- The practical issue for Japanese component makers is whether they can map their own test data to the standards' test conditions. Reviewing the full text of the standards is the first step.

## Sources

- [China issues five humanoid robot standards for testing](https://humanoid.guide/china-issues-five-humanoid-robot-standards-covering-testing/)
- [China's MIIT Sets Humanoid Robot Standards but Keeps the Grade Definitions Out of View](https://blog.pebblous.ai/report/china-miit-humanoid-robot-standards-2026-11/en/)
- [MIIT Unveils 5 Humanoid Robot Industry Standards（36kr）](https://eu.36kr.com/en/p/4076568022537350)
- [China's MIIT Issues Five Humanoid Standards, Including an L0 to L5 Intelligence Scale](https://humanoidapac.ai/article-miit-humanoid-standards-2026-en.html)
- [Humanoid Robot Market Bulletin - Dec. 3, 2026（TrendForce）](https://www.trendforce.com/research/download/RP261203TF)
