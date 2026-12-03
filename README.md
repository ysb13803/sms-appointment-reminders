# Automated appointment reminders sms ai: two texts beat one, can customers reply to reschedule, and what does it cost? (CloseBot plans compared)

Send two reminders, not one, and put the second one a couple of hours before the slot. A randomized study of 54,066 patients found two automated reminders cut no-shows to 4.4%, against 5.8% for a single text sent three days out. The other half of the fix is letting people answer: a reminder nobody can reply to just moves the phone call back to your front desk.

What follows covers the cadence the evidence supports, the three very different products currently sold as "AI reminders," the compliance items that generate $500-per-text liability, and what the monthly bill actually contains once AI tokens and SMS delivery are added to the sticker price.

> **Most readers should start on CloseBot's free plan.** It costs $0, includes 100 messages a month, needs no credit card, and comes with a free HighLevel sub-account if you don't already have a CRM. That is enough to run a two-text flow against a real client list before you pay anything. 👉 [Start CloseBot free with 100 messages a month](https://app.closebot.com/a?fpr=li87)

## CloseBot's plans, side by side

CloseBot sells three tiers. The Free plan is metered per message, the Business plan folds message costs into a subscription, and the Agency plan is built for resellers who mark messages up to their own clients.

| Plan | Who it fits | Messages | Price | Start |
| --- | --- | --- | --- | --- |
| Free | One-person shops testing a flow on live leads | 100/month included, then $0.08 each | $0 | [ Open the free plan](https://app.closebot.com/a?fpr=li87) |
| Business | Businesses running their own agents | Message costs included; wallet-based overage protection if you exceed the limit | Monthly subscription | [ See what the Business plan includes](https://closebot.com/plans?fpr=li87) |
| Agency | Agencies reselling done-for-you agents | Per-message rate you re-bill, plus a white-label client portal | Per-message billing | [ Open the Agency plan](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |

Two things about that table matter more than the numbers.

The allowance counts messages, not conversations. One reschedule exchange ("can I do Thursday instead?" / "Thursday 3pm?" / "yes") can burn four or five messages, so a 100-message free plan is roughly 20 to 30 real bookings.

And CloseBot V2 requires your own OpenAI or Anthropic API key. Token costs are billed by the AI provider, not by CloseBot, so your true monthly spend is subscription plus messages plus tokens plus whatever your SMS provider charges for the number. The Business tier avoids the per-message charge but not the token bill.

## Two reminders beat one, and the second one should be same-day

The 4.4% versus 5.8% result is the cleanest number in this category, and it comes from a randomized design rather than a vendor case study. The practical reading: the first text, sent a day or two out, gives the patient time to cancel and free the slot for someone else. The second text, sent hours before, catches the things that actually cause same-day no-shows, which are traffic, a sick kid, and a schedule that changed this morning.

Layering a voice call on top of SMS produces a smaller but still measurable gain. A rapid randomized trial run by Penn Medicine's Center for Health Care Transformation and Innovation, published in NEJM Catalyst on May 20, 2026, covered 59,994 high-risk patients. Adding an interactive voice response call to existing SMS reminders lowered no-show rates by 1.7 percentage points and raised appointment completion by 1.9 percentage points. Worth knowing before you buy a voice add-on: the effect is real but an order of magnitude smaller than getting the second text right.

Speed is on your side. 87% of consumers read a text within 15 minutes, which is why SMS outperforms a phone call for confirmations. Rich messaging channels advertise better numbers, and one vendor's own product page cites 3x engagement versus SMS, an 80% read rate and a 35% click-through rate for RCS. Those are supplier figures, not independent measurements, so treat them as a reason to test RCS rather than a reason to budget for it.

There is no single industry-standard cadence. Products ship different defaults:

- 48 hours and 2 hours before the appointment (365agents)
- Two days and two hours before (everymessage)
- 24 hours and 1 hour before (Nora)
- Any interval you choose, with no published default (Act!)

The common shape is one reminder 24 to 48 hours out and one within two hours. If you serve a business where people book weeks ahead, move the first text to 72 hours so a cancelled slot has time to refill.

## "AI" describes three different products

This is where most buying mistakes happen. The label covers everything from keyword matching to a conversational agent that edits your calendar, and the price difference between the tiers is large.

**Tier 1: keyword matching with a human behind it.** Nora checks Google Calendar hourly, sends via Twilio, and looks for confirmation or cancellation keywords. A reply that isn't YES or NO gets logged to a Google Sheet and flagged in an operations channel for a person to answer. It won't delete an appointment cancelled in the calendar, and it skips events with a missing or malformed phone number. This is cheap and honest about its limits, and it works if your front desk already watches a shared inbox.

**Tier 2: scripted replies with escalation paths.** 365agents sends at 48 hours and 2 hours, parses replies like "YES," "CONFIRM" or "Can I come at 3 instead?", and writes the confirmed, cancelled or rescheduled status back to your EHR or scheduling system. What makes it a real workflow is the escalation logic: "I'm having chest pain" routes to 911 guidance plus an immediate nurse-line alert, billing disputes go to the billing department, and anything needing clinical judgment goes to a human scheduler. Configuration takes about 7 minutes; EHR integration and 10DLC approval take roughly a week.

**Tier 3: a conversational agent wired into your CRM calendar.** This is where CloseBot sits. Its agent tools check availability, book, cancel and reschedule appointments on HighLevel and HubSpot calendars, update contact fields, add tags and list memberships, and send emails a contact asks for, with custom webhooks for anything outside those two CRMs. Follow-ups can reopen quiet leads on a schedule, and the drag-and-drop canvas routes conversations with true/false and switch nodes.

Two limits are worth stating plainly. CloseBot requires a compatible CRM, so it is a poor fit for a dental practice running Dentrix or a hospital on Epic; 365agents lists those integrations and CloseBot doesn't. And its human-oversight controls are partial, meaning you define the escalation rules yourself rather than inheriting a built-in clinical triage path. CloseBot also isn't a reminders toggle you switch on: the cadence is a flow you build, which is more work up front and more flexible afterward.

The channel list is wider than SMS, covering live chat, Facebook Messenger, Instagram DM, WhatsApp and email depending on your connected CRM, with phone numbers and SMS delivery possibly carrying separate provider charges.

If your reply handling needs to change the calendar rather than just record a status, that is the tier to look at. 👉 [Compare how CloseBot's Business plan handles message costs](https://closebot.com/plans?fpr=li87)

## Compliance is the part that generates invoices

The Telephone Consumer Protection Act, 47 U.S.C. § 227, covers automated texts to cell phones without prior consent. Statutory damages reach $500 per text, up to $1,500 per text for willful violations, and there is no statutory cap on class actions. At 2,000 reminders a month, the downside is not theoretical.

10DLC registration is a separate obligation from consent. Brands and campaigns register through The Campaign Registry, and unregistered traffic gets filtered or silently dropped. The ugly part is the discovery mechanism: operators often find out weeks later by reading delivery reports, after assuming the campaign was running.

Quiet hours run 8:00 to 21:00 in the recipient's local time under 47 C.F.R. § 64.1200(c)(1), with Florida and Maryland cutting off at 20:00. A reminder engine that ignores time zones will eventually text someone at 6am Pacific because your server is on Eastern.

Consent rules differ by jurisdiction, and vendors describe them differently:

- US TCPA practice expects prior express consent plus timestamped, tamper-evident records. A vendor's compliance engine that timestamps and locks consent records is doing the work you'd otherwise do in a spreadsheet.
- 365agents describes appointment reminders as "informational" messages carrying implied consent from the existing appointment relationship. That is a US vendor's framing of its own posture, not a universal rule.
- UK PECR treats service messages such as appointment reminders differently from marketing, so they don't need the same marketing consent, though opting out should stay easy.

Two mechanical details cause silent failures. Reminders sent from a sender name can't receive replies; you need a mobile number if you want the customer to answer. And a message over 160 characters can be billed as more than one segment, which Act! states explicitly in its terms.

## What the bill actually looks like

Act! is the one product in this comparison with a public price list, so it works as a reference point for per-message pricing:

| Act! plan | Messages/month | Price | Overage per message |
| --- | --- | --- | --- |
| Basic | 300 | $19/mo | $0.080 |
| Starter | 1,000 | $49/mo | $0.065 |
| Standard | 2,500 | $99/mo | $0.050 |
| Plus | 7,500 | $249/mo | $0.040 |

Four conditions sit under that table: pricing is annual and pro-rated to your Act! subscription end date, unused messages don't roll over, an active Act! Advantage subscription is required, applications must be approved by Twilio, and the product is available in the US only.

CloseBot's structure is different in a way that matters at low volume and at high volume for opposite reasons. On Free you pay $0.08 per message past 100, which is competitive with Act!'s Basic overage rate but far above its Plus rate. On Business, message costs sit inside the subscription, so heavy conversation volume stops scaling linearly. On Agency, you pay a per-message rate and set your own markup, with client wallets topping up through your Stripe account.

The cost nobody puts in the comparison table is the AI provider bill. Because CloseBot V2 runs on your own API key, a chatty agent that asks three qualifying questions before booking costs more per conversation than a two-line reminder. Budget for that separately, and watch it during your first month. 👉 [Check the free plan's message allowance before you scale](https://app.closebot.com/a?fpr=li87)

## Which setup fits your business

- Solo salon or single-chair clinic, confirmations only, no CRM: a keyword bot or Act! covers it. CloseBot's free tier is a reasonable test bed, but you're paying per message for capability you may not use.
- Clinic on Epic, Cerner, Athena, Dentrix or Open Dental that needs status written back to the EHR and a BAA in place: 365agents, at about a week to integrate.
- Home services, legal or professional services already on HighLevel or HubSpot, where "can I move it to Thursday?" should update the calendar without a human: CloseBot Business.
- Agency building a done-for-you offer with your own branding: CloseBot Agency, where re-billing covers both messages and tokens.

Before you enter a card number, confirm seven things:

1. Does the reminder send from a number or a name? Names can't receive replies.
2. Do you need a HIPAA business associate agreement? Ask before any message references care.
3. Does a reply write back to your scheduling system, or only to a spreadsheet?
4. Who answers the message that isn't YES or NO, and how fast?
5. How long does 10DLC registration take with this provider? A week is typical.
6. Does the plan count messages or conversations, and what happens at the cap?
7. If you serve bilingual patients, does the agent reply in Spanish?

## The short version

If you only need confirmations, the cheapest keyword tool plus a two-text cadence will recover most of the no-show loss, and the 4.4% figure is what you're aiming at. The moment a reply has to change the calendar, move the appointment, or update a CRM record, you need the conversational tier, and that tier costs more because it's doing more.

Start on CloseBot's free plan with 100 messages and a two-text flow, watch how many messages one reschedule actually consumes, then decide whether the Business subscription beats $0.08 a message at your volume. 👉 [Set up a CloseBot agent and run your first reminder flow free](https://app.closebot.com/a?fpr=li87)
