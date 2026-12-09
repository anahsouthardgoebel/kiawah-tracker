# Kiawah Race Tracker

Static Progressive Web App. No backend, accounts or API keys required.

## Deploy with GitHub Pages
1. Create a new public repository on GitHub (for example kiawah-tracker).
2. Unzip the package and upload all files in this directory to the repository root (index.html must be at root).
3. In the repository, go to Settings > Pages. Under Build and deployment choose Deploy from a branch, main, /(root), then Save.
4. When GitHub displays the published HTTPS URL, open it on your iPhone in Safari.
5. Tap Share > Add to Home Screen. Open the installed app while online. In Settings check that the offline cache is active. Turn on airplane mode, reopen, and verify the schedule/map load before race day.

## Azure Static Web Apps
Alternatively deploy these static files as the app root with no build step, no API, and no output folder. Ensure HTTPS. GitHub Pages is sufficient for this single-user use case.

## Race day
Default starts: 8:02 AM Eastern for both, Dad 9:40/mi. Dad mile 11 is excluded. Dad mile 21 is skipped by default; restore in Schedule if desired. Use Settings to change each start or press Now as each crosses. Record arrival at a checkpoint (or manually enter a clock time). Future forecasts for that runner update based on elapsed pace, or select delay-only mode to preserve planned pace. Skip any missed checkpoint; restore if needed. The upcoming schedule is sorted by clock time. Local storage saves on this device. Export JSON backup via Settings. Reset before the race if you have entered trial times.

## Limits
Manual tracking only. Map is a reference illustration, not verified navigation or a live route. Travel windows are differences between projected arrivals less your buffer, not cycling ETAs. Check race-day access and obey race officials. Projections assume remaining planned pacing profile scaled by observed cumulative pace (or unchanged in delay-only mode). Offline caching requires first loading the hosted HTTPS site. Local storage is device/browser-specific and can be cleared by the OS. The forecast logic and JS syntax were tested; iPhone installation/offline behavior needs testing after deployment.
