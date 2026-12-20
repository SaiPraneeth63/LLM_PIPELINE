# 🔍 LLM Pipeline Explorer

An interactive web interface designed to visualize and explain the core stages of a Large Language Model (LLM) pipeline—from raw text to next-token prediction.

## Website
https://saipraneeth63.github.io/LLM_PIPELINE/

## ✨ Features

* **Part 1 — Tokenizer:** Enter training sentences to build a vocabulary, then encode and tokenize custom sentences.
* **Part 2 — Embeddings in 3D:** Visualize sentences in a 3D space, switch between **Spelling-based** and **Meaning-based** embeddings, and add your own words or sentences to the plot.
* **Part 3 — Self-Attention:** Compute self-attention on a sentence with an optional **Causal mask** toggle to restrict words to attending only to earlier tokens.
* **Part 4 — Next-Token Prediction (Softmax & Temperature):** Choose a prompt, adjust the **Temperature** slider (0.1 to 2.0) to see how probability distributions sharpen or flatten, and sample the next word.

## 🛠️ Tech Stack

* **HTML5** — Semantic structure and interactive form controls
* **CSS3** — Layout, card styling, and responsive design

## 🚀 Getting Started

1. Clone or download this repository:
   ```bash
   git clone [https://github.com/YOUR-USERNAME/llm-pipeline-explorer.git](https://github.com/YOUR-USERNAME/llm-pipeline-explorer.git)