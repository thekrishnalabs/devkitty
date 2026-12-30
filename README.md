# DevKitty

<div align="center">

### The Fast, Privacy-First Developer Tools Suite & Mobile Mission Control

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)
[![Tools: 147+](https://img.shields.io/badge/Tools-147%2B-orange.svg?style=flat-square)](https://devkitty.lovable.app/tools)
[![Web: Live](https://img.shields.io/badge/Live_App-devkitty.lovable.app-blue.svg?style=flat-square)](https://devkitty.lovable.app)
[![Telegram: Bot](https://img.shields.io/badge/Telegram_Bot-@Devkittybot-2CA5E0.svg?style=flat-square&logo=telegram)](https://t.me/Devkittybot)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](https://github.com/thekrishnalabs/devkitty/blob/main/CONTRIBUTING.md)

**[Web App](https://devkitty.lovable.app)** • **[Documentation](https://devkitty.lovable.app/docs)** • **[Telegram Mini App](https://t.me/Devkittybot/app)** • **[Report Bug](https://github.com/thekrishnalabs/devkitty/issues)**

</div>

---

## 🌟 What is DevKitty?

**DevKitty** is an all-in-one, open developer workstation engineered for speed, privacy, and zero-friction developer productivity. It consolidates **147+ daily developer utilities** into a single cohesive, high-performance interface with dark **Carbon & Copper** aesthetics.

Most online developer tools are scattered across spammy websites that send private payloads, tokens, and credentials to third-party servers. **DevKitty runs client-side tools 100% inside your browser** — no data leaves your machine.

---

## ⚡ Core Capabilities

### 1. 🧰 147+ Client-Side Developer Tools
- **Data & Formatters:** JSON Formatter & Validator, XML, YAML, SQL Beautifier, CSV to JSON, TOML.
- **Crypto & Encoding:** JWT Decoder, Base64, URL Encoder, MD5/SHA-256/SHA-512 Hash Generators, HMAC, RSA Keypair Generator, UUID v4/v7.
- **Network & Security:** cURL to Fetch/Python/Node converter, HTTP Status Code Inspector, Subnet/CIDR Calculator, DNS Lookup.
- **Web & CSS:** CSS Minifier, Gradient Generator, Box Shadow Builder, Bezier Curve Tester, Flexbox/Grid Playground.
- **Time & Scheduling:** Cron Expression Explainer & Visualizer, Epoch/Unix Timestamp Converter, Timezone Diff.
- **Text & Code:** Regex Tester, Markdown Live Preview, Diff Checker, Code Screenshot Generator.

### 2. 📡 Webhook Inspector & Replayer
- Instant permanent webhook endpoint (`https://devkitty.lovable.app/api/public/hook/:token`).
- Live real-time incoming request feed with HTTP method, headers, query, and payload inspection.
- 1-tap **Copy as cURL** with sensitive token masking.
- Forward and replay payloads directly to local/staging URLs.

### 3. ⏱️ CronKit Monitor
- Zero-dependency cron heartbeat monitor.
- Automated health tracking: Healthy, Degraded, and Down status alerts.
- Instant webhook & Telegram channel alert notifications when a scheduled job misses its heartbeat.

### 4. 📱 Mobile Mission Control (Telegram Mini App)
- Native Telegram Mini App integration (`@Devkittybot`).
- Tap-friendly emergency dev tools on your phone without desktop clutter.
- Group & Channel bot integration for team developer utilities and instant incident alerts.

---

## 🛡️ Privacy & Security Guarantee

- **Zero Server Storage for Offline Tools:** Your JSON, JWT tokens, API responses, and database queries are processed entirely in browser memory.
- **No Third-Party Trackers:** No telemetry selling or invasive advertising.
- **Masked Secrets:** Webhook payloads and cURL generators automatically mask Authorization and Bearer tokens by default.

---

## 🏗️ Architecture & Tech Stack

- **Framework:** React 19 + TanStack Start (full-stack SSR/edge-ready architecture)
- **Styling:** Tailwind CSS v4 + Semantic Carbon & Copper Design System
- **Routing & State:** TanStack Router + TanStack Query
- **Edge Functions:** Cloudflare Workers runtime
- **Database / Auth:** Supabase (PostgreSQL with Row Level Security)
- **Telegram SDK:** WebApp SDK with Ed25519 signature verification

---

## 🚀 Quick Links & Getting Started

| Resource | Link | Description |
| :--- | :--- | :--- |
| **Production Web App** | [devkitty.lovable.app](https://devkitty.lovable.app) | Full desktop and mobile browser console |
| **Telegram Bot** | [@Devkittybot](https://t.me/Devkittybot) | Telegram Mini App and team bot alerts |
| **Developer Docs** | [/docs](https://devkitty.lovable.app/docs) | 180+ interactive guides and tool references |
| **Machine-Readable API** | [/llms.txt](https://devkitty.lovable.app/llms.txt) | LLM crawler-friendly API and tool directory |

---

## 🤝 Contributing

We welcome community contributions, bug fixes, and new tool proposals!

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingTool`)
3. Commit your Changes (`git commit -m "Add AmazingTool"`)
4. Push to the Branch (`git push origin feature/AmazingTool`)
5. Open a Pull Request

Please read our [Contributing Guidelines](CONTRIBUTING.md) and [Code of Conduct](CODE_OF_CONDUCT.md).

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---

<div align="center">

Made with ❤️ by **[Krishna Labs](https://github.com/thekrishnalabs)**

</div>
