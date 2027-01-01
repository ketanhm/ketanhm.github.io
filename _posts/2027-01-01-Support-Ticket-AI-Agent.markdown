---
layout: post
title: "A Support Ticket AI Agent Built on a Local LLM"
date: 2027-01-01 08:00:00 -0800
categories: [Technology]
tags: [cost optimization, revenue growth]
description: "How an AI agent on a local LLM sorts support tickets into 11 queues at 97.9% intent accuracy, and passes the ones it isn't sure about to a person."
toc: true
comments: true
canonical_url: https://clptr.com/support-ticket-ai-agent-local-llm
image:
  path: https://ketanhm.github.io/images/support-ticket-routing-cover.png
  alt: "A Support Ticket AI Agent Built on a Local LLM"
---

Before anyone can answer a support ticket, someone has to decide who should. I built an AI agent that makes that decision with a small [language model](/posts/Gen-AI-FM/), running entirely on one Windows laptop. Nothing is sent to a hosted model provider.

The agent reads each ticket, picks one of 27 intents, scores how sure it is, and sends the ticket to one of 11 work queues. When it isn't sure, a person decides. On 818 held-out test tickets:

- **97.9% got the right intent**, and 99.4% mapped to the right queue.
- **91.6% routed automatically** at a 0.90 confidence threshold, with 99.2% intent accuracy.
- **8.4% went to a person**, including 11 of the 17 tickets the model got wrong.

This is a working prototype, not a production system. What it still lacks is covered below.

## How it works

Tickets arrive as a CSV upload or as a single webhook call. Both use the same Langflow flow, which asks Llama 3.2, running in Ollama on the same machine, for one intent per ticket.

![Support ticket routing architecture: CSV and webhook tickets go to a local Llama 3.2 classifier, then to a work queue or to human review.](https://ketanhm.github.io/images/ticket-routing-architecture.png){: w="1600" h="1150" }

*Figure 1. Two entry points, one local classifier, and a review queue for anything uncertain.*

## The setup

- **Machine:** Windows 11 laptop, 32 GB of RAM, NVIDIA RTX 4060 Laptop GPU with 8 GB of video memory.
- **Orchestration:** Langflow Desktop 1.14.1 with five custom Python components.
- **Model:** Llama 3.2 on Ollama, temperature 0. New to Ollama? Start with [running LLMs locally from the command line](/posts/Local-First-AI-CLI/), then [add a free chat interface](/posts/Local-First-AI-GUI/).

**The setting that made it fit was the context window.** Langflow asks Ollama for the model's full context, which is 131,072 tokens for Llama 3.2 and far too much for an 8 GB GPU. A copy of the model fixed at 8,192 tokens cut memory use from about 18 GB to about 3 GB. The prompt is roughly 4,800 tokens, so it still fits comfortably.

**One custom classifier replaced a loop.** The first version used Langflow's stock Loop, Parser and Prompt nodes. It worked, but it gave no confidence score and handled one ticket at a time. A single component that calls Ollama directly fixed both.

![Langflow canvas for the ticket router: ticket source, webhook, Ollama intent classifier, CSV writer, and queue publisher.](https://ketanhm.github.io/images/langflow-ticket-routing-canvas.png){: w="1600" h="1010" }

*Figure 2. The flow in Langflow Desktop. Entry points are on the left, outputs on the right.*

## The prompt did the heavy lifting

The model and its settings never changed. The prompt did, and wrong answers fell from 12.6 to 2.1 per 100 tickets. The final version has three parts that matter:

- **27 intents**, each with a one-line definition.
- **About eight tie-breaker rules** for intents the model confused. For invoices the verb decides: "get" means get_invoice, "check" means check_invoice.
- **205 labeled examples**, about seven per intent plus extras for the hard pairs.

Small local models learn a label set far better from examples than from definitions alone. The cost is speed, because the model reads the whole prompt for every ticket. None of the examples came from the development or test tickets.

![Bar chart: wrong intents per 100 tickets fall from 12.6 with definitions only to 3.9 with examples and rules, and 2.1 in the final prompt.](https://ketanhm.github.io/images/prompt-accuracy-chart.png){: w="1600" h="690" }

*Figure 3. Prompt versions on the same test file. Examples and rules were added together, so their separate effects were not measured.*

## Knowing when to ask a person

The classifier multiplies the probabilities of the tokens in the model's answer to get a confidence score. "I want to cancel the order I placed yesterday" scored 0.999. "hmm so about that thing, whatever" scored 0.62.

Anything below 0.90, or any label not on the list, goes to a NEEDS_REVIEW queue. I picked 0.90 on development data, then checked it on the test file.

![Chart of confidence thresholds: 0.80 catches 8 of 17 wrong answers, 0.90 catches 11 and 0.95 catches 13.](https://ketanhm.github.io/images/confidence-threshold-chart.png){: w="1600" h="800" }

*Figure 4. What each threshold catches, and what it costs in human reviews.*

Going from 0.90 to 0.95 catches two more errors but sends 42 more tickets to people. The right threshold depends on how many reviews your team can absorb.

## At full size

A run of 7,357 unlabeled tickets took 19.2 minutes with no failed classifications, and 9.4% went to review. With no labels, accuracy on that run is unmeasured. The data comes from the [Bitext customer-support dataset](https://huggingface.co/datasets/bitext/Bitext-customer-support-llm-chatbot-training-dataset).

## What broke along the way

- **An invisible character.** Excel-style CSVs start with a byte-order mark. It became part of the first column name, so the model saw blank messages and the first accuracy score was 3.1%. Stripping it fixed the problem.
- **Windows ran out of sockets.** Long runs opened a new connection per ticket until calls failed. Chunks, pauses and retries solved it.
- **Webhooks return no result.** Langflow only replies that the task has started, so results leave through the queue publisher.

## Where it falls short

- **Messy tickets.** The dataset is short, template-like and English-only. Expect lower accuracy and more reviews on real tickets.
- **Multi-issue tickets.** A ticket that raises two issues is forced into one intent.
- **Crashes.** Tickets in flight are lost if Langflow or Ollama restarts.
- **Real queues.** The queue publisher has only run against a local test listener, never a real queue service.
- **Production controls.** There is no monitoring, personal-data handling or audit trail.

## The path to production

1. **Prove it on real tickets.** Label a few hundred of your own, score the flow on them, and reset the threshold from the result.
2. **Make it reliable.** Run it as a service behind a durable queue, with retries, ticket IDs and a dead-letter queue. If the model is down, send tickets to review. Rerun the labeled test on every prompt change, the kind of automated gate I cover in [Fast Agents, Slow Process](/posts/Vendor-Neutral-AI-SDLC/).
3. **Make it safe.** Sign webhook requests, strip personal data before it reaches the model, log every decision, and audit a sample each week. My post on [data foundations for AI](/posts/Data-Foundation/) covers the governance side.

## The takeaway

An AI agent built on a small local model can sort support tickets well on hardware you may already own. The accuracy gain came from a better prompt, not a different model, and a confidence score with a human fallback caught most of the mistakes that remained.
