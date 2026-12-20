# AI Text Summarizer

A lightweight browser-based text summarization tool built with React, Tailwind CSS, and JavaScript. It extracts key sentences from user-provided text using a simple word-frequency scoring method.

## Features
- Paste text into the input panel
- Word count display
- Adjustable summary length (1–10 sentences)
- Sentence scoring based on word frequency
- Toast notifications for empty input and completed summaries
- Responsive two-column interface

## How It Works
1. Splits input into sentences.
2. Counts frequency of words longer than three characters.
3. Scores sentences using word frequencies.
4. Gives first and last sentences a small score boost.
5. Selects highest-scoring sentences and returns them in original order.

> This is an extractive heuristic summarizer. It does not use a trained transformer model or generate new wording.

## Tech Stack
- HTML
- React 18 (CDN)
- JavaScript (Babel Standalone)
- Tailwind CSS 2.2 (CDN)

## Run Locally
Open `index.html` in a modern browser. Internet access is needed because React, Babel, and Tailwind are loaded from CDNs.

## Dataset
The provided `ml.csv` contains `id`, `article`, and `highlights` columns for possible experimentation/evaluation. The current HTML app does not load this dataset; it summarizes manually entered text. The CSV is large (about 50 MB), so use Git LFS or link it rather than commit directly.

## Limitations
- Basic punctuation-based sentence splitting
- Frequency scoring can favor repeated terms
- Output may retain redundancy
- Runs in-browser without an external AI API

## Future Improvements
- Robust sentence tokenizer
- Abstractive summarization with a pretrained NLP model/API
- File upload and summary export/copy
- Evaluate against dataset highlights using ROUGE

## Author
Shrivatsav Jayakumar
