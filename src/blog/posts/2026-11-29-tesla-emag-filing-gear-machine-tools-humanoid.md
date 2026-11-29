---
title: "Reading Tesla's EMAG Asset Filing (B5-132/26): The Machine Tool Layer That Cuts Humanoid Joint Gears"
date: 2026-11-29
description: "Using Tesla's filing with Germany's competition authority to acquire assets of gear and grinding machine maker EMAG, this piece sorts out the overlooked machine tool layer that makes humanoid joint gears, separating claims by confidence level."
translation: /ja/blog/tesla-emag-filing-gear-machine-tools-humanoid/
templateEngineOverride: md
---

## Introduction

Coverage of humanoid robots tends to focus on the robots themselves, or on individual components such as hands, actuators, and batteries. But mass-producing those components requires the equipment that makes them. This post looks at that equipment layer, specifically the machine tools that cut gears.

On November 23, 2026, Tesla filed with Germany's Federal Cartel Office (the antitrust regulator) to acquire assets of the EMAG Group, a gear and grinding machine maker based near Stuttgart. Most of the coverage ties this filing to Tesla's humanoid robot, Optimus, and cites gear machining inside its joints as the reason.

Rather than treating this as a simple news item, this post examines it from the standpoint of machine tools and component supply. Note, however, that the details of the filing come from secondary reporting. I have not checked the Cartel Office's public register directly. Please read with that in mind.

## What Was Filed

According to reports, Tesla submitted the filing for the acquisition of EMAG Group assets on November 23, 2026. The case number is B5-132/26. The filing reportedly became public on November 27.

The notice states that the assets include equipment for precision metal parts. The examples cited are electrochemical machining (shaping metal by dissolving it electrochemically) and laser machining equipment. On the other hand, the price and the specific EMAG business to be transferred do not appear to be disclosed.

The key point is that it is not yet confirmed whether this is a deal solely about gear machines. The scope of the notice is broader than gear machining, and from the outside it is impossible to tell how much weight hobbing and grinding carry.

Local media report that about 220 employees would be transferred. Another report, citing the local paper Stuttgarter Nachrichten, gives the same figure. However, this number does not come from the filing documents themselves.

Also, according to a report citing Reuters, Tesla acquired assets and about 300 employees from German equipment maker Manz in 2025. The pattern suggests a continuing effort to bring manufacturing equipment in-house. That said, I cannot confirm from the available material whether the purposes and contents of the two deals are similar.

## What Gear Machines EMAG Makes

On a robotics explainer page, EMAG says it builds equipment for three types of gear components used in robot actuators: flexsplines, wave generators, and planetary gears.

A bit of background: in a harmonic drive (strain wave gearing), a thin cup-shaped gear (the flexspline) is deformed by an elliptical cam (the wave generator) while meshing with a fixed external gear. This delivers a large reduction ratio in a small space, but it also makes the dimensional accuracy requirements for each part demanding. A planetary gear has several gears orbiting a central gear, and it is common in reducers and drivetrains.

According to EMAG's page, machining is divided as follows:

- Planetary gears: hobbing (cutting the tooth profile), carburizing and quenching (surface hardening heat treatment), and finishing in the hardened state. The page lists the "K 160" for hobbing, and the "G 160," "G 250 HS," and "G 375 H" for precision grinding in the hardened state.
- Wave generators: the "VLC 350 GT," which is said to machine the part in a single setup (single workpiece clamping).

"Hobbing" is a method in which a rotating cutting tool called a hob gradually generates the tooth form. It is the basic gear-cutting process, but improving precision requires precise control to synchronize the rotation of the tool and the workpiece, and management of machine rigidity and thermal displacement.

## What Makes Joint Gears Difficult

Humanoid joints must be made smaller while also delivering higher torque. As a result, gears face a combination of demands:

**Small module.** The module is an index of tooth size; the smaller the value, the finer the teeth. Compact reducers require gears with small modules to be made with high precision.

