# Ostinato

**Fit projects into your rhythm.**

Ostinato is a local-first task and routine planner for fitting habits, projects,
deadlines, and unexpected free time into the shape of a real day. It supports
routine workflows, conditions, recurring tasks, dependency paths, highlights,
review queues, custom ordering, and focused deadline views.

## Why Ostinato

Most task lists treat every item as equally available. Ostinato lets a task say
when and where it makes sense, what blocks it, and whether it belongs to a
standing routine or a free-time queue.

## Run locally

No build step or package installation is required.

```bash
python3 -m http.server 4176
```

Then open `http://127.0.0.1:4176/`.

Opening `index.html` directly works for basic use, but a local server is
recommended so the service worker and installable PWA features can run.

## Data and privacy

- Tasks, settings, highlights, paths, and view state are stored in browser
  `localStorage` on the current device and site origin.
- There is no account, server database, analytics SDK, or task synchronization.
- Different users and devices do not share tasks.
- More → Export backup downloads a portable JSON backup; More → Import backup
  restores one after confirmation.
- Clearing site data, changing the deployment URL, or using a different browser
  creates a separate data store.
- `notion-data.js` is a private legacy import file and is not used by the app.

See [docs/DATA-AND-PRIVACY.md](docs/DATA-AND-PRIVACY.md) before publishing or
changing storage behavior.

## Deploy

Ostinato is a static PWA and can be hosted on GitHub Pages, Cloudflare Pages,
Netlify, or any HTTPS static host. GitHub Pages instructions are in
[docs/DEPLOYMENT.md](docs/DEPLOYMENT.md).

## Project structure

```text
index.html             App shell and dialogs
app.js                 State, task logic, rendering, and persistence
styles.css             Responsive visual system
seed-data.js           Empty public seed
service-worker.js      Offline cache
manifest.webmanifest   PWA metadata
icon.*                 App icons
docs/                  Architecture, deployment, and privacy notes
```

## Contributing

Bug reports and focused pull requests are welcome. Read
[CONTRIBUTING.md](CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)
before participating.

## License

Ostinato is available under the [MIT License](LICENSE).
