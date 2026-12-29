# Free n8n workflows for three Apify Actors

Three ready-to-import n8n workflows. Each one calls an Apify Actor on a schedule, keeps only new results, writes them to Google Sheets, and sends Slack alerts.

| Workflow | File | Actor |
|---|---|---|
| YouTube Channel Monitor + Transcripts + AI Summary | [workflows/youtube-channel-monitor-n8n-workflow.json](workflows/youtube-channel-monitor-n8n-workflow.json) | [mythorath/youtube-channel-monitor-transcripts](https://apify.com/mythorath/youtube-channel-monitor-transcripts) |
| Daily Building Permit Leads | [workflows/daily-building-permit-leads-workflow.json](workflows/daily-building-permit-leads-workflow.json) | [mythorath/building-permits-enriched](https://apify.com/mythorath/building-permits-enriched) |
| Daily Pre-Opening Business Leads | [workflows/daily-pre-opening-business-leads-workflow.json](workflows/daily-pre-opening-business-leads-workflow.json) | [mythorath/pre-opening-business-leads](https://apify.com/mythorath/pre-opening-business-leads) |

## Free workflows, paid runs

**The workflows are free** (MIT license, see [LICENSE](LICENSE)). **Running the Actors costs money.** Each Actor uses Apify pay-per-event pricing and is billed to your own Apify account. The YouTube workflow also calls OpenAI, which OpenAI bills separately. Prices below are the Apify free-plan prices checked on Dec 26, 2026; paid Apify plans get lower per-event prices.

All three workflows use only built-in n8n nodes, so no community nodes are needed. They were imported and tested on n8n 2.50.20.

## Common setup

1. In n8n, create a new workflow, open the **...** menu, choose **Import from File**, and pick one of the JSON files. You can also paste the JSON onto the canvas.
2. Create the Apify credential:
   - Get your token from [Apify Console > Settings > API & Integrations](https://console.apify.com/settings/integrations).
   - In the Apify HTTP Request node, set **Authentication** to **Generic Credential Type > Header Auth** if it isn't already, and create a new credential.
   - Credential **Name**: `Authorization`
   - Credential **Value**: `Bearer <your Apify API token>` (include the word `Bearer` and a space).
   - The exported workflows refer to this credential as `Apify API token (Header Auth)`. Pick yours after import.
3. Edit **Workflow Settings** (an Edit Fields node near the start) to change inputs. You don't need to edit JSON.
4. In the Google Sheets node, choose your Google credential, spreadsheet and tab, and add the header row listed for that workflow.
5. In the Slack node, choose your Slack credential and channel.
6. Click **Execute workflow** to test, then publish the workflow so the schedule runs.

The tokens are stored in n8n credentials, not in node parameters.

---

## 1. YouTube Channel Monitor + Transcripts + AI Summary

Every 6 hours:

1. **Workflow Settings** supplies the channel list (`@handles`, `UC...` channel IDs or channel URLs), limits and the outlier threshold.
2. **Fetch New Videos and Transcripts (Apify)** runs the Actor with `onlyNewSinceLastRun: true`. The Actor remembers the video IDs it already returned, so later runs only return new uploads.
3. **Has New Videos?** ends the run when nothing is new, so quiet runs make no OpenAI calls.
4. **Summarize Transcript (OpenAI)** summarizes each new video's transcript with `gpt-6-luna` (with reasoning disabled for this short summarization task). If a video has no transcript, the description is used. If OpenAI fails for a video, the row is still saved with `Summary unavailable (OpenAI request failed)`.
5. **Build Sheet Row** combines the video data and the summary.
6. **Append Video to Google Sheets** adds one row per new video. **Is Outlier?** sends **Slack: Outlier Alert** for videos whose views are at least `outlierThreshold` times the channel's recent median (default 2).

**Migration for existing imports (December 29, 2026):** OpenAI retires `gpt-4o-mini` on January 14, 2027. Existing imports do not update automatically. In the OpenAI HTTP node's JSON body, change the model to `gpt-6-luna`, remove `temperature`, and set `reasoning_effort: 'none'`, or re-import the updated template and reconnect credentials. The new request was smoke-tested with synthetic transcript and description-only inputs; no live Apify, Sheets, or Slack runs were performed for this update.

OpenAI credential: create a second **Header Auth** credential with Name `Authorization` and Value `Bearer <your OpenAI API key>`, and select it in **Summarize Transcript (OpenAI)**. You can also replace that node with another LLM node; keep **Build Sheet Row** reading the video data from **Has New Videos?**.

Google Sheets tab `Videos`, header row:
`publishedAt, channelName, title, videoUrl, views, channelMedianViews, outlierRatio, isOutlier, transcriptStatus, transcriptWordCount, aiSummary`

Cost per run on the free Apify plan: $1.50 per 1,000 videos returned, plus $3.00 per 1,000 transcripts successfully returned (videos without a transcript aren't charged for one), plus $0.00005 per Actor start. For example, 25 new videos with transcripts cost about $0.11, plus OpenAI usage. Runs with no new videos return no rows.

Limits:
- Channel discovery uses YouTube's public RSS feeds, which list recent uploads only (about the latest 15 per channel). Checking every 6 hours is enough for normal upload rates.
- Fresh uploads sometimes have no captions yet. Those rows have a `transcriptStatus` other than `ok`.
- Transcripts are fetched through Apify Proxy (residential), which is included in the Actor input.

## 2. Daily Building Permit Leads

Every day at 8:00 AM:

1. **Workflow Settings** supplies the cities and filters. Defaults: Seattle, NYC, Austin and Miami-Dade, last 7 days, up to 100 leads, owner-builders excluded, minimum lead score 40.
2. **Fetch Permit Leads (Apify)** runs the Actor with `onlyNewSinceLastRun: true`, so each run only returns permits it hasn't returned before. Where a public license board has the contractor, the Actor adds license status, license number and phone.
3. **Has Phone and Score >= 50?** keeps callable leads. The rest go to **Other Leads (no phone or score < 50)**.
4. **Map CRM Columns** produces clean columns.
5. **Append Leads to Google Sheets** saves the callable leads, and **Slack: Hot Lead Alert** posts each lead with `leadTier` = `hot` (score 70+).

Google Sheets tab `Leads`, header row:
`city, state, permitNumber, issuedDate, address, valuation, tradeTags, leadScore, leadTier, contractorName, bestPhone, licenseStatus, licenseNumber, description`

Valid city slugs: `seattle-wa, nyc-ny, austin-tx, dallas-tx, chicago-il, san-francisco-ca, los-angeles-ca, miami-dade-fl, philadelphia-pa, new-orleans-la, cincinnati-oh, denver-co, san-jose-ca, nashville-tn, marin-county-ca`.

Cost on the free Apify plan: $4 per 1,000 permit leads, plus $4 per 1,000 leads matched to an external license board, plus $0.00005 per Actor start. 100 leads cost about $0.40 to $0.80. With `onlyNewSinceLastRun`, you pay only for permits not returned before.

Limits: license-board lookups cover Seattle, NYC, Austin, Dallas and Chicago. Miami-Dade phone and license numbers come from the permit itself. To clear the saved list of seen permits, add `"resetState": true` to the Actor input in the Apify node for one run.

## 3. Daily Pre-Opening Business Leads

Every day at 7:00 AM:

1. **Workflow Settings** supplies the preset and filters. Defaults: preset `pre_opening_all`, lookback 7 days, future window 120 days, up to 25 leads per source and 150 total.
2. **Fetch New Business Leads (Apify)** runs the Actor with `onlyNewSinceLastRun: true`, so each run only returns leads it hasn't returned before.
3. **Has New Leads?** ends the run when nothing is new.
4. **Pre-Opening or Pending?** keeps leads whose `openingStage` is `pre-opening` or `pending-application`. Newly licensed businesses go to **Newly Licensed Leads**.
5. **Map Lead Columns** produces clean columns, and **Append Leads to Google Sheets** saves them.
6. **Build Slack Digest** combines the kept leads into one message (up to 20 lines, plus a count of the rest), and **Slack: Daily Digest** posts it.

Google Sheets tab `Leads`, header row:
`businessName, dbaName, openingStage, expectedOpenDate, daysUntilOpening, issuedDate, phone, address, city, state, zip, industryCategory, licenseType, licenseStatus, leadScore, leadTier, leadReasons, source, sourceUrl`

Presets: `pre_opening_all` (default), `sales_ready_phones`, `liquor_and_hospitality`, `all_sources`, `custom`. With `custom`, add a `sources` list to the Actor input in the Apify node. Source slugs: `tx-sales-tax, tx-tabc-pending, ny-sla-pending, ny-sla-active, or-olcc, seattle-wa, nyc-dcwp, new-orleans-la, orlando-fl, los-angeles-ca, san-francisco-ca, chicago-il, norfolk-va`.

Cost on the free Apify plan: $4 per 1,000 leads returned, plus $0.00005 per Actor start. A run that returns 150 leads costs about $0.60. Set `preOpeningOnly` to true in **Workflow Settings** if you don't want newly licensed leads returned (and charged).

Limits: the state feeds (Texas sales-tax permits and the Texas, New York and Oregon liquor boards) don't publish phone numbers. Phones mostly come from the city license feeds (Seattle, NYC DCWP, New Orleans, and partly Orlando). The workflow uses its own dedup store name, `pre-opening-leads-n8n`, so it doesn't share "seen" state with other runs of the Actor. Add `"resetState": true` to the Actor input for one run to start over.

---

## Notes for all workflows

- When the Actor returns no items, the HTTP Request node outputs nothing, so the rest of the workflow simply doesn't run. Nothing is written and no Slack message is sent.
- If the Apify call fails (for example, a wrong token), the execution stops with an error and nothing is written.
- The Apify calls use the synchronous run endpoint, which waits up to 300 seconds. The HTTP Request timeout is set to 300 seconds.
- Schedule times use the workflow's timezone (Settings > Timezone).

## Disclosure

These workflows were built by the developer of the three Apify Actors they call. The workflows are free; running the Actors is billed by Apify.

## License

The workflow JSON files and documentation in this repository are released under the MIT License. This license covers only these workflow templates and docs, not the Apify Actors themselves.
