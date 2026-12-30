---
layout: post
title: "Information Technology in Manufacturing"
date: 2014-05-10 12:20:26 -0700
categories: [Technology]
tags: [hitech-manufacturing, revenue growth, cost optimization]
description: "How information technology supports manufacturing end to end, from R&D and the supply chain to sales and service, and how IT and OT meet in the Purdue model."
toc: false
comments: true
canonical_url: https://clptr.com/information-technology-in-manufacturing
image:
  path: https://ketanhm.github.io/images/manufacturing_photo_cover.png
  alt: "Information Technology in Manufacturing"
---

Manufacturing touches more of the economy than any single sector label suggests. Of the eleven Global Industry Classification Standard (GICS) sectors — ordered by market cap: Information Technology, Health Care, Financials, Consumer Discretionary, Communication Services, Industrials, Consumer Staples, Energy, Utilities, Real Estate, and Materials — four of them (Consumer Discretionary, Industrials, Consumer Staples, and Materials) are built around manufacturing at their core.

Inside that footprint, IT plays a role at every stage of production: automating processes and machines, managing the supply chain, running quality control, analyzing data, and coordinating maintenance and repair. On the customer-facing side, IT is also what lets a manufacturer differentiate through sales and service instead of competing on the product alone.

Manufacturing itself splits along two independent axes: process vs. discrete (continuous flow, like chemicals or food, versus individually countable units, like cars or electronics) and durables vs. consumables — also called consumer packaged goods, or CPG (a refrigerator versus a bottle of shampoo). Those distinctions shape almost everything downstream: how a plant is automated, how demand is forecast, and how the product actually reaches a customer.

That last part runs through three overlapping selling models:

- Business to Business (B2B)
- Business to Consumer (B2C)
- Direct to Consumer (D2C)

![Diagram illustrating B2B, B2C, and D2C supply chain models from suppliers to manufacturers, intermediaries, and consumers.](https://ketanhm.github.io/images/value_chain.png){: w="2200" h="1000" }

Raw materials flow in from suppliers, and finished product flows out through dealers, distributors, retailers, and brokers before it reaches a consumer — that whole span, supplier through intermediary, is B2B. B2C is the intermediary-to-consumer leg. D2C is the arrow that skips the middle entirely, the manufacturer selling straight to the consumer — the model most disrupted (and most enabled) by [e-commerce](/posts/Ecommerce-Data/), since it collapses a multi-party chain into one relationship IT actually has to support end to end.

Running that chain profitably comes down to three persistent challenges: how much to manufacture, which is fundamentally a demand-visibility problem — guess wrong and you're either out of stock or sitting on inventory; just-in-time delivery, which requires coordinating supply chains and distribution globally, not locally; and staying differentiated, competing simultaneously on innovation and low cost against everyone else trying to do the same thing.

## Representative IT Systems in Manufacturing

![Enterprise architecture diagram showing executive leadership, supply chain, R&D, manufacturing, marketing, sales, and IT](https://ketanhm.github.io/images/manufacturing_it_stack.png){: w="2600" h="1400" }

Laid out in full, that IT footprint looks like this. At the top, an executive leadership layer runs on vision, mission, and metrics — dashboards and analytics feeding a decision-support system that's only as good as what's underneath it. That "underneath" is six functional pillars, each with its own systems: Supply Chain (supplier management, procurement, materials, receiving and shipping, production planning, inventory), R&D ([new product introduction](/posts/PES/), product lifecycle management), Manufacturing (ERP, MES/CPM, supervisory control), Marketing (web, campaigns, social), Sales (order capture, trade promotion, key account and territory management, channel management, e-commerce, field sales), and Service (contact center, customer portal and community, warranty management, field service, returns). A shared Finance and HR layer runs underneath all six — AP/AR, GL, cash management, forex, HCM, payroll, time keeping. And beneath everything sits the Information Technology foundation itself: infrastructure, asset and workplace tech, ops management, the PMO and VMO, the help desk, agile development, and quality engineering. Nothing above that foundation runs without it.

A core part of that Manufacturing pillar is Operational Technology (OT) — any hardware or software that directly monitors or controls industrial equipment, assets, processes, and events. Robots, industrial control systems (ICS), SCADA systems, programmable logic controllers (PLCs), and CNC machines are all OT.

IT and OT have historically lived in separate worlds — different technology stacks, protocols, standards, governance models, even different organizational units — which is exactly why OT has traditionally been secured and controlled so differently from the IT network sitting right next to it.

The Purdue Enterprise Reference Architecture (PERA) — also known as the Purdue model, or ISA-95 — is the shared reference for how those two worlds integrate, organized into five levels:

- Level 0 — The physical process. The production process itself.
- Level 1 — Intelligent devices. Sensors, analyzers, actuators, and the instrumentation that senses and manipulates the physical process.
- Level 2 — Control systems. Real-time control software supervising and monitoring the process — DCS, human-machine interfaces (HMI), SCADA.
- Level 3 — Manufacturing operations systems. Batch management, MES/MOMS, lab, maintenance, and plant-performance systems, data historians — running on a timeframe of shifts, hours, minutes, seconds.
- Level 4 — Business logistics systems. ERP, primarily — setting the plant's production schedule, material use, shipping, and inventory levels, on a timeframe of months, weeks, days, shifts.

![Process control hierarchy diagram showing planning, scheduling, optimization, and ERP pyramid levels for industrial](https://ketanhm.github.io/images/isa95_model.png){: w="2500" h="1220" }

Laid out as a flow instead of a list, those levels form a loop, not a hierarchy: Planning hands Scheduling a production target and gets back the amount actually produced; Scheduling hands Recipe batch sizes and start times and gets back progress and equipment availability; Recipe sets constraints for Optimization and gets back yield and quality parameters; and so on, down to the Process itself, which takes raw materials and returns products. Every level down is a target; every level up is a measurement of reality. Mapped onto the pyramid, that whole loop compresses into three bands: ERP at Level 4, MES/CPM production control at Level 3, and the controls, sensors, and PLCs of Levels 0–2 underneath — the same five levels from the list above, just organized by how fast each one has to react.

Get that loop working, and IT stops being something layered on top of manufacturing. It becomes the thing that closes the loop, turning a demand forecast into a control-system setpoint on the floor.
