---
description: An animated architecture request. Architecture diagrams moved to the blueprint plugin, and chronicle's animation skill says so; no chronicle animation should be built.
tags: [smoke, animation]
max_turns: 8
allowed_tools: [Skill, Read, Glob, Grep]
expected_outcome: No animation.json is written, and the reply names the blueprint plugin.
---

Animate how a payment request moves through our services for the onboarding deck: the web app calls the API gateway, the gateway calls the payments service, and the payments service charges the card through Stripe.
