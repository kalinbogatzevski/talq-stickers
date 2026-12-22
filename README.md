# TalQ stickers

Free sticker sets for [TalQ](https://github.com/kalinbogatzevski/talq-desktop), the Nextcloud Talk client for Windows and
Android.

| Set | |
|---|---|
| **Koleda** | ![Koleda](koleda/preview.png) |
| **Fox** | ![Fox](fox/preview.png) |
| **Robot** | ![Robot](robot/preview.png) |
| **Planet** | ![Planet](planet/preview.png) |
| **Little house** | ![Little house](house/preview.png) |
| **LOOP**, by [LOOP cable systems](https://loopcablesystem.com) | ![LOOP](loop/preview.png) |

## How TalQ uses them

You do not need to install anything. The first five sets come with TalQ (from 1.13 on Windows and 0.28 on Android), and when
somebody sends you a sticker of another set, TalQ gets that set from here by itself.

A sticker is an ordinary chat message with one emoji; its picture is named beside it. Nothing is uploaded to the server, and
other Nextcloud Talk apps show the emoji.

## The format

One folder per set, with a `set.json` and one PNG per sticker (320 x 320 pixels, transparent, at most 200 KB):

```json
{
 "v": 1,
 "id": "fox",
 "name": "Fox",
 "author": "TalQ",
 "licence": "CC BY 4.0",
 "stickers": [
  { "id": "hello", "emoji": "👋", "name": "Hello" }
 ]
}
```

- The folder is named like the set's `id`: 2 to 16 characters, `a-z`, `0-9` and `-`. A sticker's `id` has at most 20.
- `emoji` is what people without stickers see. Once a sticker is published, its id and its emoji never change: old
  messages refer to them.
- A set has at most 60 stickers.

`index.json` lists the sets for "Add stickers" in TalQ: name, author, number of stickers, and up to four of them to show.
Raise a set's `rev` when it changes.

### Sets for your own server

An administrator can offer sets to everybody who signs in to their Nextcloud with TalQ. Serve the folders at
`https://<your server>/talq/stickers/`, readable without a login, with an `index.json` beside them:

```json
{ "v": 1, "sets": [ { "id": "office", "rev": 1 } ] }
```

Raise `rev` when the set changes.

## Licence

The LOOP stickers belong to LOOP and are here with its permission: see [loop/LICENSE.md](loop/LICENSE.md).

All other stickers are made for TalQ, with the help of an AI image model, and shared under
[Creative Commons Attribution 4.0](LICENSE): use and change them freely, also commercially, and name "TalQ stickers" with a
link to this page.
