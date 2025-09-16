# 📘 Large Text Summarizer using Map-Reduce (FLAN-T5)

## 🔹 Overview
This project implements **automatic summarization for long text files** using a **Map-Reduce algorithm** with the **FLAN-T5** model (via Hugging Face + LangChain).  
It is designed to handle documents that exceed the context window of LLMs by breaking them into smaller chunks and combining partial summaries into a coherent final summary.

---

## 🔹 Algorithm Used: Map-Reduce Summarization
1. **Chunking**  
   - The document is split into overlapping chunks using `RecursiveCharacterTextSplitter`.  
   - This ensures no information is lost at chunk boundaries.

2. **Map Phase**  
   - Each chunk is summarized independently using a concise summarization prompt.  
   - This produces a set of partial summaries.

3. **Reduce Phase**  
   - All partial summaries are merged and de-duplicated.  
   - The final output includes:
     - A short abstract (2–3 sentences)  
     - 8–12 bullet points covering key details  
     - 3 short keywords/tags  

---

## 🔹 Tech Stack
- **Python**
- **Google Colab / Jupyter Notebook**
- [Hugging Face Transformers](https://huggingface.co/transformers/)  
- [LangChain](https://www.langchain.com/)  
- Model: [`google/flan-t5-large`](https://huggingface.co/google/flan-t5-large) (open access, no token required)

---

## 🔹 Installation & Setup
Clone or download this repo, then install dependencies:

```bash
pip install transformers langchain langchain-community langchain-text-splitters sentencepiece accelerate
