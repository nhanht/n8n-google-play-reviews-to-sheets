# Send low-star Google Play reviews to Google Sheets with n8n

[Download the workflow and examples](https://github.com/nhanht/n8n-google-play-reviews-to-sheets/archive/refs/heads/main.zip) · [Workflow JSON](workflow.json) · [Example input for Apify](google-play.json)

A support team can assign a review in Sheets and mark it Done. If the same webhook arrives again, n8n updates the review in place and keeps the team's edits. The key is `reviewId`. Each tab covers one Android app.

The template is free to use. The five sample requests use fictional reviews and work without Apify. For live data, we built the paid [Buddy4U Google Play Reviews Scraper](https://apify.com/buddy4u/google-play-reviews-scraper). It costs $0.10 per 1,000 reviews at publication. Check current pricing and platform fees before running it.

## Try the same review twice

You need n8n with a Google Sheets OAuth2 connection and a spreadsheet you can edit. We tested the workflow on n8n 3.7.4.

1. Unzip the download. Create an empty tab called **Reviews** in a test spreadsheet. Leave row 1 blank. The first matching batch creates all 11 headers.
2. In n8n, choose **Import from File** and select **workflow.json**. Leave the workflow unpublished. In **Apify POST**, replace the placeholder path with a fresh random UUID. Keep the URL private.
3. Open **Sheet settings**. Paste the spreadsheet ID between `/d/` and `/edit` in the sheet URL into **spreadsheetId**. Keep **tab** set to Reviews.
4. Select the same Google Sheets OAuth2 credential in **Read Reviews**, **Write headers** and **Upsert reviews**. Leave the expressions and RAW cell formatting in place. Keep `com.whatsapp` in **Event** for the examples.
5. In **Apify POST**, click **Listen for Test Event** and copy the Test URL. In Bash or Zsh, open the unzipped folder containing this README. Paste the block below, then paste the URL at the prompt and press Enter. The URL stays hidden as you type.

```bash
(
  printf 'Test URL: '
  read -rs TEST_URL
  printf '\n'
  curl --fail --silent --show-error -H 'Content-Type: application/json' \
    --data-binary @demo/01-matched.json "$TEST_URL"
)
```

Check the sheet after n8n finishes. The HTTP response only confirms receipt. Change the first row's status to Done and enter QA in owner. Click **Listen for Test Event** again, then repeat the command using `demo/02-replay.json` and the current Test URL.

| reviewId | rating | text (excerpt) | status | owner |
|---|---|---|---|---|
| demo-001 | 1 | After the update my voice notes freeze at 99%… | Done | QA |
| demo-002 | 2 | =1+1 is what I typed… | New | |

You should still have two data rows. The second review should start with the literal text `=1+1`. If headers are missing or out of order on a populated tab, compare row 1 with [headers.csv](headers.csv) or switch to an empty tab. The workflow stops on repeated IDs.

## Three more test cases

Listen again for each file. Replace the filename in the command above.

| File | Expected result |
|---|---|
| [03-empty.json](demo/03-empty.json) | No match. The Event node stops before reading the sheet. |
| [04-failed.json](demo/04-failed.json) | An intentional runFailed error. No partial reviews written. |
| [05-overflow.json](demo/05-overflow.json) | 12 matches, 10 included. The first two IDs overlap the first example. Expect 10 rows in total. The dataset link is fictional. |

## Connect a live app

1. Choose a fresh tab for live reviews in **Sheet settings**. Set the app ID in **Event** to the package name you want to monitor.
2. Use an n8n instance reachable from Apify over HTTPS. The webhook relies on its private URL and does not verify signatures. Anyone with that URL could submit rows. Restrict access to the sheet and execution data. Rotate the path if exposed.
3. Publish the workflow. Copy the Production URL to the Actor's **alertWebhookUrl** secret field. Use [google-play.json](google-play.json) as the starting input. Replace the sample app with the same package as **Event**, keep the alert ratings at 1 and 2, and pick a unique **stateName** for this schedule.
4. Start one run. Check **OUTPUT → alert**, the n8n execution and the sheet. A successful run with no matching reviews leaves the sheet unchanged. Keep the state name for later runs. Turn off **alertAlways** to skip empty summaries.

The webhook includes up to 10 matching reviews per run. **missingReviews** repeats the shortfall for that batch on each row. Do not sum it. Use **runHint** to find the dataset by UTC time. Only enable **alertDatasetLink** if everyone with access may read the entire dataset, including other ratings.

The workflow reads the whole tab each time. Use a small queue and avoid overlapping runs. Raise the sample limit of 20 if more than 20 reviews can arrive between runs. For a full export, use the Actor dataset.
