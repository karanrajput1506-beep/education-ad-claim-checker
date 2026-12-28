# Education Ad Claim Checker

Find the risky line in an education ad, then reword it or log the proof before it goes live.

![The claim checker marking risky lines in a sample ad](screenshot.png)

## The problem

Education ads run on big promises: "100% placement", "India's No. 1", "Only 7 seats left". Many need proof. Some can't be used at all. They are easy to miss when a team is shipping ads every day.

## What it does

1. **Marks the risky lines** in your ad copy, with the rule behind each one.
2. **Suggests a safer line** in English or Hinglish. Blanks stay blank until you add a real figure.
3. **Logs the proof** for claims you keep: the source, the period and who holds it.
4. **Holds approval** until every flagged claim is settled, then creates a record.

## What it checks

100% claims, guaranteed outcomes, placement and pay figures, students placed, rankings, approvals, testimonials, urgency, fees and refunds, facilities, how students are shown, and other quality claims.

The rules summarise the ASCI education guidelines and the CCPA coaching sector guidelines, 2024. Both are linked inside the tool.

## Try it

Download `index.html` and open it in a browser. There is nothing to install. Three sample ads are included, all with made-up brands and numbers.

| | Opened from this repo | Opened as a Claude artifact |
| --- | --- | --- |
| Built-in rule check | Yes | Yes |
| Safer lines and proof log | Yes | Yes |
| Full check with Claude, including images | No | Yes, when signed in |
| Saved approval records | Until you close the page | Yes |

## How it's built

One HTML file with plain JavaScript and no framework. Pattern rules run in the browser. The optional full check asks Claude to read the ad for claims the patterns miss.

## Limits

This is a first check, not legal clearance. It logs proof but does not verify it, and it can miss things.

Built by [Karan Rajput](https://github.com/karanrajput1506-beep) with Claude.
