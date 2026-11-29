Bolo Khata

A voice-first udhaar ledger for small shopkeepers. Say "Ramesh ne paanch sau udhaar liya" in Hindi, Punjabi or Hinglish and the app saves a dated entry with the customer's running balance.

Built by Prabhjot Singh (exoticx26@gmail.com) for Scaler x Wispr Flow Build for Bharat.

## Run it with Docker (one command)

```
docker compose up --build
```

Then open http://localhost:8080 in Chrome or Edge. No keys or setup needed. (The mic works on localhost.)

## Run it without Docker

No install, no API keys. Open `index.html` in Chrome or Edge (on Android or desktop). Voice needs an internet connection; the text box next to the mic works everywhere.

Live link: turn on GitHub Pages (Settings > Pages > main branch) and open the URL it gives you.

## Features

- Pick English, Hindi or Punjabi. All text, voice recognition and spoken replies follow it.
- Voice or typed entry, understood by a rule-based parser (digits and number words in Hindi, Punjabi, Hinglish and common English). Punjabi speech falls back to Hindi recognition if the browser lacks Punjabi support.
- Speech recognition shows its transcript for review before parsing; edit it or type an entry if needed.
- Confirmation card before saving, with editable name, amount and type.
- Passbook per customer, full history, and a spoken ledger read in the selected English, Hindi, or Punjabi language.
- Stop history narration at any time with the playback button.
- Spoken playback requires a matching speech voice to be installed in the browser or device.
- WhatsApp confirmation message for the customer.
- Data stays in the browser (localStorage). No backend, no login.

## Try

1. "Ramesh ne paanch sau udhaar liya"
2. "Ramesh ne do sau wapas diye"
3. Open Today and tap Hear it.

## Limits

Speech recognition quality depends on the browser, and Punjabi is the weakest. That is why every entry goes through a confirmation card.
