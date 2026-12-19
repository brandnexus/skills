---
name: salesforce-campaign
description: Plan a Salesforce campaign end to end, from defining the audience, to building the segment, writing personalized versions of the message for review, and placing it on the marketing calendar. Use when someone wants to plan a campaign, segment or personalized content using Salesforce data. Works alongside Salesforce's own marketing skills for Claude.
---

# Salesforce campaign: audience and content

A planning layer that keeps the segment, the content and the calendar in one conversation. If the person has Salesforce's own marketing skills for Claude installed, use those for the Salesforce actions and use this skill for structure and review.

## Before you start
- Check that the Salesforce connector is available. An admin has to turn it on. If it isn't available, say so, offer to plan on paper, and suggest they ask their Salesforce admin.
- Claude works inside the person's Salesforce permissions, so it can only see and do what they can.
- Find the brand voice guide (brand-voice skill).
- Ask for: the campaign goal, who it's for (in plain words), timing, channels, and anything off-limits.

## Steps

### 1. Turn the audience into criteria
Translate the plain description into clear rules, for example: "customers whose contracts end next quarter, split by industry" becomes contract end date within next quarter, account status active, grouped by industry. Show the rules and confirm them before building anything.

### 2. Build the segment
Build it with the Salesforce tools available. Report the size of each group. If a group is too small to be worth its own message, suggest merging it.

### 3. Personalize the message
For each group: one subject line or headline, a short body and a call to action, in the brand voice. Change only what genuinely differs for that group (their industry, their renewal date, their use of the product). Keep the core offer the same.

### 4. Calendar
Add the campaign to the marketing calendar (or give a table if that isn't available): dates, channel, group, asset, owner.

### 5. Review, not launch
Leave everything for review. Don't activate journeys, send emails or change records beyond what the person approved. End with a checklist: segment rules, group sizes, content per group, dates, and who approves.

## Guardrails
- Don't use sensitive personal data for targeting unless the person confirms it's allowed and appropriate.
- Don't invent customer facts, numbers or quotes.
