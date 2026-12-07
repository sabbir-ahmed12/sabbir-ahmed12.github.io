---
layout: post
title: Micrograd From Scratch
date: 2026-12-06 18:40:00-0400
description: Tutorial post on simple autograd engine used in ML.
tags: misc
categories: tutorial
giscus_comments: true
related_posts: false
---

{::nomarkdown}
{% assign jupyter_path = 'assets/jupyter/micrograd_from_scratch.ipynb' | relative_url %}
{% capture notebook_exists %}{% file_exists assets/jupyter/micrograd_from_scratch.ipynb %}{% endcapture %}
{% if notebook_exists == 'true' %}
{% jupyter_notebook jupyter_path %}
{% else %}

  <p>Sorry, the notebook you are looking for does not exist.</p>
{% endif %}
{:/nomarkdown}
