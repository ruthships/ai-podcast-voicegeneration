# End-of-Week Podcast Generator

Turns a weekly End-of-Week (EOW) email PDF into a polished 5–10 minute two-host podcast. Built for McKinsey colleagues who want to listen to their EOWs on the go.

The notebook:
1. Reads PDFs from a folder you point it at
2. Lets you pick a week
3. Extracts the text, writes a two-host podcast script
4. Generates the audio via the firm's OpenAI gateway

## Setup

### 1. Clone the repo

```bash
git clone https://github.com/ruthships/eow-podcast-voicegeneration.git
cd eow-podcast-voicegeneration
```

### 2. Install dependencies

```bash
pip install openai pdfplumber python-dotenv
```

### 3. Create a `.env` file

Copy the template and fill in your own values:

```bash
cp .env.example .env
```

Then open `.env` and set:

- **`OPENAI_API_KEY`** — your bearer token from the firm's AI gateway (this is *your* token, do not share it or commit it)
- **`OPENAI_BASE_URL`** — the gateway URL for your tenant (ask whoever shared this repo with you, or check the gateway docs internally)

The `.env` file is gitignored — it will never be committed.

### 4. Run the notebook

Open `eow_podcast_generator.ipynb` in Jupyter / VS Code and run cells top-to-bottom. The first cells set up paths and let you pick which week's EOW to process.

## What's in here

- `eow_podcast_generator.ipynb` — the notebook
- `.env.example` — template for your credentials (the real `.env` is gitignored)
- `.gitignore` — keeps secrets, audio output, and PDF inputs out of git

## Notes

- Generated audio files and source PDFs are gitignored so the repo stays small.
- The bearer token expires periodically — if calls start 401-ing, refresh it from the gateway and update your `.env`.
