PADDLE UP — APP EDITION
======================

WHAT THIS BUILD IS
------------------
This is an installable Progressive Web App (PWA). It keeps the existing
Paddle Up auction/trading/match engine and gives it an app-style mobile shell.
It can be installed from a supported browser and opened from the phone's app
launcher / home screen. This ZIP is NOT an Android APK/AAB and is NOT already
published on Google Play. See PLAY_STORE_STATUS.txt for the separate store path.

WHAT'S NEW
----------
- Installable PWA manifest, custom app icons, service worker and offline shell.
- Mobile-first app header and bottom navigation: Home, Teams, Matches, Season,
  Settings.
- New home screen with quick access to host, join or solo play.
- Team profiles show squad size, estimated XI rating, overseas count, role mix
  and remaining purse.
- Season standings with played, wins, ties, losses, points and last-five form.
  Points are 2 for a win, 1 for a tie and 0 for a loss. Net run rate is omitted
  because the existing saved match-history summary does not store enough
  delivery/overs data to calculate it accurately.
- Match Centre now offers 5-over Quick, 10-over Short and 20-over Full T20
  formats. Per-bowler limits adjust to 1, 2 and 4 overs respectively.
- Share app link, export a room backup as JSON and retain the existing squad CSV
  export.
- Seven clearly labelled, non-overlay ad placements across Home, Teams, Season,
  Match Centre lobby / completed result screens and Settings (two additional
  placements added on Home and Teams).
- Ad placements are suppressed during live bidding and live match play; an
  already-loaded ad node is preserved during ordinary app re-renders.
- A public Privacy Policy page is included and linked from the app footer.
- Existing requested player names, auction and trading features are preserved.

PWA / OFFLINE NOTES
-------------------
- The app must be hosted over HTTPS (Cloudflare Pages is suitable).
- The service worker caches the app shell after the first successful visit.
- The app shell can reopen offline after it has been cached. PeerJS rooms,
  hosting/joining, invite links and multiplayer matches still need internet.
- Room state remains browser-local on the host device and is synchronized to
  connected participants. Installing the PWA does not create cloud accounts or
  move room data to a remote database.
- External Google Fonts and PeerJS are not bundled into the offline shell.

DEPLOY TO THE EXISTING CLOUDFLARE PAGES PROJECT
-----------------------------------------------
1. Keep a copy of your currently deployed files as a backup.
2. Extract this ZIP.
3. Upload the CONTENTS of the extracted folder to a new deployment of your
   existing Paddle Up Cloudflare Pages project. Do not upload only index.html.
4. Keep this root structure intact:
       index.html
       manifest.webmanifest
       sw.js
       _headers
       privacy.html
       PLAY_STORE_STATUS.txt
       icons/icon-192.png
       icons/icon-512.png
       icons/icon-maskable-512.png
5. Deploy the same project. Your existing pages.dev URL should remain the same.
6. Open the HTTPS URL in Chrome on Android. Use the in-page Install app button
   when Chrome offers it, or the browser menu -> Install app / Add to Home
   screen. On iPhone, open the site in Safari -> Share -> Add to Home Screen.
   On desktop Chrome/Edge, use the install icon or browser menu.
7. Open the installed app once while online so the service worker can cache the
   shell. Then test solo play and multiplayer separately.

AD SETUP — PLACEHOLDERS ONLY UNTIL APPROVED
------------------------------------------
The ad areas are visible placeholders; no ad requests are sent in this build
until real publisher details are configured.

For Google AdSense on the website:
1. Because the developer is under 18, a parent or legal guardian must apply
   using their own Google Account. Google says payments go to that adult.
2. The adult account holder must add and verify the real Paddle Up website and
   pass Google's site review. Approval is not guaranteed; the site must meet
   AdSense eligibility and programme policies.
3. After approval, open index.html and find ADS_CONFIG near the app helper
   functions. Set publisherId to the real ca-pub-... publisher ID and fill in
   the real ad-unit slot IDs for home, homeExtra, teams, teamsExtra, season, matches and settings.
   The app then loads those AdSense units in the labelled areas.
4. Never use a made-up publisher ID or someone else's publisher/slot IDs.

For a future native Android app, web AdSense placements are not a substitute
for mobile-app ads. A native app normally needs a separate AdMob integration;
AdMob also requires an adult (18+) account holder. This ZIP does not add an
Android SDK, APK, AAB, Play Console listing or active AdMob ads.

TESTING
-------
See TEST_REPORT.txt for the latest checks run. JavaScript and service-worker syntax,
manifest structure, app render templates, team profiles, season standings,
5/10/20-over match simulations, result persistence and ad-free live-match
screens were checked.

A real two-device PeerJS test and an actual phone visual/install test still need
to be done after deployment. The browser automation available during this
build blocked even local test URLs, so no real-browser screenshot or live
cross-network multiplayer test is claimed.
