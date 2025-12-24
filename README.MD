# Mustika Rasa AI: Advanced RAG with Llama 3.2 & PGVector

## Project Overview
Project ini adalah implementasi sistem **Retrieval-Augmented Generation (RAG)** yang "chat-able" dengan buku resep legendaris Indonesia, **Mustika Rasa**.

Berbeda dengan RAG sederhana, sistem ini dibangun untuk **akurasi tinggi** dan **privasi lokal** dengan menggunakan stack:
* **Local LLM (Ollama):** Menjalankan Llama 3.2 secara lokal tanpa mengirim data ke OpenAI/cloud.
* **PGVector:** Menggunakan PostgreSQL sebagai vector database yang robust.
* **Hybrid Search Strategy:** Menggabungkan *MultiQueryRetriever* (perluasan pertanyaan) dan *Cross-Encoder Reranker* untuk memastikan resep yang diambil benar-benar relevan.

## Tech Stack & Architecture
* **LLM:** Llama 3.2 (via Ollama)
* **Embedding:** Gemma (via Ollama)
* **Vector Store:** PostgreSQL + PGVector Extension
* **Reranker:** `cross-encoder/ms-marco-MiniLM-L-6-v2`
* **Framework:** LangChain

## Key Features
1.  **Markdown-Aware Splitting:** Memecah dokumen berdasarkan struktur Header (#, ##) agar konteks resep tetap utuh.
2.  **Multi-Query Retrieval:** AI secara otomatis memvariasikan pertanyaan user untuk menangkap konteks yang lebih luas.
3.  **Reranking:** Hasil pencarian dinilai ulang oleh model Cross-Encoder untuk membuang *false positives*.

## How to Run Locally

### Prerequisites
1.  Install **Ollama** dan tarik model yang dibutuhkan:
    ```bash
    ollama pull llama3.2
    ollama pull embeddinggemma
    ```
2.  Pastikan **PostgreSQL** terinstall dan ekstensi `vector` aktif.

### Installation
1.  Clone repository:
  ```bash
    git clone [https://github.com/aarizkiyans/Mustika-Rasa-AI-Advanced-RAG.git](https://github.com/aarizkiyans/Mustika-Rasa-AI-Advanced-RAG.git)
    ```
2.  Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```
3.  Setup Environment Variable:
    * Masukkan URL database PostgreSQL kamu.
4.  Jalankan Notebook `Retrieval-Augmented-Generation.ipynb`.

## Example
**Q:** "Apa bahan utama sate lilit?"
**A:** [AI akan menjawab berdasarkan resep di buku Mustika Rasa, lengkap dengan takaran bumbu.]

## Sample
![Sample](images/1.png)
![Sample](images/2.png)
![Sample](images/3.png)
![Sample](images/4.png)

## Credits
### Project ini dibuat oleh **Muhammad Rizkiyanto**.
### Connect with me on [LinkedIn](https://www.linkedin.com/in/muhammad-rizkiyanto/).