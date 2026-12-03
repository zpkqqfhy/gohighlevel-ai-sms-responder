# GoHighLevel AI SMS responder: what the native bot costs, where it stops being enough, and when CloseBot's per-message layer pays for itself (plans, limits, setup checklist)

GoHighLevel already has an AI SMS responder built in. It's called Conversation AI, it answers inbound texts within seconds, and it's billed either at roughly **$0.02–0.05 per AI-generated message** or **$97 per month per sub-account** for unlimited messages. That $97 is charged on top of your normal GoHighLevel subscription ($97–497/month), and SMS carrier fees are separate again.

So yes, GoHighLevel can auto-reply to your texts, and for plenty of accounts the native bot is all you need. What sends people looking for an alternative is conversation quality: the native bot answers what it was trained on and improvises the rest. CloseBot is the layer that comes up most often in that search. It connects to a GoHighLevel sub-account over OAuth, bills per message rather than per sub-account, and starts on a free tier capped at 100 messages a month.

Below: both pricing models with the arithmetic that decides between them, CloseBot's three plans, the prompt rules that stop either bot from promising services you don't offer, and the outbound settings (nine triggers, SMS-only, a working-hours queue that doesn't drop pending messages) that most write-ups skip.

> **Quick pick:** Testing this on one sub-account? Start on CloseBot's free plan, 100 messages a month at no cost, and run it in parallel with your team before you pay anything. Running a real business at 100+ messages? Business plans include 500 messages with a ceiling you can raise. Running an agency that re-bills clients? Agency plans are per-message with markup and a white-label portal. 👉 [Check CloseBot's current plans and free-tier limits](https://closebot.com/plans?fpr=li87)

## CloseBot's plans: a free tier, message ceilings, and per-message billing

CloseBot sells three plan types: Free, Business, and Agency. The thing to understand before the table is that CloseBot's "price" is two costs stacked. You pay CloseBot per message for orchestrating the conversation, and you pay Anthropic or OpenAI separately for the tokens, because CloseBot V2 requires your own API keys and does not cover provider costs. Any budget that only counts the subscription is wrong.

| Plan | Who it fits | Included messages and overage | Price and billing | Get started |
| --- | --- | --- | --- | --- |
| **Free** | One small business, low volume, testing before committing | 100 messages/month included at no cost; **$0.08 per message** beyond that | $0, monthly | [Start on the Free plan](https://closebot.com/plans?fpr=li87) |
| **Business** | A business running its own bot across one or more sub-accounts | 500 messages included on any paid Business tier; raise the monthly ceiling by paying more, with bulk pricing improving as the ceiling rises; overage billed at **2x the per-message rate** from your wallet | Monthly; the price scales with the message ceiling you choose, so confirm the current tier price on the plans page | [Compare Business tiers](https://closebot.com/plans?fpr=li87) |
| **Agency** | Agencies building done-for-you AI and re-billing clients | Per-message billing with your own markup; client wallets top up through your Stripe account; white-label client portal | Per message: the plans page currently states **$0.012/message** for agencies, while CloseBot's help docs still list $0.006. Budget the higher number. Plus your own AI provider tokens. 7-day Agency trial | [See Agency pricing](https://closebot.com/plans?fpr=li87) |

Three details inside that table are worth pulling out, because they change the math more than the headline rates do.

**Message counting isn't always one-to-one.** One message equals one segment by default. If you use the Agent Node with a long instruction set and multiple tools unlocked, you're billed on token costs instead, which means a single message can consume more than one segment. Complex agents cost more per conversation than the plan table suggests.

**Knowledge storage is metered by text size.** CloseBot bills only the text content you upload, and 1MB of text is roughly 1,000 pages. For most accounts this line is noise. For an agency uploading dozens of client knowledge bases, it isn't.

**The Agency rate is the one that moved.** The plans page is the newer and more authoritative source, so treat $0.012 as current and $0.006 as a stale doc figure. If you're modelling margin on re-billing, model at $0.012.

## What the native GoHighLevel AI SMS responder does, and what it charges

Conversation AI answers inbound messages on SMS, website live chat, Facebook Messenger, Instagram DMs, and WhatsApp. Every thread lands in one GoHighLevel inbox with the contact record and full history attached, so a human can take over mid-conversation without asking the lead to repeat themselves. It replies in whatever language the contact writes in, which matters if you buy Spanish-language leads.

It runs in two modes. **Suggestive Mode** drafts a reply and waits for a human to approve it with one click. **Auto mode** (called Autopilot in some documentation) sends without review. The vendor's own guidance is blunt about the risk of switching to Auto too early: a lead asks for a service you don't offer and the bot agrees to it, or a sensitive question gets a generic answer. For B2B enquiries, keep Suggestive permanently and let the AI draft while a person sends.

Pricing has two tracks:

- **Pay-per-use:** about $0.02–0.05 per AI-generated message, counted every time the AI sends something.
- **AI Employee Unlimited:** $97/month per sub-account, Conversation AI included with no message cap.

The $97 is the part people misread. It is per sub-account, and it does not include the base GoHighLevel subscription, which runs $97–497/month depending on plan, nor the carrier charges for the texts themselves.

GoHighLevel's own worked example: a business handling 500 inbound messages a month with AI replies spends roughly $10–25/month on pay-per-use, which is cheaper than $97. The crossover sits around **2,000–3,000 AI messages a month**, above which the unlimited add-on starts saving money.

## Which option is cheaper at your volume

Run the arithmetic against your actual message count, not your lead count. A lead who sends six texts costs six messages.

At 500 messages a month, GoHighLevel pay-per-use costs about $10–25, and CloseBot's Agency rate of $0.012 works out to $6 plus your token bill. Both are cheap. At 2,000 messages, GoHighLevel pay-per-use would run $40–100 while its $97 unlimited plan caps the damage, and CloseBot's per-message cost reaches about $24 plus tokens.

The crossover most comparisons miss sits at the top end. Divide $97 by $0.012 and you get roughly 8,000 messages a month. Above that volume, GoHighLevel's flat $97 unlimited add-on is cheaper than CloseBot's per-message billing, before you count tokens. At the older $0.006 rate the crossover would be around 16,000. If you're pushing five figures of AI messages monthly, the flat fee wins on price and you'd be paying CloseBot for conversation quality, not for savings. Decide which of those two you're buying.

One more line item: CloseBot needs your own provider key, so token spend scales with reply length and conversation depth. Long, chatty agents cost more per message than short ones. That's true of GoHighLevel's token billing too, and it's the reason concise training material pays for itself twice.

If you want to test the per-message model against your own inbound texts before committing to a ceiling, the free tier is the cheapest way to do it. 👉 [Start free and run CloseBot against real conversations](https://app.closebot.com/a?fpr=li87)

## Where the native bot stops being enough

Conversation AI handles first response, FAQ answers, and booking links well. It gets thin in three places.

The first is scope control. The single most important line in any prompt is the list of services you do not offer, plus the sentence the bot should say when asked about them. Without it, the bot agrees to orthodontics it doesn't perform or a service area it doesn't cover. That's a prompt problem, not a platform problem, and it exists in every tool.

The second is conversation structure. CloseBot's architecture is built around a Source (the connected HighLevel or HubSpot environment), a Persona, and a Job Flow. The bot listens to eligible conversations arriving through the connected sub-account and responds according to that configuration, with tools and filters attached. Booking logic queries the connected calendar for actual availability rather than reading times written into a prompt. There's also an AI-off mechanism: while a specific tag or state is present on a contact, that contact won't enter an AI job flow. That's the clean way to stop the bot from talking over your team.

The third is agency operations. A single CloseBot instance can serve multiple sub-accounts, and there's a debugging panel for testing flows before they go live.

Third-party reviews on G2 describe what that buys in practice, and they're not uniformly glowing. Reviewers praise the re-engagement of dormant leads, with one reporting a 4% booking rate on contacts who hadn't replied in months, and several say the replies read more naturally than GoHighLevel's native AI. The same page carries complaints worth reading before you buy: attributing bookings between the bot and the human team is messy, GoHighLevel API updates have caused disconnects, and integrating legacy systems added complexity. Reporting is the recurring weak spot.

## The setup rules that matter more than which bot you pick

A well-configured native bot beats a badly configured premium one. These rules apply to either.

**Write the prompt in eight parts:** business name and a one-sentence identity; the services you offer, listed specifically; the services you do not offer, with the exact sentence to use when asked; hours and location; the booking link or calendar instructions; 10–15 FAQ pairs with the answers you want given; tone and personality in concrete terms (no emoji, not overly formal); and handoff rules.

**Keep the prompt under about 500 words.** Shorter and specific beats long and vague. "You are a helpful AI assistant" is not a persona.

**Feed it PDFs, not your website URL.** Service and price PDFs, an FAQ document, and a policy document (cancellation, refund, hours) produce far more accurate answers than pointing the bot at your site. Website crawls pull in navigation, footers, and blog posts that have nothing to do with the question.

**Set hard handoff triggers:** the words complaint, refund, emergency, speak to a person; any answer below your confidence threshold; and a turn limit, usually 5–8 messages without resolution. Then test them by texting your own number with each phrase before launch.

**Treat the first two weeks as calibration, not launch.** Every account that ends up with a good bot spent that period reading transcripts and adding FAQ pairs. Every bad bot story starts with someone turning it on and walking away.

## Outbound AI SMS in GoHighLevel: nine triggers and four settings people miss

GoHighLevel also runs outbound Conversation AI agents, enabled from Labs under "Conversations AI - Outbound". Each agent needs its own SMS sending number, a completed compliance confirmation, and outbound switched on before it will fire.

Outbound differs from inbound in one way that matters: the agent starts the conversation when a CRM event happens, instead of waiting for a text.

The nine supported triggers are: form submitted; Facebook or Instagram lead form; Google lead form; TikTok lead form; contact created; contact tag added; appointment booked or confirmed; opportunity created or moved; missed call. Some carry filters. Opportunity triggers can be scoped by event, pipeline, stage, and status, and the tag trigger lets you pick which tags qualify.

The opening message is either AI-generated from your instructions and the trigger context, or static text sent as written. A working instruction reads like: "Introduce yourself as the scheduling assistant, acknowledge the missed appointment without making the customer feel guilty, and ask whether they would like to reschedule." Context-aware opening messages that pull opportunity value, stage, and notes are in preview.

Auto Follow-up covers three scenarios (contact stopped responding, contact is busy, contact requested follow-up), with up to five follow-ups each and separately configured delays.

Four limits that aren't obvious from the setup screen:

- **SMS only.** Native outbound triggers start conversations by text, nothing else.
- **Working Hours queue messages, it doesn't discard them.** A form submitted at 2am with hours set to 9:00–18:00 gets its message the next morning. The catch: a waiting message isn't cancelled by a newer qualifying trigger, so a contact can end up receiving more than one queued opener.
- **The first message carries an AI disclaimer.** How it's presented is adjustable in Outbound settings.
- **DND contacts are skipped**, and once an agent starts a conversation it's assigned to that contact for the rest of the thread. Each agent supports one setting per trigger type.

## SMS AI is not an SMS responder

If you searched for an AI SMS responder and landed on GoHighLevel's "SMS AI" documentation, you're looking at a different feature. SMS AI lives inside the SMS action in a workflow: you click "Write with AI", describe the message you want, pick a tone (professional, casual, friendly, urgent, or neutral by default), generate, regenerate until it reads right, edit if needed, and insert it. It writes copy you send out. It does not read or answer incoming messages. Email AI is listed as coming soon.

For inbound replies you want Conversation AI. For batch-writing a promo or reminder, SMS AI is fine and free of extra charge.

## If you build your own webhook-to-LLM layer

Some operators skip both and webhook inbound messages to their own LLM endpoint, which gives full control over tone, context window, and escalation. It also creates four failure modes that have nothing to do with which model you pick.

**Opt-outs must be checked before the AI sees the message.** GoHighLevel handles STOP, HELP, and UNSTOP at the carrier level by default, but a custom webhook that fires first can reply to someone who just unsubscribed. Check for those keywords, kill the AI pipeline for that contact, and let GoHighLevel handle it natively.

**Long threads break cheaply and badly.** Four messages is nothing; forty is a different cost profile and a different coherence problem, and short-context models start contradicting facts they established earlier in the thread. The usual fix is compressing history into a ~200-word summary plus the last five messages, and storing durable facts ("qualified", "booked Thursday") in GoHighLevel custom fields so the model doesn't re-derive them each turn.

**SMS is 160 characters per segment.** Longer replies split, and on older Android devices the pieces sometimes arrive out of order. Cap reply length.

**Humans and bots talk over each other.** Without a "human is active" lock, the AI will reply in a thread your rep is already handling.

Test on a staging number for at least 48 hours before switching the production number, because real carrier routing, real timing, and real opt-out strings behave differently from the sandbox. A native Conversation AI setup takes a few hours. A custom build with routing, escalation, and QA takes most operators one to two weeks, and nearly all of that time goes into edge cases.

## How to decide

Match the tool to your message volume and who's operating it.

- **Under 100 AI messages a month, one location, testing the concept:** CloseBot Free costs nothing and tells you whether AI replies convert for your offer. GoHighLevel's pay-per-use at $10–25 for 500 messages is the alternative if you'd rather not add a vendor.
- **100 to about 2,000 messages a month, one business:** a CloseBot Business tier with a 500-message ceiling you can raise, or GoHighLevel pay-per-use if your replies are short and simple.
- **2,000 to 8,000 messages a month:** GoHighLevel's $97 unlimited add-on is the price benchmark, and CloseBot's per-message rate plus tokens has to justify itself on booking quality rather than cost.
- **Above roughly 8,000 messages a month:** the flat $97 wins on price. Buy CloseBot only if conversation quality is the actual problem.
- **Agency with multiple sub-accounts and re-billing:** CloseBot Agency, where the markup and white-label portal turn the cost into a line item you bill for. Start with the 7-day trial.

Before you pay, confirm three things on the checkout page: the per-message rate your plan actually carries (the $0.006 and $0.012 figures both appear in CloseBot's own material), what your AI provider spend looks like at your average reply length, and whether the message ceiling you picked matches your busiest month rather than your average one. Overage on a Business plan bills at double the per-message rate, and a busy month is exactly when you don't want a surprise.

👉 [Open CloseBot's plans page and pick the tier that matches your message volume](https://closebot.com/plans?fpr=li87)
