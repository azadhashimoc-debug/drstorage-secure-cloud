# ☁️ Drstorage — Zero-Knowledge Encrypted Cloud Storage & API

[![Python](https://img.shields.io/badge/Python-3.12-blue.svg?logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688.svg?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![Cryptography](https://img.shields.io/badge/AES--256--GCM-Encrypted-orange.svg)](#)
[![Google Play](https://img.shields.io/badge/Google_Play-Live_App-414141.svg?logo=google-play&logoColor=white)](https://play.google.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> **Drstorage** is a secure, end-to-end encrypted personal cloud storage service and REST API providing chunked file uploads, cryptographic key derivation (Argon2id + AES-256-GCM), and time-limited shareable download links.

---

## 🔒 Security & Cryptographic Model

- **Client-Side / Envelope Encryption:** Files are encrypted using unique AES-256-GCM keys prior to storage in S3/Object storage buckets.
- **Chunked Resumable Uploads:** Large media files are divided into 5MB chunks to survive intermittent mobile connections.
- **Zero-Knowledge Architecture:** The storage provider cannot read or decrypt file contents without the user's master secret.

---

## 🚀 Quickstart

```bash
git clone https://github.com/azadhashimoc-debug/drstorage-secure-cloud.git
cd drstorage-secure-cloud
pip install -r requirements.txt
uvicorn main:app --reload
```

---

## 📄 License
MIT License. Developed by **Adəm Novruzlu**.
