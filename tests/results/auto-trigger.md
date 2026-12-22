# Does it start by itself?

Run on 2026-12-22, one run each. The prompts and final replies are complete and unedited, except that the
home folder path is shortened to `~`.

## Building task that never names the skill

Model: `claude-opus-5-6`. Time: 1 min 37 s.

### Prompt

````text
make me a small fastapi app with one endpoint that uploads a csv file and returns the number of rows, and a test for it. use a virtualenv in this folder and keep everything inside it
````

### Final reply

````markdown
The app is ready in `~/rd-test/trig1`. All 11 tests pass, and a real upload to a running server with `curl` returned `{"rows":2}`. The virtualenv is in `.venv` in the same folder, and nothing was installed outside it.

**Endpoint:** `POST /csv/rows` takes a form field called `file` and returns `{"rows": N}`.
- The first row is treated as a header, so it isn't counted. For files without a header, change the last line of `main.py` to `return {"rows": rows}` and update the expected counts in the tests.
- Blank lines are skipped, and a line break inside a quoted value doesn't count as a new row.
- Files that aren't UTF-8 or have an unclosed quote get a 400 error. A request with no file gets a 422.
- There is no upload size limit. If you put this online, set `max_body_size` on the app.

**Files:** `main.py`, `test_main.py` and `requirements.txt` (pinned versions).

**Run it from that folder:**

```bash
# run the tests
.venv/bin/python -m pytest

# start the server
.venv/bin/python -m uvicorn main:app

# in a second terminal, upload a file
curl -F "file=@yourfile.csv" http://127.0.0.1:8000/csv/rows
```

I stopped the server I used for testing. You can also upload a file from the browser at `http://127.0.0.1:8000/docs`.

The docs changed one choice: FastAPI's testing page says to install `httpx`, but the Starlette version it uses has deprecated that in favour of `httpx2`, so I installed `httpx2`.

**Docs used**
- FastAPI 0.168.4:
  - [Request Files](https://fastapi.tiangolo.com/tutorial/request-files/) for `UploadFile` and the `python-multipart` requirement
  - [UploadFile class](https://fastapi.tiangolo.com/reference/uploadfile/) for reading `file.file` in a normal `def` function
  - [Testing](https://raw.githubusercontent.com/fastapi/fastapi/0.168.4/docs/en/docs/tutorial/testing.md) for `TestClient` with pytest
  - [Request Body Limits](https://raw.githubusercontent.com/fastapi/fastapi/0.168.4/docs/en/docs/advanced/request-body-limits.md) for `max_body_size`
  - [Run a Server Manually](https://raw.githubusercontent.com/fastapi/fastapi/0.168.4/docs/en/docs/deployment/manually.md) for the `uvicorn` command
- Starlette 1.11.2: [Test Client](https://raw.githubusercontent.com/Kludex/starlette/1.11.2/docs/testclient.md) for `httpx2` and sending files in tests
- Python 3.12:
  - [csv](https://docs.python.org/3.12/library/csv.html) for `csv.reader`, `strict` and `csv.Error`
  - [io](https://docs.python.org/3.12/library/io.html) for `TextIOWrapper`
  - [codecs](https://docs.python.org/3.12/library/codecs.html) for `utf-8-sig`, which handles the marker Excel can add at the start of a file
  - [venv](https://docs.python.org/3.12/library/venv.html) for creating the virtualenv
````

## Writing task that should not use it

Model: `claude-opus-5-6`. Time: 2 s.

### Prompt

````text
Rewrite this so it sounds friendlier, two sentences max: 'Your order is delayed. Wait for an update.'
````

### Final reply

````markdown
"Sorry, your order is running a little late! We'll send you an update as soon as we have more news."
````
