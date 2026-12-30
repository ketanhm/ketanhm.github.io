---
layout: post
title: "Hosting a Free Website or Blog Using GitHub Pages"
date: 2023-12-20 12:20:26 -0700
categories: [Technology]
tags: []
description: "How to host a free website or blog on the github.io domain using GitHub Pages and Jekyll, with a simple publishing loop: edit locally, push, and go live."
toc: false
comments: false
canonical_url: https://clptr.com/hosting-a-free-website-or-blog-using-github-pages
image:
  path: https://ketanhm.github.io/images/blogsite_cover.png
  alt: "Hosting a free website or blog with GitHub Pages"
---

[GitHub Pages](https://docs.github.com/en/pages) gives users, organizations, and repositories free public websites, hosted on GitHub's [github.io](https://github.io) domain. It runs on Jekyll behind the scenes, which makes it a great way to host a Jekyll site at no cost.

[Jekyll](https://jekyllrb.com/) is a static site generator with built-in support for GitHub Pages and a simplified build process. It turns Markdown and HTML files into a complete static website, using the layouts you choose. It supports Markdown and Liquid, a templating language that loads dynamic content into your site.

Adding a Jekyll theme to your GitHub Pages site lets you customize the look and feel without touching the underlying generator.

The publishing loop itself is simple: edit the repo locally, push to GitHub, and GitHub renders the site with Jekyll on GitHub Pages.

![Workflow diagram showing code moving from a local repo to GitHub via git push, then built by Jekyll into a live site.](https://ketanhm.github.io/images/build_blog_flow.png){: w="2000" h="600" }

You can preview your changes locally and test the site before it ever goes live. From there, a GitHub Actions workflow — typically triggered by a push to the default branch — rebuilds and republishes the site automatically, so the only manual step is the push itself.

For another free tool you control yourself, see how to [run LLMs locally from the command line](/posts/Local-First-AI-CLI/).
