# Personal Twin AI Agent

A small Gradio chat app that answers career and background questions as a digital twin. It uses the Google Gemini API through its OpenAI-compatible endpoint and loads profile information from local files.

## Requirements

- Python 3.12 or later
- [`uv`](https://docs.astral.sh/uv/)
- A Google AI API key
- Optional: a Pushover account and app credentials for notifications

## Setup

1. Clone or download this project and open a terminal in its folder.
2. Install the dependencies:

   ```powershell
   uv sync
   ```

3. Create a `.env` file in the project folder:

   ```dotenv
   GOOGLE_API_KEY=your_google_api_key

   # Optional: used to send collected follow-up and question notifications
   PUSHOVER_TOKEN=your_pushover_application_token
   PUSHOVER_USER=your_pushover_user_key
   ```

   Keep `.env` private. The repository ignores it, along with local profile and contact data.

4. Add your own profile files locally. The app expects:

   - `workSpace/twin/summary.txt`
   - `workSpace/twin/profile.pdf`

   These files are intentionally not included in this public project. Add your own information before starting the app.

## Run

Start the app from the project folder:

```powershell
uv run python app.py
```

The Gradio chat page should open in your browser. If it does not, follow the local URL printed in the terminal.

## Project files

- `app.py` â€” starts the Gradio chat interface and sends messages to Gemini.
- `context.py` â€” builds the assistant instructions from the local profile summary and PDF.
- `tools.py` â€” defines notification tools for follow-up requests, off-topic questions, and unanswered questions.
- `styles.py` â€” provides example prompts shown in the chat UI.
- `workSpace/twin/summary.txt` and `workSpace/twin/profile.pdf` â€” local profile sources you provide for the assistant; they are not included in this repository.

The profile files are read when the app starts. Keep them private and update them with information you want the digital twin to use. The notification tools send their messages through Pushover when configured.

