# Generative (genAi) introduction

### 1. What is generative ai

Generative AI is a `branch of artificial intelligence` that creates new content—like text, images, video, audio, code, or synthetic data—based on patterns it learned from `existing data`. Instead of just sorting, labeling, or predicting from data like traditional AI often does, it produces fresh outputs in response to a prompt. Generative ai is powered by large model like GPT, Gemini trained on huge dataset.

There can be 5 types of genAI:

- Text generation - write articles, code, stories
- Image generation - make art, logos, design
- Audio generation - voice cloning, music creation
- Video generation - create ai videos
- Code generation - write and explain code

### 2. What is the difference between generative Ai vs traditonal ai?

Traditional AI analyzes and predicts from existing data, while Generative AI creates brand-new content.

Traditional AI (often called discriminative AI) looks at data to spot patterns, classify items, or forecast numbers based on `strict rules` or `historical trends`. Generative AI uses `deep learning` to understand the underlying structure of data so it can produce original text, code, images, or audio.

### 3. What is an AI Model?

An AI model is a computer program trained on data to recognize patterns and make decisions or predictions without being explicitly programmed step-by-step.

Think of a model as a mathematical brain saved as a massive `file of numbers (called parameters or weights)`. During training, the software adjusts these numbers until it gets good at a specific task—like recognizing a cat in a photo or translating English to Bengali.

### 4. What is an LLM?

LLM stands for Large Language Model. It is a `specific type of generative AI model` trained on massive amounts of text (books, articles, websites, and code) to understand and generate human language.

- `"Large"` : Refers to both the huge amount of text it studied and the billions (or trillions) of parameters inside it.

- `"Language"` : Means it specializes in text and code rather than images or audio.

- `How it works` : At its core, an LLM is a sophisticated next-word predictor. When you ask a question, it calculates the most logical sequence of words to form a helpful answer.

- `Examples` : GPT-4o / o3 (OpenAI), Claude 3.7 / 4 (Anthropic), Gemini (Google), and Llama (Meta).

### 5. Is Claude Code an LLM or an AI Model?

`Neither`. Claude Code is an AI agent (specifically, a command-line software wrapper or harness) created by Anthropic.

- `The Harness (Claude Code)` : It is the terminal tool you install on your computer. It gives the `AI "hands"` so it can read your project files, run terminal commands, and edit code directly.

- `The Brain (The Model / LLM)` : Claude Code relies on an underlying LLM—such as `Claude Sonnet` or `Claude Opus` to do the actual thinking and generate the code.

### 6. What is difference between GPT vs ChatGPT?

GPT is the underlying `AI model (the "brain")`, while ChatGPT is the user-facing app and website built on top of that model.

`Think of it like a car`: GPT is the engine, and ChatGPT is the complete car with a steering wheel, dashboard, and seats that allow you to actually drive it

| Feature           | GPT                                                                                             | ChatGPT                                                                                                 |
| :---------------- | :---------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------ |
| What it is        | A family of Large Language Models (LLMs) created by OpenAI.                                     | A web and mobile chatbot application created by OpenAI.                                                 |
| Role              | Processes text and generates predictions (the core intelligence).                               | Provides the interface, chat history, web browsing, and file uploads                                    |
| How you access it | Via an API (for developers building their own apps) or inside ChatGPT. GPT-4o, GPT-4.5, GPT-3.5 | Directly through chatgpt.com or the ChatGPT mobile/desktop apps.The ChatGPT website or iOS/Android app. |
|                   |

#### How They Work Together

1. `GPT` alone is just raw code and weights sitting on a server. If you send it a prompt directly through an API, it simply returns text—it `doesn't remember past conversations` or search the web on its own.

2. `ChatGPT` wraps around `GPT` to make it practical for everyday users. It adds memory across messages, voice mode, image generation, and buttons so you don't need to write code to talk to the model.

3. `Other apps use GPT too` : Because OpenAI lets developers connect to `GPT models via API`, thousands of third-party apps `(like coding tools or customer support bots)` are powered by GPT behind the scenes without being ChatGPT.

### 7. does all llm is ai model or all model is llm?

All LLMs are AI models, but not all AI models are LLMs.

Think of it like squares and rectangles—or dogs and animals: every dog is an animal, but not every animal is a dog.

#### The AI Hierarchy

AI Model is the `broad umbrella term` for any program `trained on data` to recognize patterns or make predictions. LLM (Large Language Model) is just one specific category under that umbrella that focuses on `human language and text.`

- `Every LLM is an AI model` : Models like GPT-4o, Claude, and Llama are all AI models because they use `neural networks and learned parameters to process data`.

- `Many AI models are NOT LLMs` : Thousands of AI models do not work with text at all. Examples include:
  - `Image generators` (e.g., Midjourney, Stable Diffusion) — trained on images rather than just language.
  - `Audio & speech models` (e.g., Whisper, ElevenLabs) — built to transcribe or generate voice.
  - `Vision models` (e.g., YOLOv8) — built to detect objects in cameras and video.

  - `Prediction & recommendation models` — built to forecast weather, spot credit card fraud, or recommend videos.

#### Quick Summary

- AI Model = Any trained AI "brain" (broad category).
- LLM = A specific type of AI brain trained specifically on text and code.
