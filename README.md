# ML-Based Resume Evaluator

A premium, intelligent resume ranking system using Natural Language Processing (NLP) and Machine Learning (Cosine Similarity).

## Setup

1. **Install Dependencies**:
    ```bash
    pip install -r requirements.txt
    python -m spacy download en_core_web_sm
    ```

2. **Initialize Database**:
    ```bash
    python database.py
    ```

3. **Run Application**:
    ```bash
    python app.py
    ```

4. **Access UI**:
    Open [http://localhost:5000](http://localhost:5000) (For Local Usage if not Deployed)

## Features

- **Multi-Format Support**: Upload PDF, DOCX, or TXT for Job Descriptions and Resumes.
- **Advanced NLP**: Uses `spaCy` for text preprocessing (lemmatization, stop-word removal).
- **Intelligent Ranking**: Uses TF-IDF and Cosine Similarity to score candidates.
- **Premium UI**: Dark-themed, responsive interface built with Tailwind CSS.
- **Persistent Storage**: Saves all resumes and scores in a local SQLite database.

## Usage

1. Upload a Job Description (JD) file.
2. Upload one or more Resume files.
3. Click **Evaluate Capabilities**.
4. View the ranked list of candidates with their match scores.

## System Architecture

```mermaid
graph LR
    subgraph Input
        A[Job Description File] -->|raw file| C[Text Extractor]
        B[Resume Files] -->|raw files| C
    end

    subgraph Text Processing
        C -->|plain text| D[Text Cleaner]
        D -->|cleaned words| E[Word Scorer]
    end

    subgraph Matching and Ranking
        E -->|word importance scores| F[Similarity Calculator]
        F -->|match scores| G[Candidate Ranker]
    end

    subgraph Output
        G -->|ranked results| H[Results Saved to Database]
        G -->|ranked results| I[Ranked List Shown to User]
    end
```

### How It Works

| Step | What Happens |
|------|--------------|
| 1 | You upload a job description and one or more resumes — these can be PDF, Word, or plain text files |
| 2 | The app reads each file and pulls out all the text inside |
| 3 | The text is cleaned up — common filler words like "the" and "a" are removed, and each word is reduced to its base form (e.g. "running" becomes "run") |
| 4 | The app figures out which words matter most in the job description, then checks how often those same important words appear in each resume |
| 5 | Each resume gets a match score from 0 to 100 based on how closely its language lines up with the job description |
| 6 | All resumes are sorted from best match to worst, and the ranked list is saved so you can come back to it later |
