# Zeitkarte

Simple, free work-time tracking for your phone. Clock in and out with one tap, record your breaks, and always know how many hours you have worked. No account, no cloud: your data stays on your phone.

**Website:** https://zeitkarte.com

> **Status:** first public version. The website is at https://zeitkarte.com (German) and https://zeitkarte.com/en/ (English); the app is at https://zeitkarte.com/app/.

## The app

The simple, free Zeitkarte app runs in the browser and can be installed on the phone like a normal app.

- **Today:** clock in, start a break or lunch, back to work, finish the day; live clock and today's working time
- **Month:** every day with start, end, breaks and working time, with weekly and monthly totals
- **Edit days:** fix forgotten entries, mark vacation or sick days, add a note
- **Night shifts:** shifts that run past midnight are counted on the day they started
- **PDF timesheet:** send this month's timesheet by email or WhatsApp, or download it
- **Reminders:** break plan with reminders, "break is over" notice, and a "forgot to clock out?" reminder
- **Backup:** save all data as a file and load it again, for example on a new phone (backups from the Arbeitszeit app work too)
- **German and English**

### Install on Android

1. Open https://zeitkarte.com/app/ in Chrome.
2. Tap the three-dot menu, then **Install app** (or **Add to Home screen**).
3. Open Zeitkarte from its icon and tap **Turn on notifications** for break reminders.

## Files

| File | Purpose |
|---|---|
| `index.html` | Website home page in German |
| `en/index.html` | Website home page in English |
| `impressum/index.html` | Legal notice (Impressum, German) |
| `datenschutz/index.html` | Privacy policy (Datenschutzerklärung, German) |
| `assets/site.css` | Website styles |
| `assets/app-*.png`, `assets/app-*.webp` | App screenshots used on the website |
| `sitemap.xml`, `robots.txt` | Help search engines find the pages |
| `app/index.html` | The Zeitkarte app |
| `app/manifest.json`, `app/sw.js` | Make the app installable and let it work offline |
| `app/jspdf.umd.min.js`, `app/jspdf.plugin.autotable.min.js` | PDF libraries ([jsPDF](https://github.com/parallax/jsPDF), [jsPDF-AutoTable](https://github.com/simonbengtsson/jsPDF-AutoTable), MIT) |
| `app/icon-192.png`, `app/icon-512.png` | App icons |
| `CNAME` | Connects GitHub Pages to the domain `zeitkarte.com` |
| `logo.svg` | Main logo (green card with white Z clock) |
| `icon.svg`, `icon-192.png`, `icon-512.png` | App icon (white background, green Z clock) |
| `apple-touch-icon.png` | Home screen icon for iPhone and iPad |
| `favicon.svg`, `favicon-32.png` | Browser tab icon |

## Privacy

All app data is stored **only on your phone**. Nothing is sent to a server, and there is no account. If you uninstall the app or clear the browser data, your data is deleted, so save a backup regularly.

The pages load no external fonts, scripts, or trackers and set no cookies. It uses only the fonts already on your device. If you pick a language, that choice is saved only in your own browser.

## Changelog

- **Website 1.0.1:** contact email in the Impressum and Datenschutz pages changed to kontakt@zeitkarte.com
- **Website 1.0:** full website in German and English (features, how it works, privacy, price, FAQ), plus Impressum and Datenschutz pages; replaces the coming soon page.
- **App 1.0.1:** "Undo last entry" and "Edit day" buttons now sit side by side
- **App 1.0:** first version of the simple Zeitkarte app: Today page, month overview, day editing, night shifts, PDF timesheet, break reminders, backup and restore, German and English
- **English version:** DE/EN language switch; the page opens in German or English based on the browser language and remembers your choice
- **Coming soon page:** first version of zeitkarte.com with the new Zeitkarte logo, app icon, and favicon
