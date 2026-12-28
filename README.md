# Shetkari AI - AI Based Multilingual Agricultural Agricultural Assistant.

A regional-language AI crop-advisory chatbot designed to help farmers get practical guidance on crops, diseases, and real-time weather conditions.

- **Full Project Report (PDF):** [Read the Project Report](./docs/Shetkari_AI_Report.pdf)

## Features
- **Regional-Language Advisory:** Answers farming queries related to crops and diseases in accessible local language.
- **Live Weather Integration:** Fetches real-time weather data (`weather.py`) to provide context-aware recommendations.
- **Clean Web Interface:** Built with Streamlit (`app.py`) using custom CSS for an intuitive, easy-to-use layout.

## Tech Stack
- **Language:** Python
- **Frontend / UI:** Streamlit
- **AI Engine:** Google Gemini API
- **Weather Data:** OpenWeatherMap API

## Project Structure
```text
Shetkari-Crop-AI/
├── app.py                # Main Streamlit app and UI layout
├── weather.py            # Live weather fetching module
├── requirements.txt      # Python dependencies
├── docs/
│   └── Shetkari_AI_Report.pdf
└── screenshots/
    └── ui-demo.png
