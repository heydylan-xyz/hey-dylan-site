---
title: Resume
permalink: /resume/index.html
description: 'Senior Content Designer & Content Strategist | Information Architecture, UX Writing & Cognitive Accessibility.'
layout: page
---

Download Dylan's resume as a <a href="/public/dylan-austin-resume.pdf" download aria-label="Portable Document Format (.pdf) — Dylan's resume">Portable Document Format (.pdf)</a>, as a <a href="/public/dylan-austin-resume.docx" download aria-label="Word Document (.docx) — Dylan's resume">Word Document (.docx)</a>, or as an <a href="/public/dylan-austin-resume.odt" download aria-label="OpenDocument Text (.odt) — Dylan's resume">OpenDocument Text (.odt)</a>

Connect with him on <a href="https://www.linkedin.com/in/heydylan/">LinkedIn</a>.

<!-- loop docs -->
{% set itemList = collections.orderedDocs %}
{% set headingLevel = "h2" %}
{% include 'partials/details.njk' %}

{% css "local" %}
  {% include "css/custom-card.css" %}
{% endcss %}