**Accuracy grade.** Gear accuracy is defined in grades by standards such as ISO, and the smaller the number, the higher the precision. For example, MHI Machine Tool announced hobbing and shaping machines for small-module reduction gears in 2020. The company says it raised gear accuracy from roughly ISO 7 to ISO 5, and gives a pitch error (deviation in tooth spacing) of 1 micrometer.

**Relationship to heat treatment.** Gears undergo heat treatment such as carburizing and quenching to gain strength. Heat treatment generally causes slight distortion in shape, so a finish grinding step is added after hardening to correct it. EMAG's listing of "finishing in the hardened state" for the planetary gear process fits this sequence. In other words, the precision and rigidity of the grinding machine affect final quality, not just hobbing.

**Load and service life.** Joints endure repeated shocks and off-center loads. Insufficient tooth-flank accuracy can lead to noise, wear, and increased backlash (play between teeth).

## The Problem Tesla Is Reported to Face

According to reports, at Tesla's Q3 earnings call, Mr. Musk said that manufacturing custom gears was a concern for both reliability and scale. Reports also say that at the October 21 call, an engineer said that "bespoke gears" were still under development for high-load conditions. I have not been able to confirm from this research whether the two statements were made on the same call.

How to read these two remarks technically is my own interpretation. One reading is that the challenge lies not only in gear design, but in whether that design can be mass-produced with stable quality. Tesla may be able to make a small number of custom gears as prototypes, but in mass production variation in machining accuracy becomes the issue. In that case, the capability of the gear-making equipment, setup practices, and process-to-process control could all become bottlenecks. However, the statements only establish that gears are a concern. They do not show whether design or mass production is the main cause.

Tesla's own gear readiness has not been made public either. Some reports relay Mr. Musk's statement that initial production has started on Optimus's high-volume line at Fremont, but there is not enough material to verify that progress from the outside.

## What EMAG's Equipment Setup Suggests

This section includes speculation. The planetary gear process EMAG lists is a continuous flow of hobbing, heat treatment, and grinding in the hardened state. Gear quality is determined not by a single machine but by the whole chain of these processes. If Tesla is trying to secure gear-machining capability, the aim may be less about any single machine and more about the know-how and people who handle this process as a whole. The report that about 220 employees would be included in the transfer is consistent with that view.

However, the notice also covers electrochemical and laser machining equipment. Since uses beyond gears could be the main focus, the view above remains a hypothesis.

## Points to Weigh by Confidence Level

To evaluate this case, the following points need to be kept separate:

- **Link to Optimus:** Many outlets report a connection, but neither Tesla nor EMAG has reportedly given an official explanation. One report points out that the filing does not specify which assets would be bought.
- **Scope:** The notice includes equipment beyond gear machines, and the share of gear machining is unknown.
- **Share price:** Reports say Tesla's stock rose about 5% on the day of the filing. However, some observers argue that the rise is hard to attribute to the filing, since the terms have not been disclosed.
- **Headcount:** The figure of 220 is based on local reporting, not the filing documents.
- **Review timing:** The decision is reportedly expected around December 23. The Cartel Office is generally said to issue a first-phase decision within one month of a complete notification.

What can be said at this point is limited to this: a filing has been made, and reports suggest it may aim to secure equipment related to gear machining. The business content and price remain unconfirmed.

## What It Means for Japan

### For machine tool makers

This case shows that gear cutting and grinding capability can become a strategic asset for robot makers. It is a move by a robot company to secure processing capability, not just the parts themselves.

Japan also has companies that build gear hobbing machines for small-module reduction gears. The MHI Machine Tool mentioned earlier says it adopted a direct-drive spindle (a method in which a motor turns the main spindle directly). In its technical paper, the company says that demand for reducers in robot joints is driving the need for such machines.

As for Nidec Machine Tool, the comparison site PrephysicalAI introduces the GE15FR Plus, a direct-drive hobbing machine, as suited to small-module reduction gears. However, I could not confirm this on the company's official website.

I could not confirm from this research whether Japanese machine tool makers are actually receiving more orders related to humanoids. It cannot be stated as a confirmed growth driver.

### For reducer makers

