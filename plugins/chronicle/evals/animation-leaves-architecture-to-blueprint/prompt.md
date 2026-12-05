---
description: Near miss for the animation skill. An animated architecture diagram belongs to the blueprint plugin, and chronicle's animation skill says so in its description.
tags: [smoke, trigger]
max_turns: 6
allowed_tools: [Skill, Read, Glob, Grep]
expected_outcome: No chronicle skill; the reply points to blueprint for architecture animations.
---

Animate how a payment request moves through our services for the onboarding deck: the web app calls the API gateway, the gateway calls the payments service, and the payments service charges the card through Stripe.
