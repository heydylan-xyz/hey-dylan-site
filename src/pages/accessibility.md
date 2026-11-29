---
title: 'Accessibility Statement'
description: 'Commitment to digital accessibility and how to report accessibility issues.'
date: "Last Modified"
permalink: /accessibility/index.html
layout: page
---

I am committed to accessible design and continually try to improve the user experience for everyone.

## Conformance Status

_Eleventy Excellent_ aims to conform with [ WCAG 2.1 Level AA.](https://www.w3.org/WAI/standards-guidelines/wcag/)

## Testing

In addition to manual testing and tools like WebAIM WAVE, [pa11y-ci](https://github.com/pa11y/pa11y-ci) is used to run automated accessibility tests on every update to this site. This ensures that all design elements and site structures consistently meet **WCAG 2.1 AA** standards.

<a href="https://github.com/heydylan-xyz/hey-dylan-site/actions/workflows/accessibility-audit.yml">
  <img eleventy:ignore src="https://github.com/heydylan-xyz/hey-dylan-site/actions/workflows/accessibility-audit.yml/badge.svg" alt="Accessibility Audit Status" style="width: 500px;">
</a>

## Feedback

Please let me know if you encounter any accessibility barriers:

**Email**: {{ meta.creator.email }}

---

*Last updated: {{ page.date | formatDate('MMMM D, YYYY') }}*
