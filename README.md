# Kiwifold for Claude

Kiwifold turns files and finished websites into links. Ask Claude for a website, a menu, a report or an invitation, or bring a file you already have, and you get an address like `name.kiwifold.com` that opens on any phone or computer. You can connect your own domain too.

## Install

In Claude Code:

```
/plugin marketplace add kiwifold-com/kiwifold
/plugin install kiwifold@kiwifold
```

Then type `/mcp`, choose **kiwifold** and log in.

In the Claude app you can add the [Kiwifold connector](https://claude.ai/directory/connectors/kiwifold) and press **Connect**. It is the same service with the same tools.

Your browser opens, you see what Claude will be able to do, and you press Allow. You need a Kiwifold account, and you can make one on the same page.

## What you can ask for

- "Make a one-page website for my bakery and put it online."
- "Publish this report on Kiwifold and give me the link."
- "On my bakery site, change the Sunday hours to 9:00-14:00."
- "Let only anna@example.com open my project Quarterly report."
- "Put version 1 of my bakery site back online."
- "How many people opened my menu this week?"

## What it can do

- Publish a website made of HTML, CSS and JavaScript, or a file: PDF, Word, PowerPoint, Excel, pictures, video, audio, code.
- Update a project. Every change becomes a new version at the same link, and you can restore an earlier one.
- Choose who can open a project: anyone, visitors who leave an email, or only the people on your list.
- Change the name, the link and the domain, and show visitor totals.

Before an existing project is changed, Claude asks you to confirm which one it is. A deleted project stays in the trash for 30 days.

## Limits

Kiwifold hosts finished files. It does not run code on the server, so PHP, databases and WordPress are not supported. If your project has a build step, build it first and publish the result.

## Your data

The plugin contains no code. It connects Claude to one address, `https://kiwifold.com/mcp`, and you log in with OAuth. It works only with the projects of your own account. It never receives your passwords, your payment details, or the messages and emails of your visitors. You can disconnect it at any time on the Integrations page of Kiwifold.

[How it works](https://kiwifold.com/ai-apps) · [Privacy policy](https://kiwifold.com/privacy) · [Terms](https://kiwifold.com/terms) · [Get help](https://kiwifold.com/report?about=account)
