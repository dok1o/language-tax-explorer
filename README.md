# Language Tax Explorer

**Your language sets the price of AI.** An interactive explainer: the same 60 questions were asked in Kazakh, Russian and English to three open language models. A Kazakh speaker pays up to 2.4× more tokens and gets roughly half as many right answers.

The page goes through it step by step:

1. **Bytes**: why a Kazakh letter weighs twice as much in UTF-8
2. **Tokenizer**: train a toy BPE tokenizer and watch the gap grow
3. **Cost**: measured token ratios (cl100k_base, Qwen2.5)
4. **Quality**: measured accuracy for qwen2.5:3b, gemma2:2b, llama3.2:3b
5. **Calculator**: what the tax means for one person over a month
6. **Router**: picking the cheapest safe strategy per question
7. **Next**: where the research goes

## Data

60 questions × 3 languages, models qwen2.5:3b, gemma2:2b and llama3.2:3b via Ollama (temperature 0.5, 2 repeats), 1,080 answers in total. Tokenizers: tiktoken `cl100k_base`, `Qwen/Qwen2.5-0.5B`. These results are preliminary (n = 60).

## Run locally

It is a single static file. Open `index.html` in a browser; it needs no build step and no server.

---

Aisar Dugashev · Lyceum No. 134, Almaty · KIMEP AI Challenge 2026 · KAI Conference 2026
