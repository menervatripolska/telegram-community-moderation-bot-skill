---
name: telegram-community-moderation-bot
description: Design Telegram group and community moderation bots with join request handling, anti-spam, rules, warnings, roles, admin tools, captcha/onboarding, message filters, link controls, reputation, and moderation logs. Use for communities, paid groups, course chats, event chats, and brand groups.
---

# Telegram Community Moderation Bot

## Purpose

Use this skill to make Telegram communities safer and easier to run without over-moderating real members.

## Moderation Flows

- Join request screening.
- Welcome and rules acceptance.
- Anti-spam and link filtering.
- Flood control and repeated message detection.
- Warning, mute, kick, ban, appeal.
- Role-based admin actions.
- Paid/member-only access when relevant.
- Moderation logs and audit trail.

## Output

Use:

`risk | trigger | bot action | admin override | user message | log event | appeal path`

## Rules

- Keep moderation explainable.
- Avoid collecting unnecessary personal data.
- Use Telegram admin permissions only as needed.
- Do not automate irreversible bans without review unless the rule is clear.
- Route payments/membership to `$telegram-payments-stars-bot`.
