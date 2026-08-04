# 🚀 Form Prompting Studio

> **Deterministic Context Engineering & Universal Prompt Builder**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![HTML5](https://img.shields.io/badge/HTML5-Single--File-orange.svg)]()
[![Free AI APIs](https://img.shields.io/badge/AI-Gemini%20%7C%20Groq%20%7C%20OpenRouter-purple)]()

**Form Prompting Studio** is a lightweight, zero-dependency, privacy-first web utility designed to structure, sanitize, and optimize raw prompts for LLMs (ChatGPT, Claude, Gemini, DeepSeek, etc.). 

It enforces **Context Engineering principles** by wrapping system roles, background data, constraints, and instructions inside strict XML tag boundaries (`<system>`, `<context>`, `<constraints>`, `<instructions>`) to eliminate hallucinations and system prompt injections.

---

## ✨ Features

- 🔒 **100% Privacy-First & Client-Side:** No backend server! All API keys and input data are processed in your browser and saved strictly in your local `localStorage`.
- ⚡ **Offline Deterministic Sanitizer:** Includes a regex-based non-AI engine that cleans extra whitespace, normalizes abbreviations, escapes malicious injection tags, and capitalizes sentences without calling any API.
- 🚀 **Multi-Provider AI Optimization:** Optional integration with top **100% FREE API Providers**:
  - **Google Gemini 1.5 Flash** (Free Tier via Google AI Studio)
  - **Groq AI** (Ultra-fast Llama 3.1)
  - **OpenRouter** (Free DeepSeek V3 / R1 & Llama models)
- 📋 **One-Click Live XML Preview:** Live updating preview with instant **Copy to Clipboard** support.
- 📊 **Real-time Analytics:** Tracks estimated token usage, character counts, and token savings percentage.
- 🎯 **Universal Domain Presets:** One-click templates for:
  - 📊 **Stock & Financial Analysis**
  - 📧 **Professional Email Writing**
  - ✍️ **Blog & Social Media Posts**
  - 💼 **Executive Business Summaries**
  - 👨‍💻 **Code Refactoring & Bug Fixing**
- 🌙 / ☀️ **Dark & Light Mode:** Toggle UI themes with automatic persistence.

---

## 🛠️ How It Works (The Form Prompting Architecture)

Rather than passing unstructured free-form text to AI models, this studio organizes inputs into structured XML blocks:

```xml
<system>
You are an expert [Role / Persona].
Follow instructions strictly. Use <thinking> tags to plan before answering.
</system>

<context>
[Raw Document, Code, Financial Data, or Background Info]
</context>

<constraints>
- [Boundaries, Negative Constraints, Rules]
- Output Format required: [Selected Style]
</constraints>

<instructions>
[Action Step 1]
[Action Step 2]
</instructions>
