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

## Container

`docker build` succeeds. The built image exits at start: `requirements.txt` has no version pins, and current PyPI releases of `huggingface_hub` break the `gradio` import with `ImportError: cannot import name 'HfFolder'`. Do not debug that exit as an application defect.

## Web UI

`app/webui.py` imports `summarizer`, `translator`, and `yt_summarizer` as top-level modules. Start it as a script from the repository root. `python -m app.webui` fails with `ModuleNotFoundError: No module named 'summarizer'`.

The Gradio app listens on port 7860.

## Verification

- `app/summarizer.py` prints nothing: `main()` discards the summary. Call `load_document` and `setup_summarization_chain` from a script, or use the web UI, to see a summary.
- The repository has no tests and no linter configuration. Check a change by running the web UI or the CLI.
