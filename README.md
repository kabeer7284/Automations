# Feed Finder Automation

An [n8n](https://n8n.io) workflow that searches Google News for a keyword, filters the results, and emails you a digest of the matching articles.

The workflow file is [`Feed-Finder-Automation.json`](./Feed-Finder-Automation.json).

## How it works

```
Schedule Trigger -> RSS Read -> Filter -> Aggregate -> Code in JavaScript -> Gmail (Send a message)
```

| Node | What it does |
| --- | --- |
| **Schedule Trigger** | Starts the workflow on an interval (currently set to minutes). |
| **RSS Read** | Reads the Google News RSS search feed: `https://news.google.com/rss/search?q=aditi&hl=en-US&gl=US&ceid=US:en` |
| **Filter** | Keeps articles whose title, content or summary contains the keyword (case-insensitive substring match). |
| **Aggregate** | Combines all kept articles into one item. |
| **Code in JavaScript** | Builds an HTML list of article links, with a "no matching articles" fallback. |
| **Send a message** | Sends the digest through Gmail. |
| **Remove Duplicates** | Skips articles already seen in earlier runs (by `link`). It is not wired into the flow from the trigger yet, see Known issues. |

## Setup

1. Import `Feed-Finder-Automation.json` into n8n (**Workflows > Import from File**).
2. Create or select a **Gmail OAuth2** credential on the *Send a message* node.
3. Change the recipient in *Send a message* (`sendTo`) to your own address.
4. Set your keyword in **both** places:
   - the `q=` parameter in the *RSS Read* URL
   - the `rightValue` of each condition in *Filter*
5. Set the interval in *Schedule Trigger* to what you want. Minutes is only suitable for testing.
6. Run it once manually to check the email, then publish the workflow.

## Customising

- **Different topic:** change the keyword as described in Setup step 4.
- **Different region or language:** adjust `hl`, `gl` and `ceid` in the feed URL.
- **Email look:** edit the HTML in the *Code in JavaScript* node and the subject in *Send a message*.

## Known issues and ideas

- **Duplicates:** *Remove Duplicates* is not connected between *Filter* and *Aggregate*. With a short schedule interval, the same articles will be emailed on every run. Wire it in before publishing.
- **Loose matching:** the filter is a plain substring match, so unrelated articles that mention the keyword can come through.
- **Large digests:** every matching article goes in the email. Consider limiting it to the newest 10 or so.
- **Subject line:** the subject is still "AI Checker", left over from an earlier version.
- **Blocked feeds:** some sites (for example TechCrunch) return HTTP 403 to n8n's RSS reader. Google News works.

## Notes

The exported JSON contains the Gmail credential's ID and name only, not any secret. You need to attach your own credential after importing.
