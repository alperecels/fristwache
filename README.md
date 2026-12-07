# fristwache

A small web app for keeping track of deadlines in German paperwork: residence permits, ID cards, tax returns, contract cancellations.

Missing one of these dates can cost a lot. I know people who went home on holiday and could not come back to Germany because their residence permit had expired in the meantime. fristwache is meant to make that harder to miss.

## How it works

Everything stays in your browser. There is no account, no server and no sync. After the page has loaded, the app makes no network requests at all, and the Content Security Policy (`connect-src 'none'`) tells the browser to block them if it ever tried.

You can export your entries as JSON to back them up, and as an `.ics` file to put reminders in your own calendar.

## Planned templates

- Aufenthaltstitel
- eAT (electronic residence permit card)
- Personalausweis and Reisepass
- Steuererklärung
- TÜV / HU
- Kfz-Versicherung
- Electricity contract
- Internet contract
- Mobile contract
- Gym membership

Each template will link to the official source for its rules. fristwache only reminds you of dates. It is not legal advice, so always check the source.

## Status

Early development. Nothing is usable yet.

## Licence

GPL-3.0. See [LICENSE](LICENSE).
