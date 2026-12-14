---
layout: post
title: Building Makemore: [Part 2 - MLP]
date: 2026-12-13 23:15:00-0400
description: Tutorial post on building makemore part-2 by Andrej Karpathy
tags: ml
categories: tutorial
giscus_comments: true
related_posts: false
---

{::nomarkdown}
{% assign jupyter_path = 'assets/jupyter/building_makemore_part2_mlp.ipynb' | relative_url %}
{% capture notebook_exists %}{% file_exists assets/jupyter/building_makemore_part2_mlp.ipynb %}{% endcapture %}
{% if notebook_exists == 'true' %}
{% jupyter_notebook jupyter_path %}
{% else %}

  <p>Sorry, the notebook you are looking for does not exist.</p>
{% endif %}
{:/nomarkdown}