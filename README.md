# Voice Todo 🎙️

A single-page to-do list you control with your voice, built with plain HTML/CSS/JS and the browser's Web Speech API. No frameworks, no build step, no backend.

## Features

- Tap the mic and speak commands to manage your list
- Live transcript feedback while you talk
- Manual text input also works (great for unsupported browsers/devices)
- Zero dependencies — just open `index.html`

## Voice commands

| Say | Effect |
|---|---|
| "add buy milk" | Adds "buy milk" to the list |
| "complete buy milk" / "done buy milk" | Marks it as complete |
| "delete buy milk" / "remove buy milk" | Deletes it |
| "clear list" | Clears all tasks |

Task matching is fuzzy — you don't need to say the task name exactly, a partial match works too.

## Browser support

Uses the [Web Speech API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API), which currently works in **Chrome, Edge, and most Chromium browsers** (desktop and Android). Safari and Firefox have limited/no support — the app detects this and falls back to the manual text input automatically.

**Note:** browsers only allow microphone access on `https://` pages or `localhost`. It won't work if you just open the file over plain `http://`.

## Run locally

```bash
git clone https://github.com/YOUR_USERNAME/voice-todo.git
cd voice-todo
python3 -m http.server 8000
```

Then open `http://localhost:8000` and allow microphone access when prompted.

(Opening `index.html` directly by double-clicking it also works in most cases, since `file://` is treated like localhost by Chrome.)

## Deploy a live demo (GitHub Pages)

1. Push this repo to GitHub (see below).
2. Go to **Settings → Pages** in your repo.
3. Under "Build and deployment", set **Source: Deploy from a branch**, branch: `main`, folder: `/ (root)`.
4. Save. Your live demo will be at `https://YOUR_USERNAME.github.io/voice-todo/` within a minute or two.

## Ideas to extend

- Persist tasks with `localStorage` so they survive a page reload
- Add due dates / priority via voice ("add buy milk high priority")
- Text-to-speech confirmation ("Added buy milk to your list")
- Multiple lists / categories

## License

MIT — do whatever you'd like with it.
