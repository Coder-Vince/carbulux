# Carbulux

**Fuel price alerts for Luxembourg, delivered the evening before prices change.**

This is a case study of a product I built and run. The code is private; this page explains the problem, the product and the decisions behind it.

## The problem

In Luxembourg, fuel prices are maximum prices set by the state. Changes are announced the evening before and apply from midnight. A driver who hears about a rise in time can fill up before it; a driver who hears about a drop can wait a day. Most people find out at the pump, or have to go and look for the news themselves. A notification on the phone removes that effort.

## The product

Carbulux sends one short alert on Telegram and Facebook whenever prices are about to change, with the new prices, the difference per litre, and one clear recommendation.

![Three Carbulux alerts on Telegram](alerts.png)

*Three real alerts. Each one names the fuels that move, gives the change in cents per litre, and ends with what to do: "wait until tomorrow to fill up with diesel", or "fill up today before the rise".*

Live on Telegram since summer 2025 and on Facebook since September 2026. On a normal day it runs with no manual work.

**See it live:** [Telegram channel](https://t.me/prixcarbulux) · [Facebook page](https://www.facebook.com/profile.php?id=61594040529900)

![The Carbulux Facebook page](facebook-page.png)

![Two alerts as posted on the Facebook page](facebook-posts.png)

*The Facebook page and two of its posts. The same alert goes to both channels.*

## How it decides what to publish

A wrong price alert costs more trust than a late one, so the service never relies on a single source.

1. Every 10 minutes during the announcement window, it reads two independent sources.
2. If both give the same effective date and the same three prices, it publishes automatically to Telegram and Facebook.
3. If they disagree, it publishes nothing and sends both versions to a private operations channel, with buttons.
4. A person picks a version or ignores the alert. The message is then edited to show who chose what, which also prevents publishing twice.
5. At the end of the window, a daily summary goes to the private channel.

The same logic as a flowchart:

```mermaid
flowchart TD
    A[Every 10 minutes during the announcement window] --> B[Read two independent sources]
    B --> C{Same date and same three prices?}
    C -- Yes --> D[Publish automatically]
    C -- No --> E[Publish nothing]
    E --> F[Ask a human in a private channel]
    F --> G[Human picks a version or ignores]
    G -- Version chosen --> D
    D --> H[Telegram + Facebook]
    A --> I[End of window: daily summary to the private channel]
```

![The decision message in the private operations channel](arbitration.png)

*A real disagreement (source names replaced). The two sources gave different dates and prices, so nothing was published until a person chose. The second message is the daily summary confirming what went out.*

## Decisions I made

| Decision | Why |
|---|---|
| Human in the loop on conflicts | Full automation would be simpler, but one wrong alert would undo the trust the service depends on. |
| Fixed message format | Wording specified for all 27 combinations (three fuels, each rising, falling or stable). A constant layout lets regular readers scan an alert in a second. |
| Templates instead of AI-written headlines | An early version used an AI-generated headline. I replaced it with deterministic templates: same input, same message, and every combination is covered by tests. |
| Daily summary as a heartbeat | Each weekday the service reports what it did. A missing summary means the service is down, with no extra monitoring tool. |
| One channel failing never blocks the others | If the Facebook post fails, Telegram still goes out and the operations channel is alerted. |

## What I learned running it

- **Silent failures are the dangerous ones.** One notification channel had been failing quietly for weeks before I noticed. Every channel now reports its own failures to the operations channel.
- **Third-party platforms change under you.** A platform identity check once revoked the service's publishing permission without notice. The fix was procedural, and it is now documented as a known failure with its remedy.
- **A clear specification saves arguments.** Writing out all 27 message cases before coding meant the tests could be written straight from the agreed wording.

## My role

I designed, built and operate the service: the decision logic, the messaging, hosting, monitoring and tests.

## Stack

Node.js · MongoDB · Telegram Bot API · Facebook Graph API · scheduled jobs · automated tests on the message logic
