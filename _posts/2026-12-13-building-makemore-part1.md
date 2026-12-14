---
layout: post
title: The Spelled-out Intro to Language Modeling: [Part 1 - Building Makemore]
date: 2026-12-13 23:09:00-0400
description: Tutorial post on building makemore part-1 by Andrej Karpathy
tags: ml
categories: tutorial
giscus_comments: true
related_posts: false
---

{::nomarkdown}
{% assign jupyter_path = 'assets/jupyter/intro_to_language_modeling.ipynb' | relative_url %}
{% capture notebook_exists %}{% file_exists assets/jupyter/intro_to_language_modeling.ipynb %}{% endcapture %}
{% if notebook_exists == 'true' %}
{% jupyter_notebook jupyter_path %}
{% else %}

  <p>Sorry, the notebook you are looking for does not exist.</p>
{% endif %}
{:/nomarkdown}