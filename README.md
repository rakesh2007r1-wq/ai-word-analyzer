# 💬 Client-Side AI Text Sentiment Analyzer

An interactive NLP web application that analyzes text sentiment in real-time, executing 100% inside the browser using WebAssembly and Transformers.js.

🚀 **Live Demo:** [Try the Live App Here](https://huggingface.co/spaces/12tyuo8y/ai-word-analyzer)

---

## 📌 Features
- **In-Browser Inference:** Powered by DistilBERT (`Xenova/distilbert-base-uncased-finetuned-sst-2-english`) via `@xenova/transformers`.
- **Zero Server Costs:** Operates entirely client-side without relying on paid backend APIs or server instances.
- **Visual Confidence Metrics:** Displays percentage accuracy and real-time progress bars for sentiment classification.

---

## 🛠️ Tech Stack
- **Front-End:** HTML5, CSS3, JavaScript (ES6+)
- **AI/ML Framework:** Transformers.js
- **Deployment Platform:** Hugging Face Static Spaces

---

## ⚙️ How It Works
1. User enters text input into the web interface.
2. On first execution, the lightweight DistilBERT model weights (~25MB) are loaded into browser memory.
3. Client-side Web Workers process tokenization and sequence classification natively.
4. Output probabilities are formatted into visual sentiment scores instantly.
