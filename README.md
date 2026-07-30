# Prototipe RAG Pedoman Umum KKN UII

## Deskripsi

Prototipe ini merupakan sistem Retrieval-Augmented Generation (RAG)
yang dikembangkan untuk membantu pengguna memperoleh informasi
berdasarkan dokumen Pedoman Umum KKN UII.

## Teknologi

- n8n
- Pinecone
- Embedding Model
- Large Language Model (LLM)

## Alur Sistem

Pertanyaan pengguna
↓
Proses embedding
↓
Pencarian dokumen pada Pinecone
↓
Retrieval dokumen yang relevan
↓
LLM
↓
Jawaban berdasarkan dokumen

## Dokumen Sumber

Pedoman Umum KKN UII.

## Implementasi

Workflow RAG dibuat menggunakan n8n dengan Pinecone sebagai
vector database untuk menyimpan dan melakukan pencarian
embedding dokumen.

## Dokumentasi

File workflow dan screenshot implementasi tersedia pada repository ini.
