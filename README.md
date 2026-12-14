# Burble community plugins

This repository is the directory Burble reads in **Plugins → Browse**. It is
one file, `plugins.json`. Burble downloads each plugin straight from its own
GitHub repository; nothing is hosted here.

## Add your plugin

1. Build it by the developer guide (in the Burble repository at
   `docs/plugins/README.md`, copied below).
2. In your plugin's repository, commit `manifest.json`, `main.js` and
   (optional) `styles.css` at the root, and push a git tag named exactly the
   manifest's `version`, such as `1.0.0`.
3. Open a pull request here that adds one entry to the end of `plugins.json`:

   ```json
   {
     "id": "your-plugin-id",
     "name": "Your plugin",
     "author": "You",
     "description": "One sentence on what it does.",
     "repo": "you/your-plugin",
     "icon": "timer"
   }
   ```

`id`, `name` and `description` must match your manifest.

## What a reviewer checks

- It is something new. App plugins can't change Burble's own Tasks, Note
  calendar or Graph, or another plugin; layer plugins edit only their own
  layer.
- It asks for no permission it doesn't use, and says why in its README.
- No tracking, ads, crypto mining or obfuscated code. `main.js` may be
  bundled, but not minified beyond reading.
- It works in light and dark, on a phone and a computer.
- The description says what it does today, not what it may do one day.

## Updating

Push a new tag and bump `version` in `manifest.json` on your default branch.
Burble offers the update; there is nothing to change here.

---

# Developer guide

Burble grows by plugins, as Obsidian does. Burble's own Tasks, Note calendar
and Graph are built-in plugins: they can be turned off in **Plugins**, and
nothing else can change them. Anyone can make a community plugin, list it in
the directory, and people install it from **Plugins → Browse** on every
platform: Android, iPhone and iPad, Windows, macOS and the web.

### Two kinds

| Kind | What it is | Where it shows |
|---|---|---|
| **App** (`"kind": "app"`) | Something new with a page of its own: a flashcard deck, a focus timer, a reading list | An icon in the sidebar, and its commands in the command menu |
| **Layer** (`"kind": "layer"`) | A new kind of layer for notes, the files it opens and the toolbar that edits it, in one package: a music score that opens MuseScore files, one day a CAD drawing | In a note's Layers **+**, on **New**, and in **Import** for its file types. Its toolbar shows when its layer is picked |

An app plugin can read notes and make new ones, if it asks. It can't change a
note that exists, and it can't reach Tasks, Note calendar, Graph or another
plugin. A layer plugin edits only its own layers.

> **Layer plugins are coming.** This version installs app plugins. The layer
> section below is the plan; its manifest fields are checked today, so a
> layer plugin can be written against them, but Burble won't install one
> until notes can host it.

### Files

A plugin is a GitHub repository with these at its root:

| File | |
|---|---|
| `manifest.json` | Who it is and what it adds (below) |
| `main.js` | Its code: plain JavaScript, run as a classic script. Bundle it if you use a framework |
| `styles.css` | Optional |

Burble reads them from the git tag named by the manifest's `version`, so a
release is a tag. `main.js` and `styles.css` may each be up to 2 MB.

### manifest.json

```json
{
  "id": "focus-timer",
  "name": "Focus timer",
  "version": "1.0.0",
  "minAppVersion": "0.1.0",
  "description": "A study timer in your sidebar.",
  "author": "You",
  "authorUrl": "https://example.com",
  "icon": "timer",
  "kind": "app",
  "permissions": ["notes:create"],
  "app": {
    "label": "Focus",
    "commands": [{ "id": "start", "name": "Start a focus session" }]
  }
}
```

| Field | |
|---|---|
| `id` | Lower case letters, digits and dashes. Unique in the directory, never changed |
| `name` | Up to 40 characters |
| `version` | `major.minor.patch`; also the git tag |
| `minAppVersion` | The oldest Burble it runs on |
| `description` | One sentence, up to 250 characters, saying what it does today |
| `icon` | One of: atom, book-open, bookmark, box, brain, calculator, calendar-days, chart-column, clock, code, columns-3, dumbbell, feather, file-music, flame, flask-conical, globe, graduation-cap, hash, heart, image, inbox, languages, layers, lightbulb, list-todo, map, mic, network, notebook-pen, palette, pencil-ruler, puzzle, quote, shapes, sigma, sparkles, square-check, square-kanban, star, table-2, tags, target, timer, trophy |
| `kind` | `app` or `layer` |
| `permissions` | Any of `notes:read`, `notes:create`, `network`. A layer plugin may ask for `network` alone |
| `app.label` | The sidebar's name for it, if shorter than `name` |
| `app.commands` | Up to 20 `{ id, name }`. Each is a row in the command menu |

