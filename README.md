# Local LLM Setup Guide 🤖

> Run LLMs locally on your machine. Ollama, MLX, llama.cpp — compared and benchmarked.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## Quick Start by Platform

### Mac (Apple Silicon)
```bash
# Fastest option: Ollama
brew install ollama
ollama run llama3:8b

# Apple-optimized: MLX
pip install mlx-lm
python -m mlx_lm.generate --model mlx-community/Meta-Llama-3-8B-Instruct-4bit
```

### Linux (NVIDIA GPU)
```bash
# Ollama with GPU
curl -fsSL https://ollama.com/install.sh | sh
ollama run llama3:8b

# llama.cpp with CUDA
git clone https://github.com/ggerganov/llama.cpp
cd llama.cpp && make LLAMA_CUDA=1
```

### Windows
```powershell
# Ollama installer
winget install Ollama.Ollama
ollama run llama3:8b
```

## Model Recommendations

| Use Case | Model | RAM | Speed |
|----------|-------|-----|-------|
| Code completion | CodeLlama 7B | 8GB | Fast |
| Chat / Q&A | Llama 3 8B | 8GB | Fast |
| Complex reasoning | Mixtral 8x7B | 32GB | Medium |
| Best quality | Llama 3 70B | 64GB | Slow |
| Tiny / embedded | Phi-3 Mini | 4GB | Very fast |

## Cost Comparison

| Option | Monthly Cost | Speed |
|--------|-------------|-------|
| GPT-4o API (1M tok/day) | ~$150/mo | Fast |
| Claude API (1M tok/day) | ~$90/mo | Fast |
| Local (Mac Studio M4) | $0/mo | Fast |
| Cloud GPU (A100) | ~$900/mo | Fastest |

## Related

- [Awesome Free APIs 2026](https://github.com/spinov001-art/awesome-free-apis-2026)
- [Academic Research Toolkit](https://github.com/spinov001-art/academic-research-toolkit)
- [Tutorial on Dev.to](https://dev.to/0012303/running-llms-on-apple-silicon-is-getting-serious-hypura-scheduler-194pts-on-hn-14od)

## License

MIT
