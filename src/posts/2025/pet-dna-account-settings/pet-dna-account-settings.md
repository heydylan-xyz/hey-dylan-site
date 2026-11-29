---
title: 'Account Settings Redesign'
description: "Redesigning a fragmented settings experience for Ancestry's Know Your Pet DNA users."
date: 2025-11-01
tags: ['UX design', 'Ancestry','case study']
image: '/assets/images/gallery/ancestry-account-settings-cover.png'
og_image: '/assets/og-images/ancestry-account-settings-og.png'
og_image_alt: "Desktop and mobile redesign of pet DNA Account Settings interface."
alt: "Desktop and mobile UI mockups of the redesigned account settings page, showcasing a unified layout for Know Your Pet DNA by Ancestry."
credit: Ancestry / Know Your Pet DNA
gallery:
  - image: "/posts/2025/pet-dna-account-settings/account-settings-mob-1.png"
    alt: "Mobile Pet DNA settings screen with display name, SMS updates, and marketing toggles."
    caption: "Pet DNA settings"
    description: "Mobile view of the Pet DNA settings section under Account settings, displaying an editable Display name (Jane_Doe), an SMS updates toggle switched On alongside an editable US phone number, a Marketing opt-in toggle switched Off with legal authorization and message/data rate disclaimer text, and the Measurement system heading below."
  - image: "/posts/2025/pet-dna-account-settings/account-settings-mob-2.png"
    alt: "Mobile account profile screen with measurement system toggle and Ancestry account details."
    caption: "Surfaced Ancestry account data"
    description: "Mobile view showing the Measurement system segmented control set to Metric over Imperial (US), followed by the Ancestry settings section. Helper copy explains that these settings are managed through the main Ancestry account alongside an Edit Ancestry settings button and read-only fields surfacing Your name, Email, and Ancestry username."
  - image: "/posts/2025/pet-dna-account-settings/account-settings-mob-3.png"
    alt: "Mobile Manage Pets screen with search, filters, and pet profile management cards."
    caption: "Centralized pet management"
    description: "Mobile view of the Manage pets section featuring an Edit roles & permissions button, search bar, and Filters dropdown above individual pet cards. Winston (Owner) includes quick actions to Update Pet profile, Edit Roles & permissions, Download dog's data (.zip file), and Delete dog's data, while Luna (Friends & Family) displays profile, permission, and download controls."
---

## Overview

Know Your Pet DNA is a dog DNA testing platform by Ancestry. The Account Settings redesign was driven by the need to resolve a fragmented user experience before integrating a new role-based permissions system. Discovery revealed that the existing interface forced users between two separate systems, leading to high support volume and user confusion.

### My Role

As Content Designer, I led this UX design solo following a team transition. My responsibilities included competitive research, collaboration with Member Services, interface design in Figma, and establishing design system documentation.

## Exploration & Discovery

The primary friction point was a "Two Systems" problem: core account fields were hidden behind a redirect to Ancestry’s main site, leaving users unclear on why their information appeared non-editable on the Know Your Pet DNA platform. 

{% imageKeys {
  "src": "/posts/2025/pet-dna-account-settings/old-settings-dsk.png",
  "alt": "Legacy settings page with unclear toggles and a redirect button for core account fields.",
  "caption": "Legacy fragmented interface",
  "description": "Illustrates the 'Two Systems' problem on the legacy settings page, featuring unclear toggles and core account fields hidden behind a redirect button.",
  "loading": "lazy"
} %}

{% imageKeys {
  "src": "/posts/2025/pet-dna-account-settings/ancestry-site-settings.png",
  "alt": "External Ancestry account settings interface.",
  "caption": "External Ancestry settings",
  "description": "The external Ancestry settings interface, illustrating the visual and structural gap users experienced when managing inherited account details.",
  "loading": "lazy"
} %}

## Design Process

### Designing Within Technical Constraints

While technical constraints prevented making Ancestry-managed fields editable directly on the Pet DNA site, I restructured the page to surface this data for immediate context. This solution provided clarity for users and Member Services alike, ensuring that even when a redirect was necessary, the user understood exactly which account was connected and why.

### Clarifying Ambiguity

I replaced undefined toggles with explicit, descriptive labels and inline helper text. This was particularly critical for messaging controls, where users previously lacked context on what specific notifications they were opting into.

{% imageKeys {
  "src": "/posts/2025/pet-dna-account-settings/messages-settings.png",
  "alt": "Desktop and mobile views of the redesigned messaging settings section.",
  "caption": "Clarified messaging logic",
  "description": "Shows the redesigned messaging settings across desktop and mobile views, featuring explicit labels for community matches and per-pet notification controls.",
  "loading": "lazy"
} %}

### Safeguarding Destructive Actions

To prevent accidental data loss, I redesigned the deletion flow to introduce intentional friction. A two-step confirmation process uses high-contrast styling and explicit warnings to ensure users understand the permanent consequences of the action.

{% imageKeys {
  "src": "/posts/2025/pet-dna-account-settings/delete-test.png",
  "alt": "Multi-step destructive action flow for deleting pet data.",
  "caption": "Intentional friction in destructive flows",
  "description": "A multi-step destructive action flow for deleting pet data, using high-contrast red styling and escalating warnings about the permanence of the action.",
  "loading": "lazy"
} %}

## The Result

The final interface consolidates a scattered experience into a single, organized page. The design centers on pet management, providing immediate access to core functions like data downloads and role assignments that were previously obscured.

{% imageKeys {
  "src": "/posts/2025/pet-dna-account-settings/account-settings-laptop.png",
  "alt": "Laptop mockup of the final single-page pet account settings interface.",
  "caption": "The unified settings experience",
  "description": "Shows the final settings interface on a laptop mockup, highlighting the logical grouping of pet settings and management functions within a single-page view.",
  "loading": "lazy"
} %}

## Impact & Outcomes

Member Services confirmed the redesign would substantially reduce support burden by making account functions discoverable and self-explanatory. The design directly addressed common support triggers documented over two years, creating a unified interface built on validated user needs.

<style>
  .gallery {
    max-width: 80%;
    margin-left: auto;
    margin-right: auto;
  }
  .gallery button img {
    aspect-ratio: auto !important;
    object-fit: contain !important;
  }
</style>

{% include "partials/gallery.njk" %}
