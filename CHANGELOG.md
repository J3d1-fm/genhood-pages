# Changelog

## 0.1.16 - 2026-12-13

- Privacy policy: the build that replaces 151 on Google Play is now build 157, not 155. Builds 155 and 156 were never published: 155 lost "I agree" under a waiting tutorial step, 156 let Firebase log app_update before the answer on phones updating from 151. Every "build 155" now says "build 157", and the paragraph about the old build reads "Builds published before 157 show no such screen".
- Privacy policy: the Firebase caveat is gone. Build 157 writes Firebase's stored measurement setting off before Firebase starts, so a phone updating from 151 measures nothing before the answer either. The sentence now says Firebase measurement is switched off as well, including after an update from a build that was already measuring.
- Checked against Android 1.5.22 (157), game repo claude/release-157 @ 2a45e4c15: clean install on the emulator (no Firebase, GameAnalytics or Meta event before "I agree") and Codex's update 151 -> 157 on Google-signed APKs (no analytics event before the choice, after a refusal or before the next choice). Rollback: revert this release on main to return to 0.1.15.

## 0.1.15 - 2026-12-10

- Privacy policy, wording only: in "Your answer before you play" the Firebase caveat is now its own sentence. In 0.1.14 the clause "unless it was already running in the build you updated from" sat after GameAnalytics, Meta and Firebase in one sentence and could be read as an exception for all three; it applies to Firebase alone, and the sentence now says why - Firebase keeps that setting on the device. No change of meaning anywhere else.

## 0.1.14 - 2026-12-10

- Privacy policy: the Android build is now named by its Google Play version code, because build 151 and build 155 are both called version 1.5.22 and handle data differently - the intro explains the numbering, and every statement that was scoped to "builds distributed for advertising tests from version 1.5.22" now says "from build 155" (the question before play, the GameAnalytics and Meta data entries, both partner lines and the sharing paragraph).
- Privacy policy: removed "The version published on Google Play shows no such screen" - build 155 goes to production in the United States and the other released countries, so the screen before play is what Google Play delivers. The replacement paragraph describes build 151 instead: no GameAnalytics, no Meta measurement, Firebase Analytics with the Game, and it stays on a player's phone until the update arrives.
- Privacy policy: the question before play is described as asked of every player wherever they live (PublisherConsent.Required has no region test), asked once because the answer is kept on the device, and asked again if the list of partners or what they collect changes.
- Privacy policy: the promise about Firebase is limited to what build 155 can keep - it ships with measurement switched off and turns it on after "I agree", "unless it was already running in the build you updated from", because a device that ran build 151 has Firebase's own stored setting from that build.
- Privacy policy: the US "sale or sharing" opt-out now says what each control reaches - the privacy options in the Game's settings cover Google's advertising, while Meta's measurement stops only by withdrawing the consent given before play, with deleting the advertising ID as the way to keep it from being passed.
- Codex 2026-12-10 (handoff sig-20261210T140758-b5b05a): build 155 goes to production, not to an advertising test, and consent is required of every player before the three SDKs. Rollback: revert this commit to return to 0.1.13.

## 0.1.13 - 2026-12-10

- Privacy policy: new section "Your answer before you play" — in the builds distributed for advertising tests the Game asks before play whether game and device data may go to GameAnalytics, Firebase and Meta, those three receive nothing until the player answers, the Game starts only on agreement and does not start without it, and the Google Play version shows no such screen; consent is withdrawn by email to ceo@genhood.com (no in-game switch).
- Privacy policy: the Meta install and app-open measurement now starts after the player agrees; withdrawal is by email, in the data section and in the advertising section; the sentence that it ignores the consent answer is gone.
- Filipp 2026-12-10: keep Meta, but consent is a gate, not an option — "if the player agrees the trackers turn on, if not, no play" (board item genhood-site-bloghouse-153-publisher-privacy, option a).
- Filipp 2026-12-10: "отзыв согласия по обращению на почту, не нужно себе геморрой делать" — withdrawal by email, no settings switch.
- Privacy policy: the gameplay analytics sent to GameAnalytics are scoped to the builds distributed for advertising tests, in the data list and among the partners — the Google Play build 1.5.22 (151) carries no GameAnalytics SDK.
- Privacy policy: the "nothing leaves before your answer" promise names GameAnalytics, Firebase and Meta, and says the Game still signs the device in with Unity Gaming Services and loads the saved profile while the question is on screen — that is what the build does.
- Checked against Android 1.5.22 (155) on a clean emulator before publication: the screen appears before play, refusal keeps the game closed, and Firebase, GameAnalytics and Meta start within two seconds of "I agree" (receipts in the game repo, outputs/android-1.5.22-155/emulator-run/REPORT.md). Rollback: revert these commits to return to 0.1.12.

## 0.1.12 - 2026-12-02

- Privacy policy: added GameAnalytics as a gameplay-analytics recipient from version 1.5.22 (progression, gameplay events, verified purchases, crash reports, a random install identifier, app and device information) and listed it among the partners.
- Privacy policy: the Meta component is no longer described as switched off. In builds distributed for advertising tests from version 1.5.22 it starts when the Game opens and reports the first launch and later app opens with the advertising ID; it does not follow the ads consent answer, and the player can delete or reset the advertising ID in Android settings. Meta is listed among the partners and in the sharing paragraph.
- Filipp 2026-12-02: keep Meta in the publisher build, start it independently of the consent form, publish the policy. Rollback: revert this release on main to return to 0.1.11.

