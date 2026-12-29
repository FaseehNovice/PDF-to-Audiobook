# PDF to Audiobook

A Python script that reads a PDF aloud using your computer's text-to-speech voice.

## How it works

1. A file dialog opens so you can pick a PDF.
2. PyPDF2 extracts the text from each page.
3. pyttsx3 reads it out, page by page. It works offline.

## Running

```bash
pip install pyttsx3 PyPDF2
python main.py
```
