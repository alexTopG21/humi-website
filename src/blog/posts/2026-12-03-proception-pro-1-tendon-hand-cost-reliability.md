---
title: "The Proception Pro-1 Costs $65,000, Half of It in the Hands: How to Read the Company's \"6x Thermal Margin and 2 Million Cycles\" Claims"
date: 2026-12-03
description: "This article breaks down the price structure of the Proception Pro-1 research dual-arm robot and the company's disclosed thermal margin and lifespan figures for its tendon-driven hands, along with the open questions about test conditions."
translation: /ja/blog/proception-pro-1-tendon-hand-cost-reliability/
templateEngineOverride: md
---

## Introduction

Coverage of humanoid and general-purpose robots tends to focus on footage of walking and object recognition. From a manufacturing or component-sourcing standpoint, however, there is a more concrete question: how much does a dexterous hand cost to build, and how long does it last?

This article looks at Pro-1, a research dual-arm robot that Proception, a U.S. startup, has begun shipping. Pro-1 uses hands shaped closely like human hands, driven by tendons, and press reports indicate that the hands account for a large share of the robot's total price. In a previous article, we examined tendon-driven hands from the perspective of "transmission loss." This time we take a different angle, focusing on the price structure of the product as shipped and on how to read the reliability figures the company has published: thermal margin, cycle life, and how it handles tendon stretch.

Note, however, that most of the numbers used in this article come from company announcements, or from press reports quoting those announcements. The bulk of that coverage also traces back to a single article from The Robot Report. We have not confirmed any independent test data. With that premise stated, this article sorts out what is claimed technically and what remains unverified.

Before using any product specifications or figures for comparison or procurement decisions, please check them against the manufacturer's official pages and technical documentation.

## Product Overview: Most of the Price Is in the Hands

According to The Robot Report, Pro-1 is offered at $65,000, and that price includes a pair of tendon-driven hands, the "ProHand Gen 2." The retail price of a single hand is reported as $50,000. By simple arithmetic, the two hands account for roughly 77% of the total price. The remaining roughly $15,000 appears to cover the arms, control systems, and everything else.

This price structure shows that the budget is concentrated in the hands, which provide the dexterity. In research applications, hand performance tends to be the main differentiator, so it is understandable that cost clusters there. However, the public information does not show what cost structure sits behind the $50,000 retail price, whether component costs, adjustment and calibration labor, or recovery of R&D spending. A high share of the price going to the hands is not the same as the hands themselves being expensive to produce.

Reports explain that tendon drive allows the motors to be housed in the forearm while the hand keeps a shape close to a human hand. The basic idea is that placing the drive source outside the hand reduces the number of parts that must fit inside it. The trade-off is that force is transmitted through tendons, which are elastic components, creating different challenges such as wear and stretch.

### Degrees of Freedom and Configuration

According to an article reproduced on wpnews, Pro-1 has 59 degrees of freedom (DoF, the number of independently movable joints): 20 in each hand, 7 in each arm. That totals 40 for the two hands, 14 for the two arms, and 54 overall. The information available to us does not indicate where the remaining 5 degrees of freedom are assigned. Another source gives the payload per arm as 5 kg.

Joint control reportedly runs on an onboard Jetson Orin, while policy inference (computing the learned motion policy) is offloaded to external compute. This splits the system so that joint control stays on the robot and heavy inference runs elsewhere. It is not clear whether this configuration would carry over to production units or factory deployments.

## The Difficulties of Tendon Drive: Stretch, Heat, and Lifespan

Tendon drive transmits motor rotation to the fingers through thin, wire-like tendons. Based on Proception's disclosures, the challenges can be grouped into three areas.

**The first is tendon stretch.** Tendons elongate with use, and the relationship between finger angle and actuation amount drifts over time. Proception says it addresses this with automatic calibration. However, the press reports do not explain the method. What is measured, how often, and on what model the correction is based are points that still need to be confirmed. Also, having automatic calibration is a separate matter from the replacement interval for the tendons or how much they wear.

