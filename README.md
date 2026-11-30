# Portfolio AI Assistant (Qwen2.5-3B Fine-Tuned)

Custom fine-tuned **Qwen2.5-3B-Instruct** model trained with **Unsloth (QLoRA)** on a bilingual (Persian/English) dataset to act as the personal portfolio assistant for Mohammadamin Mollakazemiha.

- **Model on Hugging Face (GGUF Q4_K_M):** [maminml2004/portfolio-ai-qwen2.5-3b](https://huggingface.co/maminml2004/portfolio-ai-qwen2.5-3b)
- **Base Model:** `unsloth/Qwen2.5-3B-Instruct-bnb-4bit`
- **Method:** QLoRA (r=16, alpha=16, 15 epochs on Tesla T4)

## Run Locally with Ollama
```bash
ollama run hf.co/maminml2004/portfolio-ai-qwen2.5-3b
