# Accounts

Signing in is Firebase Authentication (email and password); decks, card lists and the collection of an account live in a Firebase
Realtime Database. Both are on the free Spark plan. The app talks to them directly, without a library: see `CLOUD` and `Cloud` in
`index.html`. While `CLOUD` is empty, the app has no accounts and works as before.

- `database.rules.json`: who may read and write what. Everyone reaches only their own part, and every change is a numbered step.
- `firebase.json`: what `firebase deploy` sets up.

## Setting it up
Whoever owns the project signs in to https://console.firebase.google.com once and accepts the terms. Then, with `firebase-tools` installed:
1. `npx firebase login` (without a terminal window it prints a link that works on any device; `npx firebase login <code>` finishes it)
2. `npx firebase projects:create <project-id> --display-name Oracle`
3. `npx firebase apps:create WEB Oracle --project <project-id>`; `apps:sdkconfig WEB <app-id>` then shows `apiKey` and `databaseURL`
4. A Realtime Database, in the console (Build, Realtime Database, Create, locked mode) or with `npx firebase init database`
5. In this folder: `npx firebase deploy --only database,auth --project <project-id>`
6. In the console, Authentication, Settings: email enumeration protection stays on.
   Project settings, Public-facing name: `Oracle`. The password email uses it; Google doesn't let new projects change that email's text.
7. `apiKey` and `databaseURL` go into `CLOUD` in `index.html`. The key only names the project, it is not a secret.

## What is stored
Everything of one account is under `u/<user id>`. `c/<key>` and `d/<key>` are `{r, v}`: `r` is the number of the change that wrote it, `v` the
record as JSON text. A record without `v` was deleted.

A card in the collection (`c`) can be read without the app and without Scryfall. Card fields have Scryfall's names and meaning:

    {"f": 1, "qty": 2, "finish": "foil", "condition": "NM", "language": "en", "paid": 2.5, "worth": 40.73, "added": 1798557591093,
     "changed": 1798557591093, "card": {"id": …, "oracle_id": …, "illustration_id": …, "name": …, "set": …, "collector_number": …,
     "artist": …, "border_color": …, "frame_effects": [...], "promo_types": [...], "prices": {...}, …}}

`f` is the format. Fields keep their meaning for good. New ones may be added: a version of the app that doesn't know a field passes it on
untouched. The key is `printing|finish|condition|language` and may get further parts at the end. `illustration_id` is what two printings
with the same art share. If Scryfall files a printing under another id, the app finds it by set and number and moves the entry along.

`h:2026-12` holds a month of the value line. A deck (`d:<id>`) or card list (`l:<id>`) names its cards: `$` id, `n` name, `s` set/number.

## Limits of the free plan
1 GB stored, 10 GB downloaded a month, 100 devices connected at once, 150 password emails a day. A full deck takes about 15 KB, a
card in the collection about 1 KB: room for a million cards or 60,000 decks. When a limit is reached, the app goes on with what is on the device and catches up later.