## 0.1.11 - 2026-11-24

- Privacy policy: the player profile is backed up through PurchaseKit under the player ID, and the backup includes the house, the empire name and saved conversations with the in-game creators, including replies the player selects or types.
- Removed the statement that what the player picks or types in chats is not sent to us; added that chats use scripted dialogue and that on supported devices an on-device model can answer typed text, with replies generated on the device.
- PurchaseKit is now described as the game-save and purchase-verification service in the data and partner sections.
- Rollback: revert this commit to return to 0.1.10. Do not roll back while an Android build that backs up conversations is available in Google Play.

## 0.1.10 - 2026-11-24

- Added the Terms of Service for Bloghouse Rivals on Android at /terms-of-service.
- Linked the terms from the home, careers and privacy pages and added the address to the sitemap.

## 0.1.9 - 2026-11-24

- Privacy policy updated for the Android release of Bloghouse Rivals with ads (1.5.22, build 149): rewarded video, a menu banner and sponsored cards after the first sessions (none for players who have purchased), no full-screen ads between screens.
- Disclosed Google AdMob: the advertising ID and ad-request data, Google's consent form in the EEA, the UK and Switzerland (no ad requests before an answer, non-personalised ads without consent), the opt-out for US states, privacy options in the Game's settings, device ad settings elsewhere.
- Replaced "no ads, no advertising ID" and "we do not share data for cross-app advertising" with what the build does. Firebase Analytics still receives no advertising ID (checked in the build's manifest).
- Rollback: revert this commit to return to 0.1.8. Do not roll back while a build with ads is available in Google Play.

## 0.1.8 - 2026-10-22

- Rewrote the privacy policy for Bloghouse Rivals on Android to match what the game does: no account and device-stored progress, Unity Gaming Services anonymous player ID, PurchaseKit purchase verification and offer events, Firebase Analytics without advertising ID, no ads, Meta component switched off (earlier versions disclosed), deletion by email within one month, 13+.
- Removed statements the game does not support: an in-game "Delete my account" button, sign-in via email/Facebook/Apple/Google/Huawei, AppMetrica, a data protection officer approval step, "low-level formatting" and NaCl encryption claims, the summer 2026 App Store date.
- The iOS version is published by Eponymical Games Ltd; the page links its policy.
- Rollback: revert this commit to return to 0.1.7.

## 0.1.7 - 2026-09-29

- Added a homepage News section with three friendly development updates and Google Play invitations.
- Distinguished the live Android game from welcome/reward improvements under testing and the upcoming iOS version.
- Added News navigation in the header and footer, responsive cards and keyboard focus styling.
- Recorded source provenance and rollback instructions in the technical documentation.

## 0.1.6 - 2026-09-28

- Updated the homepage, social preview and platform summary for the current Bloghouse Rivals release.
- Made the verified Google Play download link prominent in the hero and game section.
- Replaced the outdated summer App Store promise with iOS in development, without a launch date or placeholder store link.
- Replaced the unsupported aspirational 100M+ counter with the debut game name and aligned the game description with the public listing.

## 0.1.5 - 2026-07-02

- Added the Search Console URL-prefix property `https://www.genhood.com/` under the project-bound Google account `ceo@genhood.com`.
- Confirmed the URL-prefix property through the existing DNS provider verification instead of an HTML file.
- Documented that both `genhood.com` domain property and `https://www.genhood.com/` URL-prefix property are owned by `ceo@genhood.com`.

## 0.1.4 - 2026-07-02

- Removed the `googleac09d6a6592613bd.html` URL-prefix verification file that was created under the wrong Google organization account.
- Switched Search Console ownership handling to the existing DNS-based domain verification for `genhood.com` under `ceo@genhood.com`.
- Updated technical documentation to record the corrected account-routing rule and rollback point.

## 0.1.3 - 2026-07-02

- Added Google Search Console HTML verification file `googleac09d6a6592613bd.html`.
- Prepared `https://www.genhood.com/` URL-prefix ownership verification for Google Play Console website ownership checks.
- Updated project technical documentation for the new root verification file and rollback point.

## 0.1.2 - 2026-07-02

- Added root `app-ads.txt` for AdMob app ownership and seller authorization checks.
- Published the AdMob line `google.com, pub-2370609296461964, DIRECT, f08c47fec0942fa0`.
- Updated project documentation for the new root file and rollback point.

## 0.1.1 - 2026-06-15

- Added `pitch/genhood_bloghouse_seed_2026_en.pdf` as the English investor deck.
- Updated `pitch.html` so the deck download button uses the English PDF for EN and the Russian PDF for RU.
- Updated `pitch/interactive.html` so all PDF deck buttons switch URLs when the active language changes.
- Regenerated the English PDF deck from the Russian PPTX template while preserving the deck layout.

## 0.1.0 - 2026-06-15

- Added an EN/RU language switcher to the confidential investor materials cover page.
- Added localized English and Russian copy for `pitch.html`.
- Preserved the selected language in `localStorage` and passed it to the interactive pitch URL.
- Added project version, changelog, and technical documentation files for rollback tracking.
