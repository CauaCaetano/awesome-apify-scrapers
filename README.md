# Apify Scrapers by bluerose-data: real sample output

Real output from each of our Apify Actors, so you can see the exact fields before you run anything.
Every file in [`samples/`](samples/) is the first 5 items of an actual cloud run, with long text fields cut to 400 characters. Nothing is mocked.

All Actors are pay-per-result: you pay only for items you get, from about US$0.50 per 1,000 results.

## Lead generation

| Actor | What you get | Sample |
|---|---|---|
| [Shopify Store Leads](https://apify.com/bluerose-data/shopify-store-leads) | Store name, location, currency, product and price ranges, emails, phones, socials, installed apps and tech stack | [shopify-store-leads.json](samples/shopify-store-leads.json) |
| Tiendanube & Nuvemshop Store Leads (in review, live soon) | Latin American stores: emails, phones, WhatsApp, Instagram, Meta Pixel and GA4 IDs, tools in use | [tiendanube-leads.json](samples/tiendanube-leads.json) |
| [LinkedIn Ad Library](https://apify.com/bluerose-data/linkedin-ad-library) | Ads a company runs on LinkedIn: headline, creative text, format, images, who paid, targeting | [linkedin-ad-library.json](samples/linkedin-ad-library.json), [competitor ads CSV](samples/linkedin-competitor-ads-sample.csv) |

## Jobs and hiring signals

| Actor | What you get | Sample |
|---|---|---|
| [New Jobs Feed](https://apify.com/bluerose-data/new-jobs-feed) | Fresh postings from Greenhouse, Lever and Ashby boards, with salary when published | [new-jobs-feed.json](samples/new-jobs-feed.json) |
| Remote Jobs Aggregator (in review, live soon) | One deduplicated feed from 6 remote job boards | [remote-jobs-aggregator.json](samples/remote-jobs-aggregator.json) |
| Wellfound Jobs (in review, live soon) | Startup jobs with salary, company stage and size, recent funding, top investors, YC flag | [wellfound-jobs.json](samples/wellfound-jobs.json) |

## App reviews

| Actor | What you get | Sample |
|---|---|---|
| [App Store Reviews](https://apify.com/bluerose-data/app-store-reviews) | Reviews for any iOS app in 150+ countries: rating, title, text, version, date | [app-store-reviews.json](samples/app-store-reviews.json) |
| [Google Play Reviews](https://apify.com/bluerose-data/google-play-reviews) | Reviews for any Android app, any country and language, with developer replies | [google-play-reviews.json](samples/google-play-reviews.json) |

Some Actors in this list are still going through publication on the Apify Store. If a link does not open yet, check back in a day.

## Done-for-you audits

Prefer a finished report to raw data?

- [WCAG accessibility audit with a fix report](https://www.fiverr.com/endymion_ia/scan-your-website-for-wcag-accessibility-issues-and-send-a-fix-report): every issue on your pages, why it matters, and the code change that fixes it. From $10. See a real, anonymized [sample report (PDF)](samples/wcag-audit-sample.pdf) from a small HVAC business site.
- [Shopify store audit with a PDF report](https://www.fiverr.com/endymion_ia/audit-your-shopify-store-speed-apps-and-product-pages-with-a-pdf-report): speed, apps and product pages. From $10. See a real, anonymized [sample report (PDF)](samples/shopify-audit-sample.pdf) from a small jewelry store.
- [Custom scraping: a clean lead list in CSV within 24 hours](https://www.fiverr.com/endymion_ia/make-5-short-kinetic-text-videos-for-tiktok-reels-or-shorts): send the site or directory and the fields you need; you get a deduplicated CSV, built with the same Actors listed above. From $30 for 300 rows.

## Run any of them from code

Each Actor works from the Apify API, so you can pull results straight into a script, a spreadsheet or n8n/Make/Zapier. One call runs the Actor and returns the items as JSON:

```bash
curl -X POST "https://api.apify.com/v2/acts/bluerose-data~google-play-reviews/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"apps": ["https://play.google.com/store/apps/details?id=com.duolingo"], "countries": ["us"], "maxReviewsPerApp": 50}'
```

Swap the Actor name (`shopify-store-leads`, `app-store-reviews`, `linkedin-ad-library`, `new-jobs-feed`) and the input. Each Actor page in the Store lists its input fields.

## Questions or a field you need?

Open an issue here or on the Actor's page in the Apify Store. We usually reply within a day.
