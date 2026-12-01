# 🤖 Ollama Bangla

**A Bangla-speaking local AI — runs fully on your own computer. No key, no account, no cloud.**

## ✨ Features

- `Modelfile` — builds a `bangla` model from `qwen2.5:7b` with a Bangla system prompt: replies in Bangla by default, in Banglish if you write Banglish, short answers first, code explained in Bangla.
- `chat.sh` — terminal chat: `./chat.sh [model]`, type in Bangla, type `/quit` to exit. It checks that Ollama is running first.
- 4096-token context, temperature 0.7 — tuned for everyday Bangla chat.

## 🚀 How to use

```bash
# 1. Install Ollama
curl -fsSL https://ollama.com/install.sh | sh

# 2. Download the base model
ollama pull qwen2.5:7b

# 3. Create the Bangla model from this repo's Modelfile
ollama create bangla -f Modelfile

# 4. Chat in Bangla
ollama run bangla
```

Or skip step 4 and use the chat script instead:

```bash
./chat.sh
```

## ⚠️ Honest limits

- Answer quality depends on the base model (`qwen2.5:7b`) — a 7B local model, not a frontier cloud model. It can be wrong; it says so in Bangla instead of guessing when it does not know.
- Needs a few GB of disk for the model and enough RAM/CPU (or a GPU) to run it at a good speed.
- The model only knows what it was trained on — it has no live internet access.

## 🇧🇩 বাংলা

**ওলামা বাংলা — নিজের কম্পিউটারে চলা বাংলা এআই।**

- কোনো API key লাগবে না, কোনো অ্যাকাউন্ট লাগবে না — সব আপনার কম্পিউটারেই চলে
- বাংলায় উত্তর দেয়, Banglish লিখলে Banglish-এ উত্তর দেয়
- কোড বাংলায় বুঝিয়ে দেয়, কোডের কমেন্ট ইংরেজিতেই থাকে

## 🔗 Related repos

Most repos in this cluster are lightweight wrappers and guides around existing local-LLM tools — they add Bangla prompts, configs and start scripts, not a new model or app. Each one covers a different tool, so pick the one that matches how you want to run a local model.

**Run a model:**

- [jan-bangla](https://github.com/tunnabri-ops/jan-bangla) — Offline Bangla AI chat (Jan) — small-model presets in `models.json` and Bangla prompts
- [textgen-bangla](https://github.com/tunnabri-ops/textgen-bangla) — Bangla assistant character and start scripts for the text-generation-webui chat app
- [llama-cpp-bangla](https://github.com/tunnabri-ops/llama-cpp-bangla) — Bangla terminal chat and a local OpenAI-compatible API server with llama.cpp
- [vllm-bangla](https://github.com/tunnabri-ops/vllm-bangla) — GPU vLLM server (`serve-bangla.sh`) and a stdlib-only Python client for Bangla Q&A
- [open-webui-bangla](https://github.com/tunnabri-ops/open-webui-bangla) — Bangla web chat (Open WebUI) on Docker with Ollama and 3 starter Bangla prompts
- [libre-webui-bangla](https://github.com/tunnabri-ops/libre-webui-bangla) — Bangla web chat (Libre WebUI) with local Ollama plus Groq, OpenRouter, Gemini, Mistral and DeepSeek
- [lobe-chat-bangla](https://github.com/tunnabri-ops/lobe-chat-bangla) — Self-hosted Bangla chat (LobeChat) with 6 ready Bangla assistants
- [anythingllm-bangla](https://github.com/tunnabri-ops/anythingllm-bangla) — Chat with your own documents in Bangla (AnythingLLM + local Ollama)
- [continue-bangla](https://github.com/tunnabri-ops/continue-bangla) — Bangla-first AI coding assistant config, prompts and rules for VS Code (Continue)
- [aider-bangla](https://github.com/tunnabri-ops/aider-bangla) — Bangla terminal pair-programming config (Aider + local Ollama coder model, auto-commit off)
- [cline-bangla](https://github.com/tunnabri-ops/cline-bangla) — Bangla project rules (`.clinerules`) for the Cline AI coding assistant
- [langchain-bangla](https://github.com/tunnabri-ops/langchain-bangla) — Bangla chat app with conversation memory and a Bangla summariser (LangChain + Ollama)

**The original Bangla LLM work in this org:**

- [llm-bd](https://github.com/tunnabri-ops/llm-bd) — a Bangla language model built from scratch (64M parameters, PyTorch), with its own pretraining and fine-tuning data — the model-building work behind this cluster of guides and wrappers.
## 📄 License

MIT — use it however you like.
