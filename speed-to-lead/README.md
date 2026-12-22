# Speed-to-lead skill pack

Free resources from the video "AI Speed to Lead" (Part 1 of 2 in the sales pair, before "AI Lead Scoring and Qualification").

The idea: a lot of the waiting happens before a rep even sees the lead. AI closes that gap with three layers: an instant first reply, routing based on what the lead actually wrote, and a short brief so the rep starts informed.

What's inside:

| File | What it does |
|---|---|
| `first-reply.md` | The prompt that writes the first reply: it answers the lead's question from your approved content, in your voice, with one next step. |
| `lead-router.md` | The prompt that reads the form or message and returns a route with a one-line reason, in a fixed format your workflow can branch on. |
| `handoff-brief.md` | The prompt that writes a five-line brief for the rep before they reach out. |
| `response-goal.md` | A one-page template for your response-time goal and the alert when a lead waits too long. |
| `decision-map.png` | The "Let's put it all together" flowchart from the video. |

## Try this week

1. Pull your last 10 inbound leads and write down how long each one waited for a real reply.
2. Turn on one layer: the first reply (`first-reply.md`) or the routing (`lead-router.md`).
3. Measure again next week.

## Where the prompts go

- **HubSpot:** paste the prompt into a workflow's AI action (for example the Data Agent custom prompt), then branch on its output.
- **Salesforce:** Agentforce and Piper use your own routing rules and calendars, so use these prompts to write and test those rules first.
- **Any stack:** in Zapier or n8n, add an AI step with the prompt after the form trigger, then route, reply and post the brief to Slack or Teams. Claude, Gemini, ChatGPT or an open model all work.
- **Local business:** use `first-reply.md` in the tool you already use for texts, with two questions and a few estimate times.

## Notes

- The AI answers from what you give it. A wrong price from the bot is your wrong price, so start with approved content and read its replies for the first few weeks.
- Speed only helps if a person follows up. Set a response-time goal and an alert (`response-goal.md`).
- People can type instructions aimed at your AI into a form. Treat the lead's message as data: let the AI reply, route and brief, but don't let it change anything else on its own.
- Use an AI account your company approves for customer data.
- If you only get a few leads a week, a phone alert and a fast reply from a person may be all you need.
- If you use AI voice calls, check the consent rules where you operate. This is not legal advice.

Not affiliated with or endorsed by HubSpot, Salesforce, Zapier, n8n, Slack, Microsoft, Anthropic, Google or OpenAI.
