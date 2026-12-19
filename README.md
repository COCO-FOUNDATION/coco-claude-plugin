# Coco for Claude

Coco finds customers for small businesses and runs the work around them. From Claude you can ask Coco to find companies and people who could buy from you, write to them, catch drops in sales and ads, watch a competitor's page, answer customer email and run scheduled work. Inside Coco, sending email, publishing posts and spending money wait for the owner's approval, unless the owner allowed them ahead of time: an email sequence approved once, or Google Ads budget raises within two limits the owner sets. Starting work from Claude spends Coco credits right away, and removing a saved item or stopping a mission happens as soon as you ask Claude to.

This plugin adds one remote MCP server, `https://cocoagent.co/v1/mcp`. It runs no code on your computer.

## What works without signing in

- **List what Coco can do** (`get_coco_capabilities`): supported services and ready-made playbooks. No account data.
- **Find public tenders** (`find_coco_leads`): open public procurement notices that match a topic, with buyer, deadline and the original notice.

## What needs your Coco company

Sign in with your Coco account and choose one company you own or administer. Claude then asks Coco to read your workspace, sales and ad totals, missions, team email and social calendar, and to start or stop work. Coco asks you which permissions to grant. You can disconnect Coco in Claude at any time.

Starting work uses your Coco credits and the services you connected in Coco. Credits are a prepaid balance: the first month is free, plans after it cost $49 or $99 a month for 2,500 or 5,500 credits, and extra credits are bought by hand. When the credits run out, work stops; Coco never charges more on its own. What a tool returns becomes part of your Claude chat: for example a mission's reply, totals from a connected service, or the text of one team email thread you pick. Each result also links back to Coco.

## People Coco finds and writes to

**Where the details come from.** Coco reads public sources: companies' own websites, public posts and job ads, EU public tenders (TED), Hacker News, and public business records from a data provider named in our [privacy notice](https://cocoagent.co/privacy). The business records give a person's name, job title, company and public profile, up to 10 at a time, with no email address or phone number. A work email is looked up one person at a time, on that person's own company website. Coco does not guess addresses.

**Why we may hold them.** Coco and the company using it rely on legitimate interests (Article 6(1)(f) GDPR) to process business contact details, so that one business can write to another about its work. Coco doesn't look for private addresses or sensitive details about anyone.

**How to say no.** Each first email tells the person they can reply "no" and won't hear again. When someone asks not to be contacted, Coco records it for good and skips them in all later outreach from that company. Email sequences carry an unsubscribe link, and people who unsubscribed are skipped.

**How to be removed.** If Coco holds your details, write to lucabuch@cocoagent.co to have them deleted or to object to their use. You don't need a Coco account.

## Where your data goes

- Every request goes to Coco at `cocoagent.co`. Sign-in goes through Coco's account service at `clerk.cocoagent.co`.
- A public tender search sends your search topic to the EU's TED search service (`api.ted.europa.eu`). Keep names and private details out of search topics.
- Work you start in Coco can use the services you connected there, under the permissions you set in Coco.

Coco does not read your Claude chats, memory or files. It only sees what Claude sends in a tool call.

## Help

- Setup guide: https://cocoagent.co/connector
- Support: https://cocoagent.co/contact
- Privacy: https://cocoagent.co/privacy
- Terms: https://cocoagent.co/terms
