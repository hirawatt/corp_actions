# NSE Corporate Actions → Discord

Pulls Indian-market corporate actions and related filings from NSE, formats them as readable ASCII tables and pushes them to Discord webhooks. Built to run on a schedule, so the day's actions land in a channel before market open.

![Python](https://img.shields.io/badge/python-3.x-3776AB)
![Discord](https://img.shields.io/badge/Discord-webhook-5865F2)
![License](https://img.shields.io/badge/license-MIT-green)

## What it fetches

From `https://www1.nseindia.com/corporates/datafiles/`:

| File | Content |
| --- | --- |
| `AN_LATEST_ANNOUNCED.csv` | Latest announcements |
| `CA_TODAY.csv` | Corporate actions for today |
| `AN_NAV_LATEST_ANNOUNCED.csv` | Daily buybacks |
| `LatestShareholdings.csv` | Shareholding patterns |
| `pref_shares.csv` | Preference shares |
| `AN_LATEST_ANNOUNCED_ACQUISITION.csv` | Acquisitions |
| `AN_LATEST_ANNOUNCED_DEMERGER.csv` | Demergers |
| `AN_LATEST_ANNOUNCED_OPEN_OFFER.csv` | Open offers |
| `AN_LATEST_ANNOUNCED_SCHEME_OF_ARRANGEMENT.csv` | Schemes of arrangement |

It also has helpers for NSE name-change / symbol-change files.

## How it works

```
NSE data files ──► pandas ──► tabulate (ASCII grid) ──► Discord webhook
                                                     └─► optional Streamlit viewer
```

`main.py` downloads each CSV, saves a copy under `data/`, renders it as a grid, and posts it to the configured webhook. `streamlit_app.py` shows the same output in a browser.

## Setup

```bash
git clone https://github.com/hirawatt/corp_actions.git
cd corp_actions
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

Create a `.env` file:

```env
discord_webhook_url=...
discord_webhook_url_nse=...
discord_webhook_url_bse=...
```

Run it:

```bash
python3 main.py
# or view in the browser
streamlit run streamlit_app.py
```

## Schedule it

```cron
0 19 * * * /usr/bin/python3 /path/to/corp_actions/main.py
```

Add with `crontab -e`, verify with `crontab -l`.

## Caveats

- Discord caps webhook payloads (~2,000 characters); large filings will not fit in one message. Truncate, split or attach a file instead.
- NSE changes its endpoints and blocks some clients; `requests` calls may need headers, retries or a session warm-up.
- The code pins older pandas (1.0.x) and uses `DataFrame.append`, removed in pandas 2. Bump versions and switch to `pd.concat` before modernising.

## Data sources

- <https://www1.nseindia.com/corporates/corporateHome.html>
- <https://www.nseindia.com/all-reports>

## License

MIT — see [LICENSE](LICENSE).
