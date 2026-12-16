---
publish: true
created: 2026-12-16T07:25:45.374Z
modified: 2026-12-16T08:33:31.935Z
---



_Handover overview of Agent design work. Jira project: SC :: Agent (A11). Last updated 2026-12-16._

## Key contacts
- **Catalin Barbuceanu** – Staff PM, reporter of most tickets below
- **Teja Kotha** – dev contact for Agent UI / repo
- **Andrea Mcintyre**, **Carlos Bonilla** – devs picking up Letter/Paragraph Audit
- **Kevin Gowsell**, **Pierce Freshwater** – PS, input on Shopify
- **Neeraj Singh** – owner of Shopify V2 initiative

## In progress 

### Shopify redesign
- prototype in progress, designs mostly ready; follow-up with PS (Kevin, Pierce) planned, then it gets queued for development (Catalin, 9 Dec)
- Jira: [A11-3086 Shopify Redesign](https://emplifi.atlassian.net/browse/A11-3086) – Groomed, no dev assignee yet. Related initiative: [A11-3087 Shopify V2 Redesign](https://emplifi.atlassian.net/browse/A11-3087) (Product Backlog, "moving off of Make")
- prototype: https://paytronix-agent.vercel.app/ (open a case and play around)

### Letter/Paragraph audit
- prototype in progress (mockups only, no working logic)
- Jira: [A11-3009 Letter / Paragraph Audit](https://emplifi.atlassian.net/browse/A11-3009) – Groomed, assignee Carlos Bonilla
- gitlab
- prototype: https://paytronix-agent.vercel.app/#/admin-setup/letter-paragraph-audit

### Fuel in Agent
- mockup prototype with fuel chat,  https://paytronix-agent.vercel.app/ 
- probably standalone AI, need to sync open
- Jira: epic [A11-3026 BRING FUEL AI INTO AGENT](https://emplifi.atlassian.net/browse/A11-3026) (Discuss in Grooming); [A11-3027](https://emplifi.atlassian.net/browse/A11-3027) investigates reusing the Suite Fuel front-end in Agent (Xin Wilson, Ready for QA)


### Agent UI redesign
- goal: simple styles (CSS) updates for next release
- Agent is being rewritten into React and should use soul! need to check and prepare
- on us, directly on repo
- contact: Teja Kotha
- [Jira](https://emplifi.atlassian.net/browse/A11-3025?atlOrigin=eyJpIjoiMGYxNzhhNzY3MTc5NDk0N2E4NGRjOTcxYWU3M2MzNDMiLCJwIjoiaiJ9) – A11-3025 Investigate CSS changes to make Agent more in line with Suite. Groomed, assigned to design, no comments, not updated since 4 Nov.

	


## Figma links
- it's a mess, just using as some assets for prototypes
- [Agent in Suite](https://www.figma.com/design/8dov05QsmE9PtSjFcrzyTC/Agent-in-Suite?node-id=0-1&t=mQd6xTta3g3OfK6I-1)
- [Agent v12 release](https://www.figma.com/design/m73aeR2pc86NGI2ms33l5G/Agent--v12-release-updates?node-id=0-1&t=G3dD9tXE3E8UPpmJ-1)
	- some olders sources + sidekic
