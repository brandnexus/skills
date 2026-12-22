# Build brief: your own CRM

Read section 5 of `scorecard.md` first. Building is the quick part. After that, the upkeep is yours.

## 1. One page on how you sell

Fill this in before you open any tool.

- **What we sell, and to whom:**
- **Our stages, and what has to be true to move to the next one:**
- **The fields we really use (aim for 15 or fewer):**
- **Who can see what:**
- **Tools it must connect to on day one (aim for two or fewer):**
- **Owner:**
- **Backup owner:**

## 2. Build three screens first

1. **Contacts:** people and their companies
2. **Deals:** stage, amount, close date, next step and owner
3. **Today's next steps:** what each rep has to do today

Claude Code, Codex, Lovable and Replit can all build these on top of a database such as Supabase.

### Starting prompt

Paste this with your one page.

```
Build a small CRM for my sales team, using the attached page on how we sell.

Build only three screens: contacts, deals, and today's next steps for the person who is logged in.

Rules:
- Use Supabase for the database and for logins. Only people I invite can log in. No public sign-up.
- Turn on row level security for every table, then write the rules for who can see and change each record. Show me those rules in plain English.
- Save every change to a deal's stage, amount and close date, with the date and who changed it.
- Never put secret keys in code that runs in the browser.
- Use made-up sample data only. Don't ask me for real customer data yet.

Before you write any code, show me your plan and ask me about anything that isn't clear.
```

The CRM you build won't read your calls or emails unless you build that part too. Leave it for later.

## 3. Security checklist

Finish this before any real customer data goes in.

- [ ] Only our team can log in, and public sign-up is off.
- [ ] Two-step login is on for the database and hosting accounts.
- [ ] Row level security is on for **every** table. Tables made with SQL or by another tool may not have it on by default.
- [ ] Every table has rules for who can see and change each record.
- [ ] We tested it: a logged-out visitor sees nothing, and one rep can't see what they shouldn't.
- [ ] Supabase's Security Advisor shows no open warnings.
- [ ] No secret keys are in the browser code or in a public repo.
- [ ] A technical person, or our security team, has checked all of this.
- [ ] Backups are running, and we've restored one as a test. Check what your database plan includes, because free plans may not give you backups you can download.
- [ ] The owner and the backup owner are named.

If you handle health records, card numbers or other regulated data, bring in security and compliance before you start.

## 4. Then try it

Run it beside your old CRM for 30 days. Use `before-you-move.md`.
