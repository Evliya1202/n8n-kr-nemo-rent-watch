# Nemo Korea shop rent watch for n8n

**Nemo (nemoapp.kr) only.** Compare weekly known monthly KRW costs (`knownMonthlyCostKrw` = monthly rent + disclosed management fee) across **17 Korean commercial districts** (plus `all`). Default search monitors Seoul Gangnam-gu (`서울특별시/강남구`).

A disappearing management fee or missing base rent can make an unchanged shop look cheaper overnight. This workflow verifies positive `monthlyRentKrw` on both snapshots, enforces `monthlyRentKrw + disclosed fee === knownMonthlyCostKrw`, checks VAT consistency, and keeps undisclosed key money (`keyMoneyStatus: "not_listed"`) clearly marked as **undisclosed** rather than zero.

**Free MIT template · Paid [Nemo Korea Apify Actor](https://apify.com/evliya/kr-nemoapp-scraper).** At the example Starter rate of $2.70 per 1,000 results with zero start fee, 5 listings cost **$0.0135** (100 listings cost **$0.27/week**). Manual previews also incur Actor result charges.

[Workflow JSON](./workflow-kr-nemo-rent-watch.json) · [Publication kit](./PUBLISH_KIT.md) · [Offline checks](./test/verify_workflow.mjs)

## Start in three steps

1. **Import & connect.** Download [workflow-kr-nemo-rent-watch.json](./workflow-kr-nemo-rent-watch.json) and choose **… → Import from File** in n8n. Create one **Header Auth** credential with name `Authorization` and value `Bearer <APIFY_TOKEN>`. Select it on **Start KR**, **Poll KR**, and **Read KR**.
2. **Preview once.** Keep delivery nodes disabled, run **Manual preview**, and inspect **Build brief → Output → JSON**. In offline tests and standard n8n manual runs, previews skip snapshot writes and delivery branches.
3. **Configure & activate.** Edit **Watch settings** to choose one of the 17 supported Korean districts (or `all`), boolean `includeDetails`, and `maxItems` (1–200). Those fields are validated before any paid run starts. Enable desired outputs and activate for **Mondays at 08:00 Asia/Seoul**.

## Comparison rules & boundaries

- Matches listings strictly by `listingId`.
- Requires positive finite `knownMonthlyCostKrw` **and** positive finite `monthlyRentKrw` on both dates, matching explicit boolean `vatExcluded`, unchanged `feeDisclosure` (`disclosed` vs `undisclosed`), and exact component sum agreement.
- Deposits and key money remain outside monthly cost comparisons; `keyMoneyStatus: "not_listed"` never becomes zero.

## Optional delivery (isolated per-site variables)

All three delivery nodes ship **disabled**. Because n8n Variables are workspace-scoped, this workflow uses dedicated `WATCH_KR_*` variable names to isolate channels and recipients across Evliya Studio templates installed in the same n8n instance:

| Node | Credential | Non-secret n8n Variable | Output |
| --- | --- | --- | --- |
| Send to Slack | Slack API access token | `WATCH_KR_SLACK_CHANNEL` (channel ID) | Plain text brief |
| Send by email | SMTP credential | `WATCH_KR_FROM` and `WATCH_KR_TO` | Subject + plain text |
| POST report | Separate Header Auth for your receiver | `WATCH_KR_WEBHOOK_URL` (trusted HTTPS endpoint only) | Full JSON `report` |

Keep credentials in n8n Credentials only—never reuse your Apify token on a webhook receiver, never embed secrets in URLs, and enforce outbound SSRF / HTTPS allowlists at your n8n host network layer before enabling `POST report`. If your n8n plan does not include Variables, replace the expressions with fixed destinations in your private copy.

## Polling, snapshots and recovery

- **Start KR** runs asynchronously at 512 MB with a 600-second Actor timeout, HTTP retries off, and redirects disabled.
- Status polling checks the original `runId` every 15 seconds for up to 40 checks. `FAILED`, `TIMED-OUT`, `ABORTED`, HTTP errors, or missing/mismatched IDs stop execution without retrying. **Check Apify Runs before manually re-running** to reduce the risk of starting a duplicate paid run after a lost network response.
- **Zero-price batch protection:** If a run returns listings where zero rows have a usable positive primary price, the workflow stops before saving and preserves your previous valid weekly baseline.
- **Static data, retries, and concurrency limits:** `Save on schedule` persists one compact snapshot in `$getWorkflowStaticData('global').weekly` only on scheduled runs when execution finishes cleanly. Enable one delivery channel per workflow (or deduplicate downstream) and avoid concurrent runs; use an external database if you need multi-week history, multi-worker concurrency, or CRM status tracking.
- **Execution retention:** Saved n8n executions can retain raw HTTP payloads; restrict access and configure execution pruning on your n8n instance.

## Verification scope (offline logic tests vs live checks)

Run from the repository root with Node.js 18+ (no packages, network calls, or credentials required):

```sh
node test/verify_workflow.mjs
```

These 13 checks are **offline logic tests using mocked HTTP responses**. They do **not** verify live Apify API calls, live n8n runtime execution, crash/concurrency persistence, or live Slack/SMTP/Webhook delivery — verify those separately inside your own n8n instance.

## Use and disclosure

Evliya Studio maintains this free MIT template and the paid Apify Actor. Access to third-party websites and listing data rights are separate—review applicable platform terms, permissions, and privacy requirements before collecting, storing, or forwarding data.

## Optional implementation & debugging services

Need custom screening filters, Google Sheets integration with contacted-status tracking, or help debugging an existing Apify + n8n workflow? Evliya Studio offers fixed-scope asynchronous implementation services (without limiting this free MIT template): [evliya.cn/#services](https://evliya.cn/#services)

[More Evliya Studio Actors](https://apify.com/evliya) · Repository: https://github.com/Evliya1202/n8n-kr-nemo-rent-watch
