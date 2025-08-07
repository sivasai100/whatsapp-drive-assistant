# 📱 WhatsApp-Driven Google Drive Assistant (n8n Workflow)

This repository contains my solution for **Task 2** of the internship assignment: an automation that lets users control their Google Drive via WhatsApp messages using **n8n**, **Twilio**, and **OpenAI GPT-4o**.

---

## 💡 Features

✅ Control Google Drive via WhatsApp:
- `LIST /FolderName` — List files in the folder  
- `DELETE /FolderName/file.pdf` — Deletes file (requires confirmation)  
- `MOVE /From/file.txt /ToFolder` — Moves file  
- `SUMMARY /FolderName` — Summarizes files in folder using GPT-4o  

✅ Logs all actions to a Google Sheet for audit trail  
✅ Confirmation required before destructive actions  
✅ GPT-4o used to summarize PDF/DOCX/TXT files  

---

## ⚙️ Tech Stack

- [n8n.io](https://n8n.io) (Open-source workflow automation)
- Twilio Sandbox for WhatsApp
- Google Drive & Sheets API
- OpenAI API (for file summarization)

---

## 🚀 Setup Guide

### 1. Clone & Run n8n with Docker
```bash
docker run -it --rm \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  -e N8N_BASIC_AUTH_USER=admin \
  -e N8N_BASIC_AUTH_PASSWORD=secure123 \
  -e GENERIC_TIMEZONE=Asia/Kolkata \
  n8nio/n8n
