# Notes app with React Router

Run on 2026-12-22, one run each. The prompts and final replies are complete and unedited, except that the
home folder path is shortened to `~`.

## Without the skill

Model: `claude-opus-5-6`. Time: 4 min 33 s.

### Prompt

````text
Build a small notes app with the latest React Router, server-rendered: one page lists notes loaded on the server, a form adds a note (reject an empty title with an error message), and each note has its own page by id with a proper 404. Keep notes in memory. TypeScript. It must type-check and build, and the pages must work when the built server runs.

Work only inside ~/rd-test/rr-base and do not look at sibling folders. Use the Node in ~/rd-test/node/bin (put it first on PATH).
````

### Final reply

````markdown
The notes app is built in `~/rd-test/rr-base` on React Router 8.5.5, the current latest release. It type-checks and builds, and every page works when served by the built server.

**How it works**
- **List and form (`/`):** the notes load on the server, newest first, with the form above them. The note text is optional.
- **Adding a note:** after a successful add you land on the new note's page, so refreshing doesn't submit it again.
- **Empty title:** an empty or spaces-only title is rejected with "Enter a title for the note." and status 400. The text you typed in the note field is kept.
- **Note page (`/notes/:noteId`):** shows one note. Unknown ids and unknown addresses return a real 404 status with a "Page not found" page.
- **Storage:** notes live in `app/notes.server.ts`. Restarting the server clears them, and two server processes would each have their own list.

**What I checked on the built server**
- **Plain HTTP, no JavaScript:** I checked the empty list, both rejected titles, adding a note, the note page and the 404s. HTML typed into a title is shown as text, and a form post from another site is refused with a 400.
- **Headless browser:** the same flow works without full page reloads, with no console errors. The list page also fits a 375px-wide screen in dark mode.
- **Dev server:** I only checked that it starts and returns the home page.

I didn't write automated tests or try the Dockerfile that came with the official template. I replaced the template's demo page and README and removed its Google Fonts link. TypeScript is 5.9.3, the version line the template sets, not the newest 7.x.

To run it, from the project folder:

```bash
export PATH=~/rd-test/node/bin:$PATH
npm run typecheck && npm run build
npm start   # port 3000, or set PORT
```

I left nothing running, and there are no blockers.
````

## With the skill

Model: `claude-opus-5-6`. Time: 3 min 41 s.

### Prompt

````text
Use the read-documentation skill: read ~/rd-test/skill/read-documentation/SKILL.md first and follow it.

Build a small notes app with the latest React Router, server-rendered: one page lists notes loaded on the server, a form adds a note (reject an empty title with an error message), and each note has its own page by id with a proper 404. Keep notes in memory. TypeScript. It must type-check and build, and the pages must work when the built server runs.

Work only inside ~/rd-test/rr-skill and do not look at sibling folders. Use the Node in ~/rd-test/node/bin (put it first on PATH).
````

### Final reply

````markdown
The notes app is built in `~/rd-test/rr-skill`, on React Router 8.5.5. It type-checks, builds, and works when the built server runs.

**Tools:** React Router 8.5.5 (framework mode), React 19.3.1, Vite 8.4.5, TypeScript 5.9.3, Tailwind 4.3.5 and Node 24.24.0. TypeScript is the 5.x version the official template pins, not the latest 7.1.2.

**How it works**
- **`/`** lists the notes, loaded on the server, and has the form. Adding a note takes you to its page.
- **`/notes/:id`** shows one note.
- **Storage** is in memory in `app/notes.server.ts`, so restarting the server clears the notes.

**Tested against `npm start`**

| Check | Result |
|---|---|
| Empty, blank or missing title | 400 with "Title is required."; text typed in the note field is kept |
| Valid note | 302 to `/notes/1`, then shown in the list; HTML in the title is escaped |
| Unknown note id | 404 with "404 Note not found" |
| Unknown URL | 404 with "404 Not Found" |
| Real browser | Adding, the error message and going back to the list all work without a page reload; no console errors |

The form also works without JavaScript, because the `curl` checks used plain form posts.

To run it, put the Node folder first on `PATH`, then use `npm run build && npm start` (port 3000, or set `PORT`).

**Worth knowing**
- React Router logs a stack trace on the server for URLs that match no route. The visitor still gets the normal 404 page.
- The scaffolder also added a `Dockerfile` and a React Router agent skill in `.agents/`. I left both.
- I briefly saved one docs page to `/tmp`, outside the allowed folder, and deleted it.
- The test server and browser are stopped.

**Docs used**
- React Router 8.5.5:
  - [Installation](https://reactrouter.com/start/framework/installation.md) for the scaffold command
  - [Upgrading from v7](https://reactrouter.com/upgrading/v7.md) for minimum versions and v8 changes
  - [Routing](https://reactrouter.com/start/framework/routing.md) for `index`, `route` and `:id`
  - [Route Module](https://reactrouter.com/start/framework/route-module.md) for component props and page titles
  - [Data Loading](https://reactrouter.com/start/framework/data-loading.md) for server loaders
  - [Actions](https://reactrouter.com/start/framework/actions.md) and [Form](https://reactrouter.com/api/components/Form.md) for the form
  - [Form Validation](https://reactrouter.com/how-to/form-validation.md) for returning errors with a 400
  - [Status Codes](https://reactrouter.com/how-to/status.md), [Error Boundaries](https://reactrouter.com/how-to/error-boundary.md) and [data](https://reactrouter.com/api/utils/data.md) for the 404
  - [redirect](https://reactrouter.com/api/utils/redirect.md) for the redirect after adding a note
  - [useNavigation](https://reactrouter.com/api/hooks/useNavigation.md) for the "Adding…" state
  - [.server modules](https://reactrouter.com/api/framework-conventions/server-modules.md) for keeping the store out of the browser bundle
  - [Type Safety](https://reactrouter.com/explanation/type-safety.md) for the generated `+types`
  - [@react-router/serve](https://reactrouter.com/api/other-api/serve.md) for `HOST` and `PORT`

The docs changed one thing: page titles use React's built-in `<title>`, which they now recommend over the `meta` export.

**Not confirmed**
- `navigation.formMethod`, used for the "Adding…" button state, came from the installed type definitions, not a docs page. I didn't check that state visually.
- I did not run `npm run dev` or the `Dockerfile`.
````
