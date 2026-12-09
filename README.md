# SchoolDay
A mobile-first, no-account school planner. Data is saved locally in the browser, not on a server. Start with Classes or Add work; add parent numbers in Parents > Setup. Save & text parents or use Parents to compose a daily summary. The phone's messaging app requires manual Send; if prefill or multiple recipients are unsupported, copy the update and paste into a group conversation.

## GitHub Pages / hosting
In Settings > Pages, deploy from the main branch / root. Once the site is available, open it on the student's phone in Safari and use Share > Add to Home Screen (or the equivalent browser install option). The service worker caches the app after first successful load for offline use. Do not put phone numbers or personal school data in the repository. These are entered on the device only.

## Backups
Settings > Export backup stores school and parent data in a JSON file; keep it private. Import replaces existing local data. Browser storage can be cleared, and the app does not sync between devices. Parents receive text updates, not a shared live dashboard. No paid SMS service or credentials are included.
