# Anvesha — releases

Signed APKs of **Anvesha**, a small personal Android app that watches Indian institutes' faculty-recruitment pages and puts matching vacancies in the phone's calendar.

This repository holds **only release files** (the APK and `latest.json`). The app checks `latest.json` once a day and offers an update when a newer version is published. Before Android's installer is opened, the app confirms that:

- the APK's SHA-256 matches `latest.json`, and
- the APK is signed with the same certificate as the installed app.

The app has no server, no accounts and no tracking, and it sends no data about its user. The update check is a plain download of the public files in this repository.

Install: download the newest `Anvesha-x.y.z.apk` from **Releases** and open it on an Android 8+ phone.
