# ERIMS

An interactive Dhamm AI prototype for exploring electoral roll management workflows.

## Run locally

Requirements: Python 3 and a web browser. No packages need to be installed.

From this directory, run:

```sh
python3 -m http.server 8765 --bind 127.0.0.1
```

Open [http://127.0.0.1:8765](http://127.0.0.1:8765). Stop the server with `Ctrl+C`. If port 8765 is already in use, choose another port in the command and URL.

## Prototype features

- Dashboard and document workflow views.
- Search and filter fictional elector records, and inspect source details.
- Simulated document selection and OCR review.
- Print and CSV export of sample records.

## Limitations

This is a browser-only prototype with fictional data, not a production system. Selected files are not uploaded, processed, or persisted. OCR, authentication, permissions, secure storage, and persistent audit records are not implemented. Do not enter real electoral or personal data.

## Files

- `index.html` — application markup, styles, and JavaScript.
- `dhamm-ai-logo.png` — Dhamm AI logo, sourced from [dhamm.ai](https://dhamm.ai/).
