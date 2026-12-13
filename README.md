<div align="center">

# Switch Automatic

**AI agents that talk to your customers and then do the work.**

Voice agents, chat agents, automations and a CRM in one workspace, for businesses and for the agencies that serve them.

[Website](https://switchautomatic.com) · [What is Switch Automatic?](WHAT-IS-SWITCH-AUTOMATIC.md) · [Start free](https://app.switchautomatic.com/signup)

![Status](https://img.shields.io/badge/status-live-000000)
![Voice](https://img.shields.io/badge/voice-Hindi%20·%20Hinglish%20·%20English-000000)
![Channels](https://img.shields.io/badge/chat-WhatsApp%20·%20Instagram%20·%20Telegram%20·%20web-000000)
![Meta](https://img.shields.io/badge/Meta-WhatsApp%20Tech%20Provider-000000)

</div>

![Switch Automatic website](assets/home.png)

> This repository is the public face of Switch Automatic. The product's source code is private and is not published here.

## What we do

Most small businesses answer the phone, reply on WhatsApp, chase follow-ups and update their records with four different tools and a lot of copy-paste. Switch Automatic puts all of it in one place. An agent picks up the call or the chat, books the slot, sends the payment link, updates the record and writes down what was agreed, in the same conversation.

## Products

| | For | What you get |
|---|---|---|
| **Universal** | a business running its own operations | voice and chat agents, automations and a CRM in one workspace |
| **Agency** | agencies that sell AI agents to their clients | a separate workspace per client under the agency's own domain and logo; clients sign in to the agency's portal |

## What the platform does

- **Voice agents** that make and take real phone calls in Hindi, Hinglish and English.
- **Chat agents** on WhatsApp, Instagram, Telegram and a website widget, with a person able to take over any conversation.
- **Automations** that run after a call or chat: send the invoice, message the customer, update the sheet.
- **A CRM** with contacts, custom tables, lists and campaigns, which the agents read and write during a conversation.
- **Knowledge base search** so agents answer from the business's own documents.
- **An in-app assistant** that drafts an agent or an automation from a plain-language request.
- **Prepaid, usage-based billing**: every call minute, message and model call is metered against a wallet.

## How it works

```mermaid
flowchart LR
  c[Customer<br/>calls or messages] --> a[Switch Automatic agent]
  a <--> k[(Your data:<br/>CRM, calendar, documents)]
  a --> w[Automations after<br/>the conversation]
  w --> o[Invoice, message,<br/>sheet, booking]
```

1. **Make an account.** No card for the 30-day trial.
2. **Connect your apps and AI.** Calendar, sheet, CRM, payment links; bring your own model keys or use ours.
3. **Build the agent.** Describe the job in plain words, then test it on a call in the browser.
4. **Publish it.** Put it on a phone number, a website or a chat channel, and choose what happens after each conversation.

## Trust and safety

- Every workspace is isolated at the database level (Postgres row-level security), so one client never sees another's data.
- Customer messages are treated as untrusted input before they reach an AI model, which blocks prompt-injection attempts from steering an agent.
- Agents are checked against content rules before they go live.
- Approved by Meta as a **WhatsApp Business Tech Provider**.

## Company

Switch Automatic is registered in India as a micro enterprise under Udyam (MSME). Founded and built by [Kshitiz Saxena](https://kshitizsaxena.dev).

**Website:** [switchautomatic.com](https://switchautomatic.com) · **Contact:** [switchautomatic.com/contact](https://www.switchautomatic.com/contact)
