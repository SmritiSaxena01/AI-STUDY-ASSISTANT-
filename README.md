# AI Resume Analyzer

A Gradio-based web app that analyzes resumes, generates LinkedIn posts, and merges PDFs using Groq's Llama model!

## Features

- Resume analysis with ATS score, summary, skills, strengths, weaknesses, missing skills, and HR feedback
- LinkedIn post generation based on resume
- PDF merging functionality

## Installation

1. Clone the repository
2. Create a virtual environment (optional but recommended)
3. Install dependencies: `pip install -r requirements.txt`
4. Create a `.env` file and add your Groq API key (see `.env.example`)

## Usage

### Local Development

Run the app:

```bash
python app.py
```

Then open your browser and go to http://127.0.0.1:7860

### Deployment on Render

1. Create a new Web Service on Render
2. Connect your GitHub repository
3. Set the following:
   - **Build Command**: `pip install -r requirements.txt`
   - **Start Command**: `python app.py`
4. Add an environment variable: `GROQ_API_KEY` with your actual API key

## Files

- `app.py`: Main application code
- `requirements.txt`: Python dependencies
- `.env.example`: Example environment variables file
- `.gitignore`: Git ignore rules
- `README.md`: This file
