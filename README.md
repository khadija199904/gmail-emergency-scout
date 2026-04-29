# Gmail Emergency Scout 🚨

## Overview
An intelligent orchestration system that acts as a 24/7 digital scout for your inbox. By leveraging **n8n** and **Generative AI**, this agent autonomously classifies incoming emails and ensures you never miss a critical message.

## Tech Stack
- **Orchestration:** n8n (Self-hosted/Docker)
- **Intelligence:** LLM (Generative AI)
- **Integrations:** Gmail API, Telegram/Messaging API
- **Data:** JSON Logic & Conditional Routing

## Features
- **Real-time Monitoring:** Periodic polling of unread messages.
- **Agentic Reasoning:** Semantic evaluation of email urgency.
- **Smart Alerting:** Instant notifications for high-priority items only.
##  Structure du Projet

```text
ai-gmail-emergency-scout/
├── 📁 workflows/              # Exportations de tes flux n8n
│   └── gmail_scout_v1.json    # Ton workflow n8n (le "code" principal)
├── 📁 prompts/                # Stockage de tes prompts LLM (pour le versioning)
│   ├── system_prompt.txt      # Le rôle de l'agent
│   └── analysis_prompt.txt    # La logique de classification
├── 📁 docker/                 # Si tu auto-héberges n8n
│   └── docker-compose.yml     # Configuration pour lancer n8n + DB
├── 📁 assets/                 # Documentation visuelle
│   └── workflow_schema.png    # Capture d'écran de ton workflow n8n
├── .env.example               # Modèle pour tes clés API (Gmail, LLM, Telegram)
├── .gitignore                 # Pour ignorer le vrai .env et les logs
├── README.md                  # Documentation principale (le guide A-Z)
└── requirements.txt           # Si tu as des scripts Python d'appoint

```