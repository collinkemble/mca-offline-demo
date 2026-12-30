# Marketing Cloud Offline Demo (Northern Trail Outfitters)

A click-through demo of Salesforce Marketing Cloud (Lightning), rebuilt as real HTML/CSS. Text stays text and the layout is responsive.

- `index.html`: hosted version (Heroku serves it at the app root).
- `offline/mca-demo-offline.html`: single self-contained file. Double-click it to run with no internet connection.

## Presenting
Use → to advance and ← to step back. You can mix clicks and arrow keys. → on the last step starts over, and clicking the Salesforce logo returns to step 1.
→ only scrolls when the next thing to click is out of view.

| # | Step | Reference |
|---|------|-----------|
| 1 | Marketing app Home (scroll for Flows, Recent Activity, Campaign Flows, Scheduled Flows) | `reference/01-home.png`, `reference/02-home-scroll.png` |
| 2 | Campaigns list view, Recently Viewed (click the Campaigns tab, or Go to Campaigns / View All Campaigns on Home) | `reference/03-campaigns.png` |
| 3 | Build Agentic Campaign (click the button on the Campaigns list) | `reference/04-agentic-campaign.png` |
| 4 | Briefs window (click Brief: Add): 2-second spinner, then the NTO Lapsed Customer Re-engagement brief | `reference/05-briefs-loading.png`, `reference/06-briefs.png` |
| 5 | Use this brief: the Brief tile shows NTO Lapsed Customer Re-engagement | |
| 6 | Click the prompt box and press any key: "Create an email and SMS campaign from this brief." types itself (press again to finish instantly) | `reference/07-prompt.png` |
| 7 | Send: the prompt moves into a chat bubble, Generating... spins and the four checks appear one by one | `reference/08-generating.png` |
| 8 | (after generating) Updated the channel mix / What is the message budget?; click the box and press any key: 10,000 types itself | `reference/09-budget.png` |
| 9 | Send the budget: 10,000 bubble, Updated the budget., then Generating... with 4 checks (Analyzing brief and channels, Defining audience segments, Generating segments, Retrieving content) | `reference/10-generating-2.png` |
| 10 | (opens automatically) Campaign: Northern Trail Outfitters Lapsed Customer Winback, Agentic Campaign Details (summary, duration, channels, goal, budget, audience 427,251, content with NTO email previews) | `reference/11-campaign-1.png` – `13-campaign-3.png` |

## Hosting (Heroku)
The repo includes a tiny Node server with no dependencies (`server.js`, `package.json`, `Procfile`), so Heroku detects it as a Node.js app and serves `index.html` at the app's root URL.
