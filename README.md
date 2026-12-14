# Clockwork Outbound

Give Claude a client's website and it'll find companies that look ready to buy, score them, and draft the outreach. You approve every message before it goes anywhere.

It's 36 Claude skills built for agencies that run B2B outbound for their clients. The useful part is the order they work in: every message starts from something that company actually did, like a job post or a funding round, with a date and a link so you can check it.

## Install it

Use the Claude desktop app, since that's where I've tested it. You don't need to unzip anything.

1. In the left sidebar, open **Customize**, then **Plugins**.
2. Choose the option to upload a plugin, and pick `clockwork-outbound.zip`.
3. Make an empty folder called `Clockwork Outbound` on your computer. Your files will land here.
4. Start a new chat, connect that folder, and type **start the Quickstart**.

If Claude says it can't install the plugin, you've probably dropped the ZIP into a chat. Go back to step 1 and upload it from the Plugins page.

## Your first run

Paste in a client's website. Claude works out who that client should sell to, then finds companies with a reason to buy now.

Plan on about 10 minutes of Claude working, plus your review. Let it run while you do something else. It stops twice: once for you to approve the templates, and once for the messages. Nothing gets sent.

One thing to know up front: the Quickstart finds companies and job titles, not people. You get a finished message for each company, but the export has no names or email addresses. To send it for real, add contacts from your own data tool (Apollo, Clay or similar), then import it into your sending tool.

No client handy? Say **sample** to watch all seven steps on a fictional company.

## Connect your tools (optional)

The Quickstart doesn't need any accounts. Once you're running real campaigns, you can connect these from the plugin's page:

- **Instantly:** puts approved emails into a draft campaign, and reads replies. You start the campaign. If you approve an answer to a reply, that answer does get sent.
- **HeyReach and Apollo:** early. I've only tested HeyReach campaigns and Apollo's people search against simulated accounts, so try them on a small list first. Apollo's people search also needs a paid Apollo plan.

## Before you send

- Read the drafts. Claude links its sources, but it can still misread a page.
- The built-in checklist covers US email rules only. If you're contacting people elsewhere, check the local rules. None of this is legal advice.
- Add the sender's name, postal address and an opt-out line. The review flags a missing opt-out, but check the name and address yourself.

This is version 0.1, so expect a few rough edges.

Want Clockwork to run this for your clients? Visit [withclockwork.com](https://withclockwork.com).
