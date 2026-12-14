# Agent instructions

`README.md` is the primary usage document. Read it for prerequisites and for the Docker section.

## Commands

Run each command from the repository root.

| Task | Command |
| --- | --- |
| Install dependencies | `pip install -r requirements.txt` |
| Summarize a URL (CLI) | `python app/summarizer.py -u "<url>"` |
| Start the web UI | `python app/webui.py` |
| Build the container | `docker build -t web_summarizer .` |
| Run the container | `docker run -p 7860:7860 web_summarizer` |

## External dependency: ollama

Every model call uses `llama3:instruct` at `http://127.0.0.1:11434`. Start ollama and pull that model before you run the app.

Three modules each hard-code these values: `app/summarizer.py`, `app/yt_summarizer.py`, and `app/translator.py`. Change the model or the URL in all three together.

## Dependency versions

`requirements.txt` has no version pins, so a fresh install takes current PyPI releases. On Python 3.9 that is `huggingface_hub` 1.8.0, and `app/webui.py` stops at import with `ImportError: cannot import name 'HfFolder'`, because `gradio` 4.44.1 still imports `HfFolder`. On Python 3.12 that is `langchain` 1.5.2, and both entry points stop with `ModuleNotFoundError: No module named 'langchain.chains'`. `docker build` succeeds and the image exits for the first reason. Do not debug these as application defects; pin `huggingface_hub<1.0` to start the web UI on Python 3.9.

## Web UI

`app/webui.py` imports `summarizer`, `translator`, and `yt_summarizer` as top-level modules. Start it as a script from the repository root. With `huggingface_hub<1.0` installed, `python -m app.webui` fails with `ModuleNotFoundError: No module named 'summarizer'`. Without that pin, it fails earlier with the `HfFolder` `ImportError`.

The Gradio app listens on port 7860.

`app/webui.py` calls `demo.launch(server_name="0.0.0.0")` at module level. So `python app/webui.py` and `import webui` both start the server and do not return. Do not import the module to check its syntax. Stop the server with Ctrl-C.

With `huggingface_hub<1.0` on Python 3.9, a request to `http://localhost:7860/` returns status 200.

## Verification

- `app/summarizer.py` prints nothing: `main()` discards the summary. Call `load_document` and `setup_summarization_chain` from a script, or use the web UI, to see a summary.
- The repository has no tests and no linter configuration. Check a change by running the web UI or the CLI.

## If an instruction here is wrong

If a command in this file fails, or a path it names does not exist, and the working tree is at the commit the instruction was written for, report it.
When your session has the `report_instruction_issue` tool, call it with `instruction_type` `repo_instruction_file`, `source` `AGENTS.md`, and `repo_id` `github.com/kbtest1/easy-web-summarizer-kb`; include the file path, the line, the command that failed, and the observed output.
If your session has no such tool, tell the user instead. File one report per wrong instruction. Do not rewrite `AGENTS.md` unless the task asks for it.
