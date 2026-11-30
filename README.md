# Negotiation Gym Coach

A negotiation coach for Claude. It helps you prepare a real negotiation, respond to what the other side sends, and learn from conversations that already happened. The thorough work is done by [Negotiation Gym](https://negotiationgym.ai)'s own preparation and analysis engine; Claude presents the results and helps you in the moment.

## What it does

- **Prepare.** Describe the negotiation. The coach reads the case back, asks the questions a good plan still needs, and then writes the plan: the parties and what drives them, your goals and walk-away, an opening you can justify, trades in order, questions to ask, ways to make the deal bigger, risks and next steps.
- **Analyse an offer or a message.** Paste what the other side sent. You get what it actually commits to, what is unclear, what may be behind it (as hypotheses, each with a question to test it), where it sits against your target and limit, the best question to ask next, and two draft replies.
- **Review a conversation.** Paste a transcript. You get what worked, what to work on, the moments that mattered with a stronger line for each, and what to do next time.
- **In the moment.** In the middle of a call or an exchange, ask for the next move and get one sentence to say, one question to ask and one thing to watch.

The coach never sends anything, accepts terms or commits for you. It drafts; you decide and send.

## How to use it

1. Install the plugin.
2. Connect the **Negotiation Gym** connector and sign in with your Negotiation Gym account. If you do not have one, create it at [app.negotiationgym.ai](https://app.negotiationgym.ai).
3. Say what you are negotiating, for example: "I need to renew a contract with my biggest client and they want a 20 percent cut. Help me prepare."

Preparation and analysis need a Negotiation Gym plan. The Coach plan covers both; the Pro plans include them along with voice practice in the app. Plans and prices are at [app.negotiationgym.ai/connect](https://app.negotiationgym.ai/connect).

## What data it sends

The plugin contains one skill and a reference to Negotiation Gym's connector at `https://app.negotiationgym.ai/api/mcp`. It contains no credentials and runs no code on your machine.

When Claude calls a tool, the text you chose to share for that step is sent to Negotiation Gym:

- the description of your negotiation and your answers to the preparation's questions, which are stored in your account as a preparation you can read, continue and delete in the app;
- an offer, message or transcript you paste for analysis, which is processed to produce the result and is not stored.

Negotiation Gym processes this text with AI models to produce the plan or analysis. Leave out names and identifying details the advice does not need. You can disconnect Claude at any time at [app.negotiationgym.ai/connect](https://app.negotiationgym.ai/connect).

Privacy policy: [app.negotiationgym.ai/privacy](https://app.negotiationgym.ai/privacy). Terms: [app.negotiationgym.ai/terms](https://app.negotiationgym.ai/terms).

## Support

Write to hello@pacct.ai.
