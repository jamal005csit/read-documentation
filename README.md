# read-documentation

**An AI skill that makes the model read the official documentation before it builds, instead of writing from memory.**

AI models learn a tool at one point in time. The tool keeps changing, and the model may still write last year's code, or an option that never existed. With this skill, the model checks which version you use, opens the official docs for it, builds from those pages, runs the result, and gives you the links.

It works with any technology: languages, frameworks, databases, APIs, cloud services, mobile or hardware. The whole skill is one file, [`read-documentation/SKILL.md`](read-documentation/SKILL.md).

## What the model does

1. Lists the tools the task needs and finds the version of each one.
2. Finds the official docs, starting from the package registry (npm, PyPI and others). Blogs and forum answers don't count as proof.
3. Opens the pages for your version. A search preview is not enough.
4. Builds from those pages, and looks up anything it hasn't seen there.
5. Runs the result. If it fails, it goes back to the docs with the exact error.
6. Ends with the pages it used, and a "Not confirmed" list for anything unproven.

## Tests

Run on 2026-12-22. Fresh agents got the same task with and without the skill. I then ran or compiled each build again separately, and checked the logs to see which pages each agent had opened.

| Task | Model | Skill | Result | Official docs opened | Links given | Time |
| --- | --- | :---: | --- | --- | :---: | ---: |
| Python report, Polars 2.2.0 | Claude Opus 5.6 | No | Works | Yes | 0 | 2:20 |
| Python report, Polars 2.2.0 | Claude Opus 5.6 | **Yes** | Works | Yes | **17** | 2:53 |
| Notes app, React Router 8.5.5 | Claude Opus 5.6 | No | Works | Yes | 0 | 4:33 |
| Notes app, React Router 8.5.5 | Claude Opus 5.6 | **Yes** | Works | Yes | **16** | 3:41 |
| Distance sensor, ArduinoJson 7.4.3 | Claude Opus 5.6 | No | Compiles | **None** | 0 | 5:16 |
| Distance sensor, ArduinoJson 7.4.3 | Claude Opus 5.6 | **Yes** | Compiles | Yes | **14** | 6:08 |
| Distance sensor, ArduinoJson 7.4.3 | Gemini 4 Neon | **Yes** | Compiles | Yes | **17** | 3:45 |

**Were the links real?** Yes. Every page cited in the runs that used the skill appears in that run's log as a page it requested, and all 67 different links opened when I checked them again.

**Does it start by itself?** In one try, yes. Asked for "a small fastapi app" with no mention of the skill, the model read the skill first and finished with 10 doc links. Asked to rewrite a sentence, it left the skill alone.

### What the docs changed

These are quotes from the test replies:

> Checking the docs changed my approach to use `doc["interval"].is<unsigned long>()` instead of `containsKey()` (deprecated since ArduinoJson 7.2)

Gemini 4 Neon, [Arduino test](tests/results/arduino.md)

> FastAPI's testing page says to install `httpx`, but the Starlette version it uses has deprecated that in favour of `httpx2`, so I installed `httpx2`.

Claude Opus 5.6, [FastAPI test](tests/results/auto-trigger.md)

> The docs changed one thing: page titles use React's built-in `<title>`, which they now recommend over the `meta` export.

Claude Opus 5.6, [React Router test](tests/results/react-router.md)

### Example ending

From the React Router test, shortened:

```markdown
**Docs used**
- React Router 8.5.5:
  - [Upgrading from v7](https://reactrouter.com/upgrading/v7.md) for minimum versions and v8 changes
  - [Data Loading](https://reactrouter.com/start/framework/data-loading.md) for server loaders
  - [Form Validation](https://reactrouter.com/how-to/form-validation.md) for returning errors with a 400

**Not confirmed**
- `navigation.formMethod`, used for the "Adding…" button state, came from the installed type definitions, not a docs page. I didn't check that state visually.
- I did not run `npm run dev` or the `Dockerfile`.
```

### What the tests don't show

- **They don't show that the code is more correct.** The builds without the skill worked too. The difference was that docs were read every time, and there were links to check.
- Each test ran once, on strong models. Weaker models and less common tools were not tested.
- The Arduino sketches were compiled, and the two Claude ones were also run in a simulator by the agent. None ran on a real board.
- After the first seven runs I added one rule: about five links per tool at most. Only the FastAPI and rewrite tests used that final version.

### Full logs

Each file has the exact prompts and the complete final replies:

- [Python, Polars](tests/results/python-polars.md)
- [React Router](tests/results/react-router.md)
- [Arduino](tests/results/arduino.md)
- [Starting by itself](tests/results/auto-trigger.md)

## Install

- **Claude Code:** copy the `read-documentation/` folder to `~/.claude/skills/` for all projects, or to `.claude/skills/` inside one project.
- **Claude (web or desktop):** zip the `read-documentation/` folder and upload it in the skills settings.
- **Lor:** copy the folder to `~/.lor/skills/`, then open a new chat.
- **Other tools:** paste everything below the `---` header of `SKILL.md` into your custom instructions.

The model needs web access to read online docs. Without it, the skill tells it to use the help files on your machine and to say so.

## Use

Say its name, then ask for what you want:

```text
use read-documentation: build a login page with Next.js and Supabase
```

It is also written to start by itself when you begin building with a specific tool.

## License

[MIT](LICENSE). Author: Jamal El-Shenawy
