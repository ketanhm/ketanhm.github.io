---
layout: post
title: "Tempo and Stability: Measuring Software Delivery"
date: 2018-03-05 12:20:26 -0700
categories: [Technology]
tags: [revenue growth]
description: "Tempo and stability explained: the four DORA metrics that measure software delivery performance, and why top teams score high on both speed and quality."
toc: false
comments: false
canonical_url: https://clptr.com/tempo-and-stability-how-to-measure-software-delivery-performance
image:
  path: https://ketanhm.github.io/images/tempo_stability_cover.png
  alt: "Tempo and Stability: How to Measure Software Delivery Performance"
---

Continuous delivery lets a software team ship high-quality software quickly and consistently. Those two qualities, speed and quality, are measured separately: tempo captures how fast changes move, and stability captures how good those changes are and how quickly the team recovers when one fails.

These metrics only mean something in context. They should be measured at the application or service level, and compared only against similar applications, industries, and user bases — a consumer mobile app and a mainframe batch job have no business being held to the same bar.

![DevOps metrics: deployment frequency, lead time, change failure rate and mean time to recovery](https://ketanhm.github.io/images/tempo_stability.png){: w="2200" h="1120" }

## The four DORA metrics

That gives four metrics, two per dimension. Tempo is deployment frequency (how often software or a change ships to production) and delivery lead time (how long it takes a code check-in to reach production). Stability is change failure rate (how often a production change causes an error) and mean time to recovery (how long it takes to repair a defect once one happens).

## Top performers don’t trade speed for stability

Here's the finding that matters most: top-performing organizations score high on all four metrics at once. Speed and stability aren't opposite ends of a dial you turn one way or the other — that tradeoff is what low performers experience, not what elite performers accept. Getting both at once is the real mark of a [mature delivery organization](/posts/Agility.mardown/).

## Start with smaller changes

Batch size is the biggest lever for getting there. Keeping the size of each change small helps on both dimensions at once — a smaller change ships faster, and when it does fail, it's far easier to isolate and recover from than a large one.

[DORA](https://www.dora.dev/) researches the capabilities that drive software delivery and operational performance. Their [quick-check survey](https://dora.dev/quickcheck/?v=2025) is a fast way to assess where your own organization stands on these four metrics and where to focus next.

Good reads on modern software delivery:

- Lean Enterprise: How High-Performance Organizations Innovate at Scale
- The DevOps Handbook: How to Create World-Class Agility, Reliability, & Security in Technology Organizations
- Accelerate: Building and Scaling High Performing Technology Organizations
- The Phoenix Project: A Novel About IT, DevOps, and Helping Your Business Win
- Continuous Delivery: Reliable Software Releases Through Build, Test, and Deployment Automation
