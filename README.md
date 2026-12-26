![Sattu Sai Krishna — Python Backend and Applied AI, Chennai, India](./profile-banner.svg)

I build **Python APIs and AI applications**. My projects range from a college assistant that searches course material to a Windows app that runs a language model locally.

[Connect on LinkedIn](https://linkedin.com/in/sattu-sai-krishna-16b7b12bb) · [Browse repositories](https://github.com/Sattu-sai-krishna?tab=repositories)

## Tech stack

![Python, FastAPI, scikit-learn, Docker, Git, React, TypeScript and Tailwind CSS](https://skillicons.dev/icons?i=python,fastapi,sklearn,docker,git,react,ts,tailwind&theme=dark)

**AI tools** · LangGraph · FAISS · Ollama · Faster-Whisper · XGBoost

## Featured work

| Project | What it does | Explore the code |
| :--- | :--- | :--- |
| **[College AI Assistant](https://github.com/Sattu-sai-krishna/college-ai-assistant)** | Answers student questions using document retrieval, with support for audio and image uploads. | [FastAPI routes](https://github.com/Sattu-sai-krishna/college-ai-assistant/blob/main/backend/main.py) |
| **[JARVIS Desk](https://github.com/Sattu-sai-krishna/jarvis)** | Streams local Llama 3.2 responses through Ollama and handles reminders and app launches through separate commands. | [Desktop app](https://github.com/Sattu-sai-krishna/jarvis/blob/main/desktop.py) · [Tests](https://github.com/Sattu-sai-krishna/jarvis/blob/main/test_desktop.py) |
| **[FIFA Rating Predictor](https://github.com/Sattu-sai-krishna/fifa_static_model)** | Compares linear regression, random forest and XGBoost on synthetic player data and serves predictions through an API. | [Training](https://github.com/Sattu-sai-krishna/fifa_static_model/blob/main/src/train.py) · [API](https://github.com/Sattu-sai-krishna/fifa_static_model/blob/main/app/api.py) |

## Inside the College AI Assistant

**How does a student go from a lecture recording to an answer?**

1. **Upload** — The `POST /upload` endpoint accepts lecture audio. Faster-Whisper converts speech to text for retrieval.
2. **Search** — The assistant uses FAISS to find passages relevant to the student's question.
3. **Answer** — The `POST /agent/ask` route invokes a LangGraph workflow and returns the answer with the steps the agent took.

[View the architecture and setup guide](https://github.com/Sattu-sai-krishna/college-ai-assistant#readme)

<details>
<summary><strong>Explore the ML pipeline and desktop tests</strong></summary>

### From player attributes to an API prediction

[Generate 5,000 synthetic players](https://github.com/Sattu-sai-krishna/fifa_static_model/blob/main/src/generate_data.py) → [Compare regression models](https://github.com/Sattu-sai-krishna/fifa_static_model/blob/main/src/train.py) → [Serve predictions with FastAPI](https://github.com/Sattu-sai-krishna/fifa_static_model/blob/main/app/api.py)

The synthetic dataset makes the pipeline reproducible without a separate download. Performance on real player data would need a separate evaluation.

### Testing a local AI assistant

The [JARVIS test suite](https://github.com/Sattu-sai-krishna/jarvis/blob/main/test_desktop.py) covers response streaming, reminders, system status and command safety. The [Windows guide](https://github.com/Sattu-sai-krishna/jarvis/blob/main/DESKTOP.md) explains how to run the app locally.

</details>

## GitHub activity

<img width="49%" alt="GitHub stats" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Sattu-sai-krishna&theme=tokyonight"> <img width="49%" alt="Languages by repository" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=Sattu-sai-krishna&theme=tokyonight">
