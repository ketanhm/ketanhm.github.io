---
layout: post
title: "Launching a Prepaid Card Program"
date: 2017-06-20 12:20:26 -0700
categories: [Technology]
tags: [bfsi, revenue growth]
description: "Prepaid cards are among the fastest-growing payment products. What it takes to launch a card program: partners, technology, compliance, and the user portal."
toc: false
comments: true
canonical_url: https://clptr.com/launching-a-prepaid-card-program
image:
  path: https://ketanhm.github.io/images/prepaid_cover.png
  alt: "Launching a Prepaid Card Program"
---

General Purpose Reloadable (GPR) prepaid cards serve many market segments, and demand for them comes from more directions than most people expect.

![Prepaid card growth drivers: convenience, youth, paper shift, digital, unbanked and underserved](https://ketanhm.github.io/images/card-growth_drivers.png){: w="2000" h="1480" }

Six distinct drivers feed prepaid's growth at once: convenience (gift, travel, virtual, and general-purpose use cases), youth cards (a first card for users too young for credit), the shift from paper (government disbursement, payroll, and gift programs moving off checks), digital platforms (mobile and virtual wallets built for the gig economy), and two groups that traditional banking misses, the unbanked and the underserved, reached with general-purpose accounts that don’t require a bank relationship. Prepaid is really several different growth stories wearing one product wrapper.

Prepaid cards let users pay bills, buy gas, and transfer money without taking on new debt. They also help users build money-management skills.

Many companies initially sell their prepaid cards through retailer partnerships or online. They are now expanding into [embedded finance](/posts/Fintech-unbundling-bundling/) / Banking-as-a-Service (BaaS) to meet the needs of gig economy platforms. Revenue is generated through monthly fees, interchange fees on gross dollar value (GDV) transacted, and other transaction-based fees — ATM, transfer, and overdraft fees.

Increasingly, non-financial companies are exploring card programs to enhance customer loyalty and create new revenue streams. Compared with [traditional banks](/posts/Fintech-Digital-Transformation/), acquiring customers is relatively frictionless: they can load cash at a retailer’s point of sale (POS) or sign up through digital channels.

## Launching a card product

### Program/product design

The process involves defining the structure, key features, customer benefits, target audience, and terms and conditions. It also includes selecting a card network (such as Mastercard or Visa) and designing the branding for both physical and virtual cards.

### Issuance and account management

Issuance involves creating and distributing a card to a customer, allowing them to pay for goods and services or earn loyalty points. This process includes BIN sponsorship, which enables organizations to process payments and offer cards without directly partnering with a card network. It also entails managing customers' accounts, securely storing their personal information, handling inquiries, and resolving disputes or chargebacks.

### Risk management and fraud prevention

A strong risk management and fraud prevention strategy protects both the card company and its customers from fraud, identity theft, and data breaches. It should include transaction monitoring that uses rules and machine learning to detect, flag, and, where needed, block suspicious activity. Security measures such as 3D Secure add another layer by requiring customers to complete two-step authentication.

### Compliance and regulation

Card programs must comply with important industry regulations, which help protect cardholders and maintain the integrity of the entire payments network. The main regulations are the Payment Card Industry Data Security Standard (PCI DSS), anti-money laundering (AML) requirements, and Know Your Customer (KYC) guidelines.

### Marketing and customer acquisition

Success depends on the acquisition of new customers. Data analytics — cardholder, transaction, and reconciliation data — helps you segment your audience, understand their needs, and target the right new customers.

### Customer retention, loyalty, and other added-value services

To retain cardholders and build long-term profitability, offer value-added services such as rewards, cashback, and bill pay.

### Reporting and analytics

Reporting and analytics let you assess the performance of the card program and make any necessary refinements. Track transaction volumes, customer acquisition costs, and churn rates, and analyze customer behavior and preferences along the way.

## Card Program Ecosystem

![Prepaid card program linked to issuing bank, issuer processor, card network and fulfillment](https://ketanhm.github.io/images/card_ecosystem.png){: w="1800" h="1280" }

No card program runs on a single company's infrastructure. At minimum, four partners sit around it: the issuing bank, whose charter is what actually makes the card a regulated financial product; the card network (Mastercard, Visa) that routes and settles transactions; the issuer processor, which runs the technology that authorizes transactions and manages accounts; and emboss/fulfillment, the vendor that physically produces and ships the plastic (or provisions the virtual card). Choosing and managing these four relationships is most of what "launching a program" actually means operationally.

## Technology Landscape

![Diagram illustrating the architecture and data flow of a card program, connecting customers, retailers, and payment networks.](https://ketanhm.github.io/images/card_technology.png){: w="2600" h="1300" }

Zoom into the technology layer and the ecosystem above turns into two connected systems. On one side, the card program platform exposes customer-facing apps, a partner gateway, and a retailer API on top of enterprise services and a shared database — this is where a customer's online activation, a partner's reload, or a retailer's new-card sale all land. On the other side, the processor and issuing bank handle card issuance and balance management, fed by the merchant-acquirer-payment-network rail on one input and the card program's own card-ordering, customer-detail, transaction, and balance data on the other. The two sides talk constantly; a balance check at a retail counter has to round-trip through both before the customer sees an answer.

## Features of Account Management Portal

![Card Account Management Portal Features](https://ketanhm.github.io/images/card_portal_features.png){: w="2600" h="940" }

The portal is where all of that infrastructure becomes something a cardholder actually touches, and it's larger than most teams initially scope: account access and sign-in, a full account summary with transaction history, self-service profile and card management, card controls (spending limits, merchant and transaction-type restrictions, auto-lock, lost-card reporting), payment management and scheduling, alerts and communications, and disclosure content that ranges from basic FAQs to credit score access and financial-wellbeing tools. Underbuilding this layer is the most common reason a technically sound card program still generates high-cost support calls.

Launching a prepaid program, in the end, is less about the card itself and more about assembling these three layers — the partner ecosystem, the technology stack connecting it, and the portal experience on top — so they hold together under real transaction volume from day one.
