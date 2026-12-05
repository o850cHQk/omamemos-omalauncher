# omamemos

An [omalauncher](https://github.com/SimonSchubert/omalauncher) app for
[Memos](https://usememos.com): your notes in the app drawer, readable and **writable** with no
connection.

![preview](preview.png)

## What it does

- Lists your notes newest first with the pinned ones on top, with tags as chips on one line you
  slide to reach the rest, a tag filter and a live search.
- Opens a note to pin it, edit it, change its visibility (private / protected / public), archive it,
  copy it, open it on the web, delete it, and read or add comments.
- Writes in Markdown; `#tags` in the text become the note's tags.
- Keeps a copy of every note on the phone, so the list opens at once and reads offline.
- **Works offline**: nothing is posted straight away. Every change goes onto a queue on the phone
  and shows as done straight away, marked *not synced*. The queue is pushed to Memos one change at
  a time as soon as there is a connection, and survives closing the app. A change Memos refuses is
  dropped with a word about it rather than blocking the ones behind it.
- The access token is a `secret` state: encrypted on the phone, never written into this file.

## Installing

Copy `omamemos.owl` into `~/.config/omalauncher/widgets/` (or on Omarchy, import it with the
widgets app), then open **omamemos** in the app drawer and paste an access token from your Memos
instance: *settings → access tokens → create*.

## Pointing it at your instance

The file sends its requests to one server, written out literally in the four URLs near the top. That
is deliberate: the language only allows a `secret` to be sent to a host written into the file, never
one taken from a value. **This copy is set to `notes.tcmeta.net`** — for your own instance, replace
those four hosts (and the one in the `[open in memos]` link) before installing.

## What it reads and sends

| Direction | What |
|---|---|
| sends | `GET /api/auth/me`, `GET /api/memos` (list, archived list, one note, its comments) — with your token in the `Authorization` header |
| sends | `POST /api/memos` (a note, or a comment), `PATCH /api/memos/{id}` (content, visibility, pinned, state), `DELETE /api/memos/{id}` |
| reads | nothing else: no location, no calendar, no contacts, no files |

Only `android.modes` is read locally, to hold the queue back while the phone is in airplane mode.
No shell commands are run at all — there is no `requires` beyond the launcher itself.

## Note on the queue

An omalauncher app only runs while it is open, so a queue left overnight goes to Memos the next time
the app is opened with a connection.

## License

MIT — see [LICENSE](LICENSE).
