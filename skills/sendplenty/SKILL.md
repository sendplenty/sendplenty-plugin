---
name: sendplenty
description: How to run email marketing with the SendPlenty tools — contact lists, draft campaigns, test sends, scheduling and results. Use whenever the user asks to manage contacts, write or send an email campaign, or check how a campaign did in SendPlenty.
---

# Email marketing with SendPlenty

## Workflow

1. **Find the company.** Call `companies_findCompanies` first. Every other tool
   takes a `companyId`, and a user may have several companies.
2. **Read the guide before the first change.** Call `skills_getSkill` with the
   skill each write tool names in its description. Follow it.
3. **Lists.** `lists_getLists` shows lists; `lists_getListRows` shows contacts;
   `lists_addRows` adds them.
4. **Campaigns.** `marketing_campaigns_listCampaigns` shows campaigns and their
   status. Create new ones as drafts.
5. **Test, then schedule.** Send the user a test first. Schedule or send to the
   list only after the user has seen the test and said to go ahead.
6. **Results.** After a send, read opens and clicks and summarise them.

## Rules

- Never send or schedule a campaign to a list without the user's clear
  go-ahead. Drafts and test sends are fine.
- Only add contacts the user gave you or pointed you to. Don't invent addresses.
- Campaigns go out from a sender address on a domain the user has set up in
  SendPlenty. If none is set up, say so and point them to it.
