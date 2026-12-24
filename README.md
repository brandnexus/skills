# Free AI skills and resources for marketing and sales

Free skill packs, prompts and templates that go with Pedro Laboy's YouTube videos on AI in business.

| Pack | Video | What's inside |
|---|---|---|
| [speed-to-lead](speed-to-lead/) | AI Speed to Lead | First-reply prompt, lead router, rep brief, response-time goal template and the decision map |
| [lead-scoring](lead-scoring/) | AI Lead Scoring and Qualification | Rubric template, scoring prompt, monthly check and the decision map |
| [follow-up-emails](follow-up-emails/) | AI Sales Follow-Up Emails with Claude, ChatGPT or HubSpot | Prompt, voice sample sheet, four checks, call versions, a skill to upload and the decision map |
| [sales-roleplay](sales-roleplay/) | AI Sales Roleplay | Buyer card, five ready buyers, pushover test, one-fix prompt, manager page, a skill to upload and the decision map |
| [shopping-agents](shopping-agents/) | Your Next Customer Is an AI Agent | Decision map and the monthly agent shelf check with a log template |
| [ai-crm-decision-pack](ai-crm-decision-pack/) | AI CRM: keep it, switch or build your own | 20-deal check, scorecard, field rules, build brief with security checklist, pre-move checklist and the decision map |
| [competitor-watch](competitor-watch/) | How to Track Competitors with a ChatGPT Dot | Copyable brief, page list, limits and rules, report template, who-needs-to-know sheet and the decision map |
| [ai-sdr-buyers-pack](ai-sdr-buyers-pack/) | AI SDR Buyer's Guide | Readiness check, ten-account test, contract questions, cost worksheet, pilot scorecard and the decision map |
| [support-agent-starter-pack](support-agent-starter-pack/) | How to Choose an AI Customer Service Agent | Sorting sheet, handoff rules, summary template, seven-day check, vendor questions, draft instructions and the decision map |
| [marketing-stack](plugins/marketing-stack/) | The Claude marketing stack | Five Claude skills for HubSpot, Canva, Meta and Salesforce (details below) |

# Marketing stack skills for Claude

Free skills for marketing teams that use Claude with HubSpot, Canva, Meta and Salesforce. They go with the YouTube video on the Claude marketing stack: skills, connectors, actions and plugins.

## What's inside

| Skill | What it does | Connectors it uses |
|---|---|---|
| **brand-voice** | Builds a one-page brand voice guide from your material, then checks drafts against it | Google Drive, Notion or Slack (optional) |
| **webinar-follow-up** | Drafts attendee and no-show emails plus a replay landing page, left as drafts | HubSpot |
| **campaign-to-canva** | Goal and audience to brief, calendar, copy and editable Canva designs | Canva, plus HubSpot or Salesforce (optional) |
| **meta-ad-refresh** | Finds tired ads, writes new variations, sets up new ads paused | Meta Ads, Canva (optional) |
| **salesforce-campaign** | Audience rules to segment, personalized content and calendar, for review | Salesforce |

Every skill leaves its work as a draft or paused. A person reviews, sends, publishes or switches things on.

## Install

**Option 1: add this repo as a marketplace (Claude desktop app)**
1. Open **Plugins** in the sidebar (older layouts: **Customize**, then **Plugins**).
2. Choose **Add**, then **Add marketplace**, then **Add from a repository**.
3. Enter `brandnexus/skills` and click **Sync**.
4. Install **Marketing Stack**.

**Option 2: upload the zip**
Download `marketing-stack.zip` from the Releases page. In Claude, open **Plugins**, choose **Add**, then **Upload plugin**, and pick the file.

**Option 3: Claude Code**
`/plugin marketplace add brandnexus/skills`, then `/plugin install marketing-stack@marketing-stack-skills`.

Team and Enterprise admins can also add this repo or the zip under **Organization settings > Library > Plugins** (older layouts: Plugins & skills) to share it with the team.

## Setup checklist for a team

1. **Install Anthropic's Marketing plugin** from Claude's plugin directory. These skills work alongside it.
2. **Build your brand voice first.** Run the brand-voice skill, then have your brand lead approve the guide. Every other skill uses it.
3. **Connect only the tools you use.** Search for HubSpot, Canva and Salesforce on Claude's Plugins page. Meta's official Ads MCP server is added as a custom connector.
4. **Use the right account.** Connect each tool with an account that only has the access the job needs, not an admin login.
5. **Turn on approvals.** On each connector's Permissions tab in Claude, set every tool that writes, sends or publishes to **Always ask**. Needs approval is skipped in Auto mode; Always ask isn't. On Team and Enterprise plans, owners control this for the organization.
6. **Run one job end to end** and compare it with how your team does it today.
7. **Share it.** When it works, your admin shares the plugin with your team.
8. **Agencies:** set up each client separately, with that client's brand guide and accounts only.

## Two cautions
- Claude reads outside content (web pages, emails, competitors' ads). Someone can hide instructions in that content, which is another reason to keep approvals on.
- Connectors get updated often. Check what each one can do before you turn it on, and switch off tools you don't need.

## What you need
- Plugins work on Claude's plans; Cowork and sharing across an organization depend on your plan (Team or Enterprise for organization sharing).
- HubSpot: landing pages need Marketing Hub Pro or Enterprise.
- Salesforce: Salesforce in Claude needs Claude Team or Enterprise and a Salesforce license; an admin turns it on.
- Canva: Brand Template features need an eligible Canva plan, and some actions use Canva AI credits.
- Meta: Meta's Ads MCP server is rolling out gradually, so not every ad account has every tool yet.

## License
MIT. Use it, change it, share it. Not affiliated with or endorsed by Anthropic, HubSpot, Canva, Meta or Salesforce.
