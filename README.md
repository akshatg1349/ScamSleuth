# ScamSleuth

ScamSleuth is a scam detection tool that helps users check suspicious texts, emails, and screenshots before taking action. Users can upload an image, and the app extracts text using OCR, analyzes the content for scam indicators, and shows a clear result with scam probability, risk level, extracted text, and red flags.

## Why ScamSleuth?

Online scams often appear during everyday tasks through text messages, emails, social media messages, and fake payment links. ScamSleuth helps reduce confusion by quickly identifying suspicious signals and explaining why a message may be risky.

## Features

- Upload screenshots of texts, emails, or suspicious messages
- Extract text from images directly in the browser using `tesseract.js`
- Analyze extracted text with JavaScript-based scam detection rules
- Show probability of scam
- Display scam risk level: Low, Medium, High, or Very High
- Explain why a message was flagged
- Show extracted text for user verification

## How It Works

1. The user uploads a screenshot.
2. The app uses OCR through `tesseract.js` to read text from the image.
3. The extracted text is analyzed with rule-based JavaScript logic in `src/App.jsx`.
4. The app checks for common scam indicators such as:
   - Urgent language
   - Suspicious links
   - Generic greetings
   - Password or login requests
   - Money-related requests
   - Reward bait
   - Brand impersonation
5. ScamSleuth displays the result, scam probability, risk level, extracted text, and red flags.

## Tech Stack

- React
- Vite
- JavaScript
- HTML
- CSS
- Tesseract.js
- Vercel

## Run Locally

Install dependencies:

```bash
npm install
```

## Build for Production

Create a production build:

```bash
npm run build