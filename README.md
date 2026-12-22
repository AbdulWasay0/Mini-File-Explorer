# Mini File Explorer

An operating systems project that pairs a browser-based file manager with a local Flask server. It demonstrates filesystem metadata, permissions and background tasks through a familiar folder interface.

[Application source](OS%20Project/OS%20project/) · [Project report](OS%20Project/OS%20Lab%20Project%202.pdf) · [Original notes](OS%20Project/Read%20Me.txt)

## Set up a local demo

1. Install Python 3 and open [app.py](OS%20Project/OS%20project/app.py).
2. Replace the machine-specific `BASE_DIR` assignment with a dedicated, empty practice directory. For example, use `BASE_DIR = os.path.abspath("../explorer-demo")` when launching from the application directory.
3. From the repository root, run the following commands in a virtual environment.

```bash
cd "OS Project/OS project"
python -m pip install Flask flask-cors
python app.py
```

Open [127.0.0.1:5000](http://127.0.0.1:5000). The server creates the configured directory if it is missing.

> Use disposable files and keep the development server local. The application performs real filesystem operations, including deletion and permission changes. It runs with Flask debugging enabled.

## Try the file operations

Create two folders and a test file. Rename the file, inspect its metadata, then copy it to the second folder. Compare the result with a move, which changes the location of the original. Permission behaviour depends on the host operating system.

## How background work is tracked

The [JavaScript client](OS%20Project/OS%20project/script.js) submits a copy or move to `POST /threaded_operation`. Flask starts a worker thread and returns a task ID. The client polls `GET /status/<task_id>` to follow progress while the interface remains available.

| Operation | Routes |
| --- | --- |
| Browse and inspect | `/list`, `/metadata`, `/download` |
| Modify files and folders | `/create`, `/rename`, `/delete`, `/chmod` |
| Copy or move | `/threaded_operation`, `/status/<task_id>` |
