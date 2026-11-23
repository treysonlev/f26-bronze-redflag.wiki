**Authors:** Trey Leverett

# Installing RedFlag

RedFlag has three parts that must all be running: the **browser extension**, the **backend** (the Flask program on your computer), and optionally the **database** (PostgreSQL in Docker).

## Prerequisites

- Google Chrome, or another Chromium-based browser such as Microsoft Edge.
- Python 3 with pip.
- Docker (only needed if you want the database; RedFlag currently works without it).

## Part 1: Start the database (optional)

With the database running, RedFlag saves claims it has already analyzed and reuses those results. Without it, the backend still works but cannot save anything.

1. Open a terminal in the `docker` folder of the project.
2. Copy the example settings: `cp .env.example .env`
3. Start PostgreSQL: `docker compose up -d`
4. Confirm it is running: `docker compose ps` — the `redflag-db` container should show "running".

To stop it later, run `docker compose down`. Your saved data stays in the Docker volume.

## Part 2: Start the backend

1. Open a terminal in the `RedFlag-Extension-Demo/backend` folder.
2. Copy the example settings: `cp .env.example .env`. The file points RedFlag at the LLM service (`LLM_API_URL`) and holds the key (`LLM_API_KEY`). Never commit your real `.env` file.
3. Install the Python dependencies: `python -m pip install -r requirements.txt`
4. Start the server: `python app.py`
5. Verify it is running by opening http://127.0.0.1:5000 in your browser. The page should display "RedFlag backend is running!"

**Keep this terminal window open.** RedFlag only works while the backend is running.

## Part 3: Install the extension

1. Download or clone the project and unzip it if needed.
2. Open `chrome://extensions` in Chrome (or `edge://extensions` in Edge).
3. Turn on **Developer mode** (top right of the page).
4. Click **Load unpacked** and select the `RedFlag-Extension-Demo` folder.
5. Pin RedFlag from the browser's Extensions menu (the puzzle-piece icon) so the icon stays in the toolbar.

## Related Pages

- [[Checking a Webpage]]
- [[Limitations and Tips]]
- [[RedFlag Extension Popup]]
