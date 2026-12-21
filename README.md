# ML-Based Resume Evaluator

**Upload a job description and a set of resumes, and get them ranked by how closely their meaning matches the job.**

![Three sample resumes ranked against a software engineer job description](docs/screenshot.png)

## Features

- Reads PDF, DOCX and TXT files
- Compares meaning, not only shared keywords, using sentence embeddings
- Explains each score with matching and missing terms, plus the resume passage closest to the job description (click a row to see it)
- Saves resumes and scores in a local SQLite database

## Tech stack

Python, Flask, sentence-transformers (`all-MiniLM-L6-v2`), spaCy, pdfplumber, python-docx, SQLite, Tailwind CSS, Docker

## How to run

```bash
pip install -r requirements.txt
python -m spacy download en_core_web_sm
python app.py
```

Open http://localhost:5000. The first start downloads the embedding model. Try it with the files in `sample_data/`.

Set `FLASK_DEBUG=1` to turn on debug mode.

With Docker:

```bash
docker build -t resume-evaluator .
docker run -p 7860:7860 resume-evaluator
```

Open http://localhost:7860.

## How it works

```mermaid
graph LR
    A[Job description] --> C[Extract text]
    B[Resumes] --> C
    C --> D[Clean and lemmatize with spaCy]
    D --> E[MiniLM embeddings]
    E --> F[Cosine similarity]
    F --> G[Score from 0 to 100]
    G --> H[Ranked list with reasons]
```

The score is `(cosine - 0.25) / 0.75 * 100`, limited to 0 to 100. A score of 70 or more is an "Excellent Match", and 30 or more is "Potential".

## Results

Scores for the three sample resumes:

| Resume | Software engineer job | Marketing and sales job |
|---|---|---|
| Python backend | **84.4** | 34.6 |
| Java developer | 58.9 | 25.0 |
| Marketing and sales | 33.4 | **81.6** |

The best fit comes first for both jobs. This is a small check on made-up samples, not a measure of accuracy.

## Limitations

- The score cutoffs were picked by hand and are not tuned on real hiring data.
- The embedding model reads only the first 256 tokens, so the end of a long resume does not affect its score.
- Skills come from spaCy's general entity labels, so company and place names can appear as skills.
- Uploaded files and extracted text are kept on disk with no login or automatic deletion. Do not host it publicly with real resumes.
- It has not been checked for bias. Use it to explore, not to make hiring decisions.

## What I learned

- Embeddings can match related wording that keyword methods such as TF-IDF miss, but the raw similarity needs rescaling before people can read it.
- A general entity recognizer is a weak skill extractor. A skills list or a trained model would work better.
- Resume text is untrusted input, so it must be escaped before it is shown on a page.

## License

[MIT](LICENSE)
