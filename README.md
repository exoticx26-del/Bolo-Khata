# Bolo Khata

Bolo Khata is a multilingual voice and text-based loan ledger for English, Hindi, and Punjabi. It helps users record money given and received, review balances, and share reminders on WhatsApp.

## Run locally

```bash
docker compose up --build
```

Open `http://localhost:8080`.

## Run with Docker

```bash
docker build -t bolo-khata .
docker run --rm -p 8080:80 bolo-khata
```

## Features

- English, Hindi, and Punjabi interfaces
- Voice and typed entry
- Home, customer, history, and daily summary views
- Loan and repayment balances
- WhatsApp sharing
- Browser local-storage persistence
