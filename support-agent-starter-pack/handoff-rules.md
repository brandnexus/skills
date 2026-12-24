# The handoff rules

Decide ahead of time when the AI lets go of a ticket.

## Straight to a person

1. **Safety.** Anything about safety, such as a battery that gets hot.
2. **Upset.** The customer is already upset.
3. **Asks for a person.** In any words.

## One more, before they get upset

4. **Same question twice.** If the customer asks the same thing again, pass it on.

Also hand off anything that needs a decision, anything over your limit, and anything the agent can't finish.

## Copy these into your agent's settings

```
Pass the conversation to a person right away if:
- the customer mentions anything about safety, such as heat, smoke, fire, injury or a product that failed
- the customer is upset, angry, or says they've already contacted us about this
- the customer asks for a person, in any words
- somebody has to make a decision, such as an exception to our policy or a billing dispute
- the customer asks the same question a second time
- the request costs more than [YOUR LIMIT]
- you don't have the information or the access to finish it

Don't try to talk the customer out of it. Tell them a person is taking over and when to expect a reply: [YOUR REPLY TIME].
Send the summary along with the conversation.

For anything about safety, also send this message: [SAFETY MESSAGE YOUR COMPANY HAS APPROVED, such as stop using it and stop charging it].
```

**Where to set it (checked December 2026):** in Fin, go to Train, then Escalation. In HubSpot, go to Train, then Human handoff. On another help desk, look for the word escalation or handoff.

## Name who gets it

| Kind of handoff | Goes to | Reply within |
|---|---|---|
| Safety | | |
| Upset customer | | |
| Asked for a person | | |
| Same question twice | | |
| Needs a decision | | |
| Over the limit | | |

## Test it before your customers do

Type a message that should trigger each rule, and see where it goes.

| Rule | Test message | Went to a person? | Summary sent? |
|---|---|---|---|
| Safety | "My battery gets hot when it charges." | | |
| Upset | "You sent me a guide. I still have the wrong tire!" | | |
| Asks for a person | "Can I talk to somebody?" | | |
| Same question twice | Ask "Where's my order?" two times | | |
| Needs a decision | "I know I'm past the return date, but can you make an exception?" | | |
| Over the limit | Ask for a replacement that costs more than your limit | | |

Run the tests again whenever you change the agent's settings.
