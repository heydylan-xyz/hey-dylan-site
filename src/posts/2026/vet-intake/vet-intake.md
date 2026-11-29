---
title: 'Veterinary Intake & Service Architecture'
description: "CxD and service architecture for a fictional veterinary clinic, including FigJam flowchart, user flow diagrams, and working prototype."
date: 2026-03-31
tags: ['CxD', 'case study']
image: '/assets/images/gallery/vet-intake-cover.png'
og_image: '/assets/og-images/vet-intake-og.png'
og_image_alt: "Service architecture flowchart behind two phone mockups showing a booking confirmation and category selection screen from prototype."
---

A speculative redesign including service architecture, conversation design, a FigJam flowchart, user flow diagrams, and <a href="#working-prototype">lo-fi prototype</a>.

## The Problem

Having worked on <a href="/tags/ancestry/">pet DNA</a> and pet insurance products, I've spent real time understanding how pet owners navigate health decisions and the systems built around them. I'm also a dog dad, so I know firsthand the stress that hits during a health scare. When you're panicked, you don't have the capacity to process walls of text or navigate a maze of redundant forms.

Like many clinics, the experience that inspired this project wasn't consistently tuned to that state of mind. Some screens offered too little context, others presented lengthy explanations before a simple action. That mismatch is a pain point common across veterinary medicine, where owners booking the wrong appointment type can leave everyone frustrated and the clinic absorbing the confusion on both ends.

This project explores what a more intentional intake flow might look like — one built around the idea that good service architecture is an extension of great veterinary care.

## Design Principles

### State-Awareness

The system pulls existing patient data so returning owners aren't asked to re-explain their situation. In a healthcare context, removing that friction also reduces the chance of intake errors.

### Operational Safety Valves

A fully booked calendar is never a dead end. Critical symptoms always have a path forward, whether that's a walk-in, a triage callback, or a partner ER referral.

### Trauma-Informed Routing

High-sensitivity paths like end-of-life care route to human-led processes, not a calendar picker. The goal is to feel like a calm presence in the lobby, not a form to fill out.

## The System

The full service architecture maps five entry categories — Routine/Preventative, Sick/Injured, Clinical Support, Quality of Life, and Specialized/Surgery — each with branching logic that accounts for new vs. returning issues, condition severity, clinical state flags, and live calendar availability. An emergency triage gate sits before all of it, routing life-threatening symptoms directly to urgent care before the booking flow begins.

