# China visa rules by passport (open data)

Which ordinary passports can enter **mainland China without a visa**, under which policy, and until when. One row per passport (194), checked daily against official Chinese sources.

**Rules last changed 2026-09-29.** This copy was checked against the official sources on 2026-10-22; the live answers for every passport, in 10 languages, and the latest check date are at **[chinavisacheck.com](https://chinavisacheck.com/china-visa/)**

| Policy | Countries | Stay | Notes |
|---|---|---|---|
| 30-day unilateral visa-free entry | 50 | 30 days | Most valid until 2026-12-31; Russia until 2027-12-31; Brunei no end date |
| Mutual visa exemption | 29 | usually 30 days per entry | Bilateral agreements |
| 240-hour visa-free transit | 57 | 10 days | Onward ticket to a third country; 65 ports in 24 provinces |
| Hainan 30-day visa-free | 61 | 30 days | Hainan Province only |
| 24-hour airside transit | all | 24 hours | Stay in the airport transit area |

Visa-free entry covers tourism, business, visiting family and friends, exchange visits and transit. It never covers work, study or journalism, and stays over 30 days need a visa.

## Files

- [`data/china-visa-by-passport.csv`](data/china-visa-by-passport.csv): one row per passport: `country, iso2, visa_free_30_days, basis, valid_until, transit_240_hour, hainan_30_day, airside_transit_24_hour, page`
- [`data/china-visa-rules.json`](data/china-visa-rules.json): the same rules grouped by policy, with sources (also served at https://chinavisacheck.com/data/china-visa-rules.json)
- Plain-text summary of every passport: https://chinavisacheck.com/llms-full.txt
- The same two files on Kaggle: https://www.kaggle.com/datasets/oliverchenchen/china-visa-rules-by-passport

## Use it as an API

A free JSON API, version 1. No key, no sign-up, HTTPS only, CORS open (`Access-Control-Allow-Origin: *`), answers cached for an hour. The verdicts come from the same code as the site. OpenAPI description: https://chinavisacheck.com/api/v1/openapi.json

| Endpoint | What it returns |
|---|---|
| `GET /api/v1/passports` | Every passport (194) with its routes. Filter with `policy=unilateral_30_day`, `mutual_exemption`, `visa_free_30_days`, `transit_240_hour` or `hainan_30_day`. |
| `GET /api/v1/passports/{iso2}` | One passport, e.g. `/api/v1/passports/JP`. |
| `GET /api/v1/check` | The verdict for a trip: `passport` (ISO code, required), `days` (1–365, required), `purpose` (tourism, business, family, exchange, transit, work, study, journalism; default tourism), `onward` (true = confirmed ticket to a third country or region), `hainan` (true = staying only in Hainan), `date` (day of entry, YYYY-MM-DD; default today). |

Every endpoint takes `lang` (en, zh, tc, ko, ja, ru, es, de, fr, ar) for country names, the one-line answer, the page link and the verdict texts. A passport carries `visa_free_30_days`, `basis` (unilateral or mutual), `valid_until` (null = no end date), `transit_240_hour`, `hainan_30_day`, `answer` and `page`. A check returns `result` (visa_free, visa_required or not_decided), `route`, `reason`, `label` and `explanation`. Errors are `{"error": {"code", "message"}}` with status 400 or 404.

```sh
# A Japanese passport, 14 days of tourism from 10 November 2026, answer in Japanese
curl -s "https://chinavisacheck.com/api/v1/check?passport=JP&days=14&date=2026-11-10&lang=ja"
# Every passport that can use 240-hour transit
curl -s "https://chinavisacheck.com/api/v1/passports?policy=transit_240_hour" | jq -r '.passports[].country'
```

The whole rule set is also one static file, https://chinavisacheck.com/data/china-visa-rules.json (`last_changed`, `last_verified`, the countries of each policy with ISO codes, `decision_2027`, `sources`), and one CSV row per passport, https://chinavisacheck.com/data/china-visa-by-passport.csv.

## Official sources

- https://cs.mfa.gov.cn/lh/lhqz_149493/cjwd/
- https://ca.china-embassy.gov.cn/lsyw/lszj/mqzc00/gbrjmq00/202501/t20250116_11535148.htm
- https://www.news.cn/20260820/5dc69b0a18a942f1aedc927f700b4deb/c.html
- https://cs.mfa.gov.cn/lh/lhqz_149493/list/
- https://en.nia.gov.cn/n147418/n147463/c183390/content.html

Rules change; the 30-day list is due to expire on 2026-12-31 unless China extends it. Check the date above, or the live answer at [chinavisacheck.com](https://chinavisacheck.com/china-visa/), before relying on a row. Not legal advice; not a government source.

## Show the answer on your own site

A free checker for any website: visitors pick their passport and see whether they need a visa for China. It is served from chinavisacheck.com, so it follows the rules when they change. No sign-up, no ads, no cookies. Paste this where your site takes HTML (WordPress, Wix, Squarespace, Webflow, Shopify, Blogger, Google Sites):

```html
<iframe src="https://chinavisacheck.com/china-visa/embed" title="China Visa Check" width="100%" height="320" style="border:0;max-width:520px" loading="lazy"></iframe>
<script>addEventListener("message",function(e){if(e.origin==="https://chinavisacheck.com"&&e.data&&e.data.cvcH)document.querySelectorAll('iframe[src^="https://chinavisacheck.com/"]').forEach(function(f){if(f.contentWindow===e.source)f.style.height=e.data.cvcH+"px"})})</script>
<p><a href="https://chinavisacheck.com/china-visa/">China Visa Check</a></p>
```

Language, starting passport and light or dark colours: [settings and preview](https://chinavisacheck.com/china-visa/embed-widget). Code and examples: [china-visa-widget](https://github.com/chematecc/china-visa-widget).

## Licence

[CC BY 4.0](LICENSE). Credit: **China Visa Check (chinavisacheck.com)**, published by OttoLux.
