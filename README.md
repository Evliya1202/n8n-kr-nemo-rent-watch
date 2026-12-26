# Nemo Korea shop rent watch for n8n

**Nemo (nemoapp.kr) only.** Compare weekly known monthly KRW costs (`knownMonthlyCostKrw` = monthly rent + disclosed management fee) for commercial retail shops in Seoul and selected South Korean districts. Default search monitors Gangnam-gu (`서울특별시/강남구`).

A disappearing management fee can make an unchanged shop look cheaper overnight. This workflow tracks fee disclosure explicitly, checks VAT consistency, and keeps undisclosed key money (`keyMoneyStatus: "not_listed"`) clearly marked as **undisclosed** rather than zero.

**Free MIT template · Paid [Nemo Korea Apify Actor](https://apify.com/evliya/kr-nemoapp-scraper).** At the example Starter rate of $2.70 per 1,000 results with zero start fee, 5 listings cost **$0.0135** (100 listings cost **$0.27/week**). Manual previews also incur Actor result charges.

[Workflow JSON](./workflow-kr-nemo-rent-watch.json) · [Publication kit](./PUBLISH_KIT.md) · [Offline checks](./test/verify_workflow.mjs)

## Start in three steps

1. **Import & connect.** Download [workflow-kr-nemo-rent-watch.json](./workflow-kr-nemo-rent-watch.json) and choose **… → Import from File** in n8n. Create one **Header Auth** credential with name `Authorization` and value `Bearer <APIFY_TOKEN>`. Select it on **Start KR**, **Poll KR**, and **Read KR**.
2. **Preview once.** Keep delivery nodes disabled, run **Manual preview**, and inspect **Build brief → Output → JSON**. Previews never overwrite snapshots or send alerts.
3. **Configure & activate.** Edit **Watch settings** to choose a supported Korean district selector (or `all`) and `maxItems` (1–200). Enable Slack, SMTP email, or an HTTPS webhook if desired, then activate for **Mondays at 08:00 Asia/Seoul**.

## Comparison rules

- Matches listings strictly by `listingId`.
- Compares positive finite `knownMonthlyCostKrw` values only when `vatExcluded` matches as an explicit boolean and management fee disclosure (`disclosed` vs `undisclosed`) is unchanged.
- A numeric `managementFeeKrw: 0` counts as disclosed; `null` counts as undisclosed. Disappearing fees route to `review`.
- Deposits and key money stay outside monthly cost comparisons; `keyMoneyStatus: "not_listed"` never turns into zero.

## Offline verification

```sh
node test/verify_workflow.mjs
```

## Use and disclosure

Evliya Studio maintains this free MIT template and the paid Apify Actor. Review applicable website terms, permissions, and privacy requirements before collecting or forwarding data.

[More Evliya Studio Actors](https://apify.com/evliya)