People see the permissions in plain words before they install:

| Permission | They read |
|---|---|
| `notes:read` | Read your notes |
| `notes:create` | Make new notes |
| `network` | Reach the internet and open links |

### Where your code runs

Each plugin page runs in a sandbox of its own: an iframe with scripts only on
the web, Windows and macOS, and a WebView with no file access or saved
storage on Android, iPhone and iPad. It can't see Burble's page, storage,
sign-in or other plugins. Its Content Security Policy allows its own inline
code and styles and `data:` and `blob:` pictures. With `network` it may also
`fetch`, load images over `https:` and open links with `burble.ui.openUrl`;
without it, nothing leaves the page. The page can't navigate itself
anywhere: if it tries, Burble stops it and starts it again from its own
files.

People see exactly what the release they install asks for: Burble reads the
manifest at the release's tag, shows its permissions, and installs only if
the files still ask for no more. An update that asks for more shows what it
adds before the person updates.

Private notes are never shown to plugins.

The page mounts when its view opens and stops when it closes, so keep
anything you need in `burble.storage`.

### The `burble` object

Every call returns a promise. A call the manifest didn't ask for rejects with
a message saying which permission is missing.

#### Notes

| Call | Needs | Returns |
|---|---|---|
| `burble.notes.list({ limit })` | `notes:read` | Notes and notebooks, newest first: `{ id, title, kind: 'note' \| 'notebook', parentId, createdAt, updatedAt }` |
| `burble.notes.read(id)` | `notes:read` | The note as above, plus `markdown` |
| `burble.notes.search(query)` | `notes:read` | Up to 100 `{ id, title, snippet }` |
| `burble.notes.create({ title, markdown, notebookId })` | `notes:create` | The new note's id. It is a Markdown note |
| `burble.notes.open(id)` | nothing | Opens the note in Burble |

#### Your own data

`burble.storage.get(key)` and `burble.storage.set(key, value)` keep JSON
values on this device, up to 512 KB in all. `set(key, null)` removes one.
Uninstalling the plugin deletes them.

#### The app around you

| Call | |
|---|---|
| `burble.ui.toast(text)` | A short message at the bottom of Burble |
| `burble.ui.openUrl(url)` | Opens an `https://` link in the browser. Needs `network` |
| `burble.commands.on(id, run)` | Runs `run` when that command is picked from the menu |
| `burble.on(name, handler)` | `'theme'` when light or dark changes; `'notes-changed'` (with `notes:read`) after notes change. Returns a function that stops listening |
| `burble.apiVersion` | `1` |

### Looking like Burble

Your page starts on Burble's paper, in its ink and its font, with these CSS
variables, light or dark:

```css
--burble-paper  --burble-raised  --burble-sunken
--burble-ink  --burble-ink-muted  --burble-rule
--burble-accent  --burble-accent-soft  --burble-danger  --burble-success
--burble-radius  --burble-font
```

`#app` is a centred column with Burble's margins; draw into it. Make buttons
at least 44 px tall, so a finger finds them.

### Trying it

1. Push your plugin to a GitHub repository and tag the version.
2. In Burble, **Plugins → Browse → Add from GitHub**, and type `you/repo`.
3. Push a new tag with a higher `version` to test updates: the plugin's
   details offer **Update**.

`plugins/examples/focus-timer` in the Burble repository is a complete plugin
to copy.

### Listing it

Open a pull request to the directory repository,
[Tydooloo/burble-plugins](https://github.com/Tydooloo/burble-plugins), adding
your plugin to `plugins.json`. Its README lists what a reviewer checks.

### Layer plugins (coming)

A layer plugin's manifest names its layer, its file types and its toolbar:

```json
{
  "kind": "layer",
  "permissions": [],
  "layer": {
    "name": "Music score",
    "fileTypes": ["musicxml", "mxl", "mscz"],
    "tools": [
      { "id": "note", "name": "Note", "icon": "file-music", "group": "write" },
      { "id": "rest", "name": "Rest", "group": "write" },
      { "id": "play", "name": "Play", "group": "listen" }
    ]
  }
}
```

The plan, so a developer can start: its layer draws in its own sandboxed
frame on the page, the size of the page, under and over other layers where
the Layers panel puts it. Its tools sit in the note's toolbar beside the
tools every layer shares (undo, search, comment), which stay where they are
in every toolset. The plugin hears `burble.on('tool', id)`, keeps its layer's
content with `burble.layer.read()` and `burble.layer.write(data)`, and gets
an opened file's bytes with `burble.layer.file()`. That is the whole of what
it can reach.
