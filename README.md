# Google Play App Details Scraper: export to CSV or JSON with Python, Node.js or curl

Google Play scraper for app details: title, developer, rating, ratings count, installs, price, genre, content rating, last update, version and icon for any list of package names or Play Store links.

This repository has ready scripts for the [Google Play App Details Scraper: Installs, Ratings](https://apify.com/v0iddo/google-play-scraper) Actor on Apify. The Actor does the
fetching, paging and cleaning; the scripts here run it with your input and save the results as a CSV or JSON file.

## Quick start

1. Create an Apify account and copy your API token from
   [Console > Settings > Integrations](https://console.apify.com/settings/integrations).
2. Install the client and run the script with the example input:

```bash
pip install "apify-client>=2"
export APIFY_TOKEN=your_token
python run.py input.json -o results.csv --max-items 50
```

Edit `input.json` for your own run. You can also run the Actor in the browser on its
[Apify page](https://apify.com/v0iddo/google-play-scraper), schedule it there, and connect its output to Google Sheets, Slack, Zapier or Make.

## Input

The example input (`input.json`):

```json
{
  "apps": [
    "com.whatsapp",
    "com.spotify.music",
    "com.duolingo",
    "com.budget.tracker_app",
    "com.google.android.apps.maps"
  ],
  "maxItems": 20
}
```

| Field | Type | What it does |
| --- | --- | --- |
| `apps` | array | Package names (com.whatsapp) or Play Store links (https://play.google.com/store/apps/details?id=com.whatsapp). |
| `language` | string | Interface language code such as en, de, es, pt-BR. |
| `country` | string | Two-letter Play Store country code such as us, gb, de. |
| `maxItems` | integer | The run stops after this many result rows. |

## Output

One row per result. A real row from a run of the example input (more in
[`examples/sample-output.json`](examples/sample-output.json)):

```json
{
  "appId": "com.whatsapp",
  "title": "WhatsApp",
  "developer": "WhatsApp LLC",
  "developerId": "WhatsApp LLC",
  "rating": 4.64,
  "ratingsCount": 249267137,
  "reviewsCount": 1932027,
  "installs": "10,000,000,000+",
  "minInstalls": 10000000000,
  "price": 0,
  "currency": "USD",
  "free": true,
  "genre": "Communication",
  "genreId": "COMMUNICATION",
  "contentRating": "Everyone",
  "released": "2010-10-18",
  "updated": "2026-12-05T03:44:03Z",
  "version": null,
  "summary": "Simple. Reliable. Private.",
  "description": "WhatsApp from Meta is a FREE messaging and video calling app. It’s used by over 2B people in more than 180 countries. It’s simple, reliable, and private, so you can easily keep in touch with your friends and family. WhatsApp works across mobile and desktop even on slow connect...",
  "developerWebsite": "http://www.whatsapp.com/",
  "icon": "https://play-lh.googleusercontent.com/Gqxk4T0uZsDwFp07DE-508hkyvcNmgFuRwPiwTEfF7D7OzGv1FdHDzEyMxNsSBZLOJlGpe3ULvVM2RgrRAlBqA",
  "url": "https://play.google.com/store/apps/details?id=com.whatsapp"
}
```

Fields: `appId`, `title`, `developer`, `developerId`, `rating`, `ratingsCount`, `reviewsCount`, `installs`, `minInstalls`, `price`, `currency`, `free`, `genre`, `genreId`, `contentRating`, `released`, `updated`, `version`, `summary`, `description`, `developerWebsite`, `icon`, `url`.

## Node.js

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('v0iddo/google-play-scraper').call({"apps": ["com.whatsapp", "com.spotify.music", "com.duolingo", "com.budget.tracker_app", "com.google.android.apps.maps"], "maxItems": 20});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
```

Full example: [`examples/node/run.mjs`](examples/node/run.mjs).

## Any language: one HTTP request

```bash
curl -X POST "https://api.apify.com/v2/acts/v0iddo~google-play-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"apps": ["com.whatsapp", "com.spotify.music", "com.duolingo", "com.budget.tracker_app", "com.google.android.apps.maps"], "maxItems": 20}'
```

The response is the JSON array of results.

## Cost

The Actor is paid per result: **$0.17 per 1,000 results**, nothing per run. `maxItems` caps the rows, and so the cost, of one run. A new Apify account gets $5 of platform credit every month.

## License

MIT for the code in this repository. Made by [vøiddo](https://voiddo.com/?src=gh).
