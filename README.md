# Duck Log

Phone page for logging hunts to the **CR_Duck_fact** Google Form / Sheet.

- Tap + / − per species. The total is calculated for you.
- Pick the spot, time of day and who hunted. The spot and hunters are remembered on your phone.
- The hunt date defaults to today. Change it at the top to log an earlier hunt.
- Weather is attached automatically: the average for the hunt date and time window (Morning 5–10a, Middle 10a–2p, Afternoon 2–6p) from station **KTNALAMO24**, with sky cover from Open-Meteo. If the station has no data for that date, Open-Meteo fills in.

**Add to home screen:** open the page in Safari → Share → Add to Home Screen.

## How it works
- `index.html` posts straight to the Google Form's `formResponse` URL. Entry IDs live in `E` and `SPECIES` at the top of the script. If you add, rename or delete a form question, update those.
- Station weather comes from `https://crockett-prog.github.io/Weather/data/pws/wx_hourly.json`. The **Weather** repo's hourly workflow builds that file with `scripts/wx_archive.py`. It uses the `WU_API_KEY` secret there, so no key is in this page. That archive keeps about 400 days of hourly readings.