**The second is heat.** The key metric here is thermal margin, meaning how much headroom exists below the temperature limit. Proception states that the thermal margin of the ProHand Gen 2 is six times that of the previous generation. However, the comparison model, test conditions (such as torque, duty cycle, and ambient temperature), and the definition of thermal margin (motor winding temperature or the hand's surface temperature, for example) are not disclosed. A figure of 6x only means something once those conditions are known.

**The third is lifespan.** The company says it ran the hands through 2 million cycles. Not disclosed are what a "cycle" refers to (a single grasp, or one back-and-forth finger movement), what level of load was applied, and what criterion defined failure. The number 2 million looks large, but in reliability engineering, a lifespan figure without test conditions and failure criteria is rarely useful for comparison.

### Cautions When Comparing Figures

When Japanese engineers compare hands from other companies or against their own specifications, they should avoid placing the published numbers side by side unless the following information is available:

- Test loads (torque, grip force, speed)
- Temperature conditions and ambient environment
- Duty cycle (continuous operation or intermittent motion)
- Failure criteria (loss of drive capability, torque degradation thresholds, visible damage)
- Sample size and how unit-to-unit variation was handled

The current press coverage does not confirm any of these. The "6x" and "2 million cycles" figures are therefore best read as the company's self-reported claims.

## Learning and Capability: Does the Value of a Hand Depend on Motion Data?

Pro-1 is marketed as a research robot. According to Data Phoenix, the ProHand Gen 2 Power, which the company sells separately, senses touch across the palm, fingers, and fingertips. This suggests Proception places weight on sensing, including touch, and not just on the mechanical performance of the hand.

As for learning results, the information aggregator Digest AI reports that a policy trained only on human demonstrations collected with the Proception Glove achieved an average success rate of 81.7% across three manipulation tasks. It is said to have used 250 episodes per object, with collection taking one to two hours each. However, the source does not make clear what the tasks were, or whether the evaluation was run on Pro-1 or on an earlier platform. This figure, too, originates from a company announcement.

Without knowing task difficulty, the strictness of success criteria, and the number of trials, 81.7% cannot be taken as a measure of the hand's capability itself. Digest AI also quotes Dr. Li in the same article to the effect that, even as hardware advances, autonomous manipulation remains a major challenge. With no public benchmarks for autonomous manipulation, the size of that challenge cannot be discussed quantitatively.

### Discrepancy in Hand Specifications

A humanoid.guide page lists the previous generation, ProHand 1.0, as having 22 degrees of freedom per hand, a grip force of 20 kg, and a weight of 0.58 kg. Meanwhile, reports describe the ProHand Gen 2, which is installed in Pro-1, as having 20 degrees of freedom per hand.

This could reflect a design change between generations, or one of the two listings could be wrong. We cannot determine which from current information. Degrees of freedom are a commonly used yardstick for hand dexterity, so when making actual comparisons, check the current product specifications on the company's official pages.

## Company Background and Unverified Items

Proception has been reported as a startup founded by former Tesla Optimus engineers. The Robot Report gives its headquarters as Mountain View, California. However, a job aggregator describes it as a company founded in 2024 with an office in Palo Alto. Because the location details conflict, they need to be verified.

Digest AI also reports that Proception settled its trade-secret lawsuit with Tesla in June 2026. This comes from a single information aggregator, so we do not treat it here as an established fact.

As noted above, most of the coverage is based on The Robot Report's article, so the sources are not independent of one another. The limited independent references we could confirm are a few pages, including Data Phoenix and humanoid.guide. This should be taken into account when weighing the overall body of reporting.

## Supply Chain: Who Makes the Hands?

According to The Robot Report, Proception sources the tendon material from a U.S. polymer supplier. It reportedly works with other suppliers for the motors, drive mechanisms, metal structures, and printed circuit boards (PCBs), but does not name them.

Since the tendon material comes from a U.S. polymer company, at least one component, the tendon itself, involves a non-Japanese supplier. Whether any Japanese companies are part of the other components cannot be determined from the sources.

## Implications for Japan

None of the sources include Japan-specific information, so everything below is my own inference.

### Suggestions for Component Makers

Japanese makers of motors, reduction gears, PCBs, and fine wire could potentially be among the "other suppliers" Proception mentions. However, the sources do not confirm this.

In tendon-driven hands, requirements for tendon stretch, wear, and heat are likely to influence component selection. Beyond motor and gearbox specifications, criteria such as thermal design, wear resistance, and long-term dimensional stability could become evaluation points. This is general reasoning, however, and Proception has not published which factors it prioritizes.

### Suggestions for Manufacturers

A hand priced at $50,000 suggests that hands of this type are not yet at a cost level that can be introduced directly onto factory production lines. Also, given that no standard benchmark for autonomous manipulation has been presented, it is reasonable to expect the near-term market to center on research institutions and data-collection uses, with factory adoption coming later.

For Japanese manufacturers, the practical question is less "what can a humanoid hand replace?" and more "which processes need what level of reliability and lifespan?" Answering that will require the test-condition information discussed above.

### Suggestions for Investors

Proception is a private company, so investors cannot buy into it directly on public markets. A related analysis piece (earningscalls.dev) argues that most major humanoid makers are private, and that public-market exposure comes through components such as magnets, joints, sensors, and wiring, rather than through finished robots.

This is a general argument as of August 2026, not a fact specific to Proception. If the argument holds, component suppliers rather than finished-robot makers would be the names to watch. However, because Proception's component suppliers have not been disclosed, no link from Pro-1 to any specific listed company can be drawn.

## Items for Engineers to Verify

Here are the items technical readers should check next:

1. The hand's degrees of freedom (the 20 vs. 22 discrepancy) and the structural differences between generations
2. The baseline model, definition, and test conditions behind the 6x thermal margin claim
3. The definition of a cycle, the load, and the failure criteria behind the 2 million cycle claim
4. The method and frequency of automatic tendon calibration, and the tendon replacement interval
5. The task details, number of trials, and the platform evaluated for the 81.7% success rate
6. The accuracy of the location and lawsuit references
7. The specific suppliers of the motors, drive mechanisms, and PCBs

Until these are confirmed, direct comparisons of Pro-1's figures with other companies' products or with in-house specifications should be avoided.

## Summary

- The Proception Pro-1 is priced at $65,000, of which the two hands are reported to account for $50,000, or about 77% of the price. The cost breakdown, however, is unknown.
- The challenges of tendon drive can be grouped into three areas: tendon stretch, heat, and lifespan. The company addresses each, but the details of its methods and conditions have not been published.
- The 6x thermal margin, 2 million cycles, and 81.7% success rate all come from company announcements, and their test conditions are unclear.
- There is a discrepancy in the hands' degrees of freedom between the previous generation and the current model.
- Most of the coverage relies on a single article, so the independence of the sources is limited.
- The implications for Japan remain inference. Because suppliers are undisclosed, the starting point is to understand the component procurement structure.

## Sources

- [Proception takes hands-first approach with Pro-1 robot (The Robot Report)](https://www.therobotreport.com/proception-takes-hands-first-approach-with-pro-1-robot/)
- [Proception takes hands-first approach with Pro-1 robot (wpnews)](https://wpnews.pro/news/proception-takes-hands-first-approach-with-pro-1-robot)
- [Proception, founded by ex-Tesla Optimus engineers, starts shipping a $65,000 two-armed robot for dexterous manipulation (AI Brief)](https://dailyaibrief.com/news/proception-pro-1-dexterous-manipulation-robot-VfyV5id9)
- [Proception unveils Pro-1 robot for two-handed research (Data Phoenix)](https://dataphoenix.info/news/proception-pro-one-research-robot-unveiling)
- [Proception launches Pro-1 research robot with dexterous hands for $65,000 (Digest AI)](https://digestai.news/story/proception-launches-pro-1-research-robot-with-dexterous-hands-for-65-0)
- [Proception AI ProHand 1.0 Specs & Price (humanoid.guide)](https://humanoid.guide/product/prohand-1-0/)
- [Proception Inc jobs (jobswithstartups)](https://jobswithstartups.com/startups/910515f9-c6d4-4a09-b92e-4123e2fcec0c)
- [Humanoid Robots Are a Supplier Story (earningscalls.dev)](https://earningscalls.dev/blog/humanoid-robots-are-a-supplier-story)
