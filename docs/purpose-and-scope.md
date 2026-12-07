# Purpose and scope

## The problem

In Germany, being on time matters, and so do deadlines set by the authorities. Missing one can have serious consequences. Some people I know went to their home country on holiday and could not come back, because their residence permit expired while they were away.

Most of these dates are known months or years in advance. They are printed on a card or written in a contract, and then forgotten.

## Who it is for

Anyone living in Germany. Some templates only apply to certain people (a residence permit, for example), so the app lets you hide the ones that do not concern you. It does not ask for any personal details to do this.

## In scope

The first version has ten templates of three kinds.

Documents that expire:

- Aufenthaltstitel
- eAT (electronic residence permit card)
- Personalausweis and Reisepass

Deadlines that come back every year or every few years:

- Steuererklärung
- TÜV / HU

Contracts with a cancellation period:

- Kfz-Versicherung
- Electricity
- Internet
- Mobile phone
- Gym membership

You can also export your entries as JSON for backup, and as an `.ics` file for your own calendar.

## Out of scope

- User accounts and login
- Sync between devices
- Servers or cloud backup
- Analytics or error reporting
- Legal advice. The app reminds you of dates; it does not promise that a date is correct.
- Connecting to official appointment systems, such as an Ausländerbehörde's online booking

## No data leaves the browser

After the first load, the app makes no network requests. That rules out web fonts, CDNs, icon libraries and update checks. The page sets a Content Security Policy with `connect-src 'none'`, so the browser blocks any request even if one were added by mistake.