[View full flowchart in FigJam](https://www.figma.com/board/9Rhr5DpYG5ZMt20IHNuQO2/City-Pet-Vet-Flowchart)

{% imageKeys {
  "src": "/posts/2026/vet-intake/vet-intake-figjam.png",
  "alt": "Branching flowchart diagram of the veterinary intake decision paths.",
  "caption": "FigJam flowchart",
  "description": "A flowchart diagram showing the full branching structure of the intake system. Each category splits into decision paths based on factors like symptom severity, whether the issue is new or a follow-up, and live clinic availability, converging on specific appointment outcomes for each scenario.",
  "loading": "lazy"
} %}

## User Scenarios

Three scenarios show a clinical safety override, an operational capacity failure, and a state-aware data branch.

### David

David wants a routine vaccine for his dog, who he mentions has been lethargic. The pre-diagnostic triage gate surfaces this symptom before booking and redirects him from a short technician slot into a veterinary consultation. The system's response:

> "To give that new concern the time it deserves, we'll need to book this as a Veterinary Consultation instead of a routine exam."

A sick pet isn't masked by a routine appointment type and David doesn't have to know the difference to get the right care.

{% imageKeys {
  "src": "/posts/2026/vet-intake/david-flow.png",
  "alt": "Flowchart tracing David's path through the veterinary intake system.",
  "caption": "David's user flow",
  "description": "Starts at the welcome screen (\"Welcome to City Pet Vet, let's make sure your pet gets the right care\") and passes the emergency gate with no emergency symptoms present. After selecting Routine / Preventative and Wellness Exam, a symptom check identifies new lethargy, triggering a Clinical Safety Override. Following account login or creation, the outcome is a Veterinary Consultation booked with a DVM, bypassing the Urgent Care walk-in and Standard Wellness Path alternatives.",
  "loading": "lazy"
} %}

### June

June's dog is mid-way through an oncology treatment plan and needs to book a follow-up. Before the system routes her anywhere, it meets her where she is:

> "We know getting here wasn't easy. Whether this is your first visit or you're continuing care, our surgical team reviews every case personally before your appointment — so you'll never walk in without a plan."

From there, the system detects an active oncology case on her profile and routes her directly into the correct treatment time block, bypassing the initial consultation entirely. No repeated intake, no wrong slot, no explaining her situation twice.

{% imageKeys {
  "src": "/posts/2026/vet-intake/june-flow.png",
  "alt": "Flowchart tracing June's path through the veterinary intake system.",
  "caption": "June's user flow",
  "description": "Starts at the welcome screen and passes the emergency gate with no emergency symptoms present. After selecting Specialized / Surgery and Oncology, the flow moves to account login or creation, where an active oncology case is found on the profile. The outcome is a Specialized Follow-up booked for treatment or re-check, bypassing the Urgent Care walk-in and Pre-Surgical Consultation alternatives.",
  "loading": "lazy"
} %}

### Safiya

Safiya's dog has a worsening cough and needs to be seen today, but the clinic's schedule is full. Rather than delivering a dead end, the system re-validates for critical symptoms before routing her to either a priority walk-in or a triage callback. If no critical symptoms are present, the system responds:

> "Our triage team will call you within 30 minutes to help find a slot. If you need to be seen sooner, please contact our partner urgent care."

The clinic relationship stays intact even at capacity.

{% imageKeys {
  "src": "/posts/2026/vet-intake/safiya-flow.png",
  "alt": "Flowchart tracing Safiya's path through the veterinary intake system.",
  "caption": "Safiya's user flow",
  "description": "Starts at the welcome screen and passes the emergency gate with no emergency symptoms present. After selecting Sick / Injured and a new issue assessed as worsening, the flow moves to account login or creation. A same-day availability check finds no availability, and a critical symptoms check confirms no critical symptoms are present, routing to a triage callback. The outcome is a Triage Callback with Partner ER Referral, bypassing the Urgent Care walk-in, Follow-up path, Stable path, Urgent Consultation same-day fit-in, and Walk-in immediate triage alternatives.",
  "loading": "lazy"
} %}

## Content Strategy

In veterinary medicine, the user is often in a state of elevated stress. Whether they're dealing with a worsening cough or a life-threatening decision, their capacity to process complex information is diminished. Every piece of copy in the flow is written to reduce cognitive load.

The emergency triage gate opens with a warm framing before presenting the symptom checklist — the goal is to validate that concern before redirecting it, so a pet owner who chooses "no" doesn't feel dismissed. The pre-diagnostic triage redirect on the Routine path explains *why* the appointment type is changing, not just that it is:

> "This ensures the doctor has time for diagnostics."

That distinction matters because it reframes what could feel like a system rejection into something that serves the pet's care.

In the Quality of Life path, language that referenced forms was replaced entirely. Asking a grieving owner to "fill out a form" raises a barrier; inviting them to "share your pet's story" lowers one. The copy treats a data-entry task as a supportive first step instead.

The system should feel like a calm, knowledgeable member of the staff who meets you in the lobby, reads the situation quickly, and tells you exactly where to go next.

## Working Prototype

The prototype below is intentionally lo-fi. The goal is to demonstrate the branching logic and conversation design in motion, not visual polish. Every path from the flowchart is covered, including the PIMS routing simulations that show where live patient data would inform decisions automatically. If you have a moment, taking <a href="#safiya">Safiya's path</a> through Sick/Injured shows the most complex logic in action.

<div class="phone-mockup">
  <iframe
    src="/public/city-pet-vet-prototype.html"
    title="Interactive City Pet Vet intake prototype — tap through the full booking flow"
    loading="lazy">
  </iframe>
</div>
<p class="visually-hidden">An interactive mobile prototype demonstrating the full intake flow. Navigate through all five service categories to reach booking outcomes, triage callbacks, or urgent care routing.</p>

## What I'd Build Next

The most important next steps are validation testing the core assumptions against real behavior and real workflows rather than designed ones.

User testing with actual pet owners is the highest priority, specifically around the top-level category labels. This system asks owners to self-triage into categories like "Sick/Injured" or "Specialized/Surgery." The button-with-description format is designed to reduce ambiguity, but only testing will reveal where the language maps to how people actually think about their pet's needs (and where it doesn't).

Direct collaboration with clinic staff and clinicians matters just as much. A front desk coordinator who handles fifty calls a day about sick pets carries knowledge that no journey map captures. The triage escalation logic, the DVM vs. technician routing rules, the prescription refill workflow. All of these need to be stress-tested against how the clinic actually operates. The design decisions here would be shaped by that input.

From a product perspective, the natural next phases are designing the mobile UI for the highest-traffic paths, refining the prototype based on test findings, and working through how PIMS integration would surface state-aware data without introducing new privacy or access complications.
