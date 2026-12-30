---
layout: post
title: "Your Own AI, On Your Own Machine: Local LLMs with a Free GUI"
date: 2024-12-25 12:20:26 -0700
categories: [Technology]
tags: [revenue growth, cost optimization]
description: "How to run a local, 100% offline ChatGPT alternative with a free browser-based GUI, using Open WebUI and Ollama for chat, coding help, and file analysis."
toc: false
comments: true
canonical_url: https://clptr.com/your-own-ai-on-your-own-machine-local-llms-with-a-free-gui
image:
  path: https://ketanhm.github.io/images/local-llm-gui-hero.png
  alt: "Your Own AI, On Your Own Machine: Local LLMs with a Free GUI"
---

The [previous post](/posts/Local-First-AI-CLI/) ran LLMs locally from the command line. This one puts the same models behind a full ChatGPT-style interface, using Open WebUI on Windows. Everything stays local, with no subscription.

## What is Open WebUI?

Open WebUI is an extensible, feature-rich, self-hosted AI platform designed to run entirely offline. It supports multiple LLM runners, including Ollama and OpenAI-compatible APIs, and has a built-in [retrieval-augmented generation (RAG)](/posts/Gen-AI-FM/) engine, so it is a capable AI deployment platform on its own. If your computer has an Nvidia GPU, Open WebUI takes advantage of CUDA acceleration automatically. On Windows, it's installed through a Docker image — Docker keeps the application's dependencies isolated from the host system, so it runs the same way regardless of your particular Windows configuration or installed libraries.

Setup instructions are at [Open WebUI](https://openwebui.com/).

## Examples Using the Open WebUI Interface

**Sentiment analysis.** Rather than returning a single positive/negative score, the model reads a customer review — here, a restaurant visit where the drink order came out wrong but the food and staff were praised — and breaks the sentiment down into positive, negative, and mixed/neutral components, each with the specific detail behind it.

![Screenshot of the OpenAI GPT 4 interface in Open WebUI showcasing suggested prompts and chat features.](https://ketanhm.github.io/images/openwebui.gif){: w="1920" h="1080" }

**Text classification with a file upload.** Open WebUI accepts file uploads directly in the chat. Here a text file (llm.txt) is attached and the model is asked to classify its content into News, Opinion, or Review — the same document-grounded task RAG pipelines are built for, done here with nothing more than a file attach button.

![Screenshot of an Ollama local LLM chat interface showing text classification query and response.](https://ketanhm.github.io/images/webui_classify.webp){: w="1400" h="358" }

**Calling external APIs.** Piping a curl request straight into the model lets it explain the response instead of you reading raw JSON — here it's a GET request against Coinbase's currency list, and the model summarizes what's in it: the fields returned, a few example currencies, and the total count.

`curl -X GET "https://api.coinbase.com/v2/currencies" | "Analyze the following API data and summarize key insights."`

![Local LLM explaining the Coinbase currency API response in Open WebUI](https://ketanhm.github.io/images/apicall.png){: w="2398" h="1260" }

Ask a follow-up and it will scaffold working code around the same call — here, a Python snippet using requests to hit the endpoint, check the response status, and parse the JSON.

![Local LLM generating Python code to call an API endpoint](https://ketanhm.github.io/images/api2.png){: w="1282" h="481" }

## Coding Assistant

Enterprises are seeing real productivity gains from LLMs in the coding workflow itself, not just in chat. [Continue](https://www.continue.dev/) is a local-first AI coding assistant that runs inside VS Code or a JetBrains IDE, built on the same local models, and it adds:

- **Chat** to understand and iterate on code from the sidebar
- **Autocomplete** for inline code suggestions as you type
- **Edit** to modify code without leaving your current file
- **Actions** for shortcuts to common tasks

**Example: scaffolding a blog site.** At the Continue prompt in VS Code, typing "Using HTML, CSS and JavaScript suggest setting up a blog" produces a full project structure — an index.html, styles.css, script.js, and a posts/ folder — generated and explained inline in the editor, with no code ever leaving the machine.

![Local LLM generating a blog site project structure in VS Code](https://ketanhm.github.io/images/codegen.png){: w="2642" h="1485" }

None of this needs a subscription or a remote API key. A Docker container, a browser tab, and an editor extension give you a ChatGPT-style chat, sentiment analysis, API exploration, and a coding assistant, all running on your own machine.
