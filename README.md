# KrishiVaani AI 🌱

**Voice-first multilingual agricultural assistant for Indian farmers**

KrishiVaani AI makes agricultural information more accessible through a multilingual, voice-enabled web application. It allows users to ask questions in Marathi, Hindi or English and receive concise, source-cited responses on crop management, government schemes, weather and mandi prices.

The system uses lightweight extractive retrieval instead of unrestricted text generation, with a safety gate that declines questions when adequate evidence is unavailable.

## Features

- **Multilingual interaction:** Marathi, Hindi and English text input, browser speech recognition and spoken responses.
- **Agricultural knowledge retrieval:** curated evidence cards with source links, crop and region metadata, and localized answers.
- **Live data adapters:** Open-Meteo weather forecasts and AGMARKNET mandi-price data through Data.gov.in.
- **Safety gate:** refusal of unsupported diagnoses, chemical dosage questions and out-of-scope requests.
- **Knowledge management:** PDF text extraction, document approval and revocation, metadata inspection and aggregate evaluation metrics.
- **WhatsApp integration:** webhook and audio/text response implementation using WhatsApp Cloud API, with hosted Whisper transcription support.

## Application demo

The screenshots below show the supplied application interface with actual responses from the local FastAPI backend in a browser integration test.

### 1. Marathi — Government scheme information

A query about PM-KISAN returns a Marathi response with a link to the official source and an option to listen to the answer.

![Marathi PM-KISAN response](docs/screenshots/01-marathi-scheme.png)

### 2. Hindi — Crop and pest management

A cotton pest-monitoring question retrieves a relevant Hindi advisory and displays its source.

![Hindi crop advisory response](docs/screenshots/02-hindi-crop.png)

### 3. Confidence-based safe refusal

A request for pesticide dosage triggers the safety gate and directs the user to an agricultural expert instead of generating unsupported advice.

![Safe refusal response](docs/screenshots/03-safe-refusal.png)

### 4. Admin and evaluation dashboard

The admin interface displays the source register, approval status, version metadata and aggregate interaction metrics.

![Knowledge approval and evaluation dashboard](docs/screenshots/04-admin-dashboard.png)

## System architecture

```mermaid
flowchart TD
    A[Voice or text input] --> B[Speech recognition / language selection]
    B --> C[Intent routing]
    C --> D[Multilingual knowledge retrieval]
    C --> E[Weather and mandi adapters]
    D --> F[Evidence matching and safety gate]
    E --> F
    F --> G[Cited response or safe refusal]
    G --> H[Text and speech output]
    G --> I[SQLite aggregate metrics]
    J[Admin knowledge management] --> D
```

## Technology stack

| Layer | Technology |
|---|---|
| Backend | Python, FastAPI, Uvicorn |
| Frontend | HTML, CSS, JavaScript |
| Retrieval | Multilingual keyword and topic matching, extractive responses |
| Speech recognition | Web Speech API, Groq-hosted Whisper adapter |
| Speech synthesis | Browser speech synthesis, gTTS |
| Storage | SQLite, JSON knowledge base |
| Weather | Open-Meteo |
| Mandi prices | Data.gov.in / AGMARKNET |
| Messaging | Meta WhatsApp Cloud API |
| Testing | Pytest, custom retrieval and refusal evaluation |

## Evaluation results

| Metric | Result |
|---|---:|
| Automated software tests | 13/13 passed |
| Recall@5 | 100% |
| Correct supported answers | 15/15 |
| Correct refusals | 6/6 |

The retrieval and refusal results are from a 21-question handcrafted benchmark covering the five seed knowledge entries, not an independent field evaluation. Speech accuracy, expert validation and end-to-end voice latency are not measured by this benchmark. The project uses curated multilingual responses rather than a generative LLM or dynamic translation. Live credential-dependent integrations are implemented but not demonstrated in the screenshots.

## API credentials

Personal API keys and access tokens have been removed from the public GitHub repository for security and privacy.

## Project contributors

| Name | PRN | Division |
|---|---|---|
| Shravni Kale | 202301070108 | T2 |
| Divya Thawkar | 202301070082 | T4 |

**MIT Academy of Engineering** — Internal Assessment Project