Placed alongside the price competition among Chinese reducer makers that this blog has covered, and Schaeffler's entry into actuators, this case raises a different question. If robot makers bring gear machining in-house, could the volume available to external reducer and gear suppliers be affected?

However, the material available here does not tell us whether this will actually happen. Nor is it clear at this stage whether the filing will be approved.

### For investors

This case is a procedural record with a regulator, not a completed transaction. With terms undisclosed, there is limited material for valuing the company. The following points are worth checking:

- The review outcome and the scope of the businesses to be transferred
- The share of gear machines within the deal
- Public information on the progress of Tesla's gear mass production
- Published information on orders and capital spending at Japanese machine tool and reducer makers

## What to Watch

I see three focal points.

The first is the review outcome. A decision is reportedly expected around December 23, but that is based on press reports. The official schedule will need to be confirmed in the register.

The second is what the transfer actually includes. Whether the deal centers on gear machines or on electrochemical and laser machining equipment would change the meaning of this case considerably.

The third is how Tesla's gear machining develops. Whether the mass-production challenge for custom gears can be solved with equipment, or whether design and process control are the bigger issues, can only be judged from future public information.

## Summary

- On November 23, 2026, Tesla filed with Germany's antitrust authority to acquire assets of the EMAG Group. The case number is reportedly B5-132/26.
- Reports link the filing to Optimus and joint gears, but there has been no official confirmation from either Tesla or EMAG.
- EMAG offers machining equipment for flexsplines, wave generators, and planetary gears used in robot actuators.
- High-precision machining of small-module gears depends on a chain of processes: hobbing and grinding in the hardened state.
- Japan has companies such as MHI Machine Tool that build gear hobbing machines for small-module gears, but no humanoid-related orders have been confirmed.
- Terms and scope have not been disclosed, so there is limited material for investment evaluation.

## Sources

- [Tesla Files to Acquire EMAG Machine-Tool Assets in Germany - Gadget Review](https://www.gadgetreview.com/tesla-files-to-acquire-emag-machine-tool-assets-in-germany)
- [Tesla Files to Buy German Machine Maker EMAG's Assets to Build Optimus Robots - 24/7 Wall St.](https://247wallst.com/investing/2026/11/28/tesla-files-to-buy-german-machine-maker-emags-assets-to-build-optimus-robots/)
- [Tesla Moves to Buy EMAG Assets as Optimus Production Ramps - Tesla North](https://teslanorth.com/2026/11/27/tesla-emag-acquisition-germany-optimus/)
- [Tesla Files to Buy EMAG Assets in Germany as Optimus Scales - FourWeekMBA](https://fourweekmba.com/ai-tesla-files-to-buy-emag-assets-in-germany-as-optimus-scales/)
- [Tesla files to buy parts of EMAG, the German firm whose machines cut humanoid-robot gears - The Inference](https://theinference.org/article/tesla-files-to-buy-parts-of-emag-the-german-firm-whose-machines-cut-humanoid-robot-gears)
- [Tesla Files to Acquire German Machine-Tool Maker EMAG to Scale Optimus Production - Finexus](https://api.finexus.net/api/news/events/68463b49-a900-4045-8e32-51e7d80d968b/html)
- [Tesla Files to Buy Assets of German Gear-Machine Maker EMAG to Feed Its Optimus Robots - QUE.com](https://que.com/tesla-files-to-buy-assets-of-german-gear-machine-maker-emag-to-feed-its-optimus-robots-as-uber-locks-up-87-of-delivery-hero-with-its-e41-50-cash-still-a-year-away-and-i-squared-revives-talks-for-stro/)
- [Precision Manufacturing in Robotics - EMAG](https://www.emag.com/industries-solutions/workpieces/robotics/)
- [MHI Machine Tool Develops "FR Series" of Machines to Manufacture Gears for Robots - MHI press release](https://www.mhi.com/news/200804.html)
- [Development of High-precision Gear Hobbing Machine for Small-module Gears Used for Precision Reduction Gears - MHI technical paper](https://www.mhi.com/technology/review/abstract-57-3-30)
- [PrephysicalAI — All about East Asian robot parts for physical AI](https://prephysicalai.com/)
