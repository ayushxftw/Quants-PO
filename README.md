# QuantEdge - Quant Progress Tracker

A browser-based progress tracking and revision dashboard for banking exam quantitative aptitude preparation.

## Run locally

Open `index.html` directly in a modern browser, or serve the folder:

```powershell
python -m http.server 8080
```

Then visit `http://localhost:8080`.

## Features

- Topic and chapter progress tracking
- Practice analytics and daily goals
- Formula and shortcut repository
- Error vault and revision planning
- Local browser persistence and JSON backup/restore
- Optional Firebase cloud persistence when configured

## Data storage

The app uses IndexedDB and localStorage for local persistence. Firebase integration is environment-dependent and falls back to local storage when no Firebase configuration is available.
