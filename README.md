# Ochre — LLM Playground

A hands-on, high-performance LLM playground built with modern browser standards. Tune model parameters, shape your prompt, analyze prompt quality in real-time, and watch every token stream in with millisecond-precision performance metrics.

![Ochre LLM Playground](https://img.shields.io/badge/status-active-success.svg)
![License](https://img.shields.io/badge/license-MIT-blue.svg)

---

## ✨ Features

- **Direct-to-Provider Streaming**: Connects directly from your browser to the [Groq API](https://console.groq.com) for ultra-low latency token generation.
- **Client-Side Privacy**: Your API key stays strictly in your browser (optional `sessionStorage` persistence). It never hits any intermediate backend or proxy.
- **Multi-Model Support**:
  - `Llama 3.3 · 70B` (`llama-3.3-70b-versatile`)
  - `Llama 3.1 · 8B` (`llama-3.1-8b-instant`)
  - `GPT-OSS · 120B` (`openai/gpt-oss-120b`)
  - `GPT-OSS · 20B` (`openai/gpt-oss-20b`)
  - `Qwen 3 · 32B` (`qwen/qwen3-32b`)
  - **Dynamic Model Refresh**: Query Groq's `/openai/v1/models` in real time to fetch newly released models for your account.
- **Full Hyperparameter Control**:
  - **Temperature**: Live slider (0.00 to 2.00) from *Precise* to *Creative*.
  - **Max Tokens**: Slider from 64 to 8,192 tokens.
  - **System Prompt**: Set custom role instructions, tone, and operational rules.
  - **Stop Sequences**: Up to 4 custom stop sequences.
  - **Top P**: Nucleus sampling control.
- **Real-Time Prompt Signals & Analysis**:
  - Live character and word counters.
  - Heuristic-based Prompt Quality Score (0–100%) checking for clear instructions, context length, specific constraints, and output format requests.
  - Estimated input token calculation.
- **Live Response & Performance Metrics**:
  - **TTFT (Time to First Token)**: Instant response latency in milliseconds.
  - **Total Generation Time**: Total duration in seconds.
  - **Generation Speed**: Tokens per second (tok/s).
  - **Token Usage Breakdown**: Input tokens, completion tokens, and total tokens.
- **Refined UX & Keyboard Shortcuts**:
  - `⌘ + Enter` / `Ctrl + Enter` to send prompt.
  - `Escape` to stop/abort generation in flight.
  - One-click copy for model responses.
  - Preset inspiration prompts to jumpstart conversations.
  - Fully responsive layout for desktop, tablet, and mobile screens.

---

## 🚀 Quick Start

Because Ochre runs 100% in the browser, no compilation, bundler, or backend server is required.

### 1. Run Locally

You can serve the directory with any static file server:

#### Using Python 3
```bash
python3 -m http.server 3000
```
Open [http://localhost:3000](http://localhost:3000) in your browser.

#### Using Node.js (`npx serve`)
```bash
npx serve .
```

#### Using VS Code
Open the project in VS Code and click **Go Live** with the [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) extension.

---

## 🔑 Groq API Key Setup

1. Sign up for a free Groq Cloud account at [console.groq.com](https://console.groq.com).
2. Generate an API Key under [API Keys](https://console.groq.com/keys).
3. Paste your key into the **API KEY** input in the left panel.
4. (Optional) Check **Remember this session** to store the key in your browser's session storage while the tab remains open.

---

## 🌐 Deployment

You can deploy this playground anywhere with static hosting:

### Deploy to Vercel
```bash
npx vercel
```

### Deploy to GitHub Pages
1. Go to repository **Settings** > **Pages**.
2. Select **Branch**: `main`, Folder: `/ (root)`.
3. Save to publish instantly.

---

## 🛠️ Tech Stack

- **HTML5 & CSS3**: Vanilla CSS with modern custom properties, CSS Grid, Flexbox, and fluid typography (`DM Sans`, `DM Mono`, `Space Grotesk`).
- **JavaScript (ESNext)**: Vanilla JS with Server-Sent Events (SSE) streaming via the Fetch and ReadableStream APIs, AbortController for request cancellation, and high-resolution timing via `performance.now()`.

---

## 📄 License

MIT License. Feel free to fork, adapt, and build upon this playground.
