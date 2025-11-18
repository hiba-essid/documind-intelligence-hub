# 🧠 DocuMind Intelligence Hub

AI-Powered Document Analysis & Intelligent Search System

**✨ Now with Claude Desktop + Obsidian Desktop Integration! ✨**

## 🌟 Features

- **Multi-Format Document Processing**: PDF, DOCX, TXT, Images (OCR)
- **Semantic Search**: Vector-based similarity search with 384-dim embeddings
- **RAG System**: Question-answering with context (local or Claude API)
- **NLP Analysis**: Entity extraction, keyword extraction, sentiment analysis (spaCy)
- **Web Scraping**: Automated content extraction (Playwright)
- **Knowledge Base**: Direct Obsidian Desktop vault integration
- **🆓 FREE MODE**: Works without API key using local Claude Desktop
- **🐳 Docker**: Fully containerized with Docker Compose

## 🚀 Quick Start (3 Minutes!)

### Prerequisites

- ✅ Docker Desktop installed and running
- ✅ Obsidian Desktop (optional but recommended)
- ❌ **NO API Key Required!**

### Installation (Windows)

```cmd
# 1. Clone the repository
git clone <your-repo>
cd documind-intelligence-hub

# 2. Quick start (automated)
quick_start.cmd
```

**That's it!** 🎉 The script will:
- ✅ Check Docker
- ✅ Create configuration files
- ✅ Build and start all services
- ✅ Open the interface in your browser

### Manual Installation

```cmd
# 1. Create configuration
copy .env.example .env

# 2. (Optional) Edit .env to point to your Obsidian vault
notepad .env
# Set: OBSIDIAN_VAULT_PATH=C:/Your/Path/To/Obsidian/Vault

# 3. Start services
docker-compose up --build -d

# 4. Wait for services (30 seconds)
timeout /t 30

# 5. Open frontend
start http://localhost:3000
```

### Access Points

- **Frontend**: http://localhost:3000
- **API**: http://localhost:8000
- **API Docs**: http://localhost:8000/docs
- **Qdrant Dashboard**: http://localhost:6333/dashboard

## 🎯 Modes d'Utilisation

### Mode 1: Local (Gratuit, Recommandé)

```env
USE_LOCAL_CLAUDE=true
```

✅ **Inclus:**
- Document processing complet (PDF, DOCX, Images OCR)
- NLP Analysis avec spaCy (entités, mots-clés, sentiment)
- Embeddings sémantiques (Sentence Transformers)
- Recherche vectorielle (Qdrant)
- Intégration Obsidian complète
- RAG simplifié (extraction locale)

❌ **Non inclus:**
- RAG avancé avec Claude (utilise extraction simple)

### Mode 2: Claude API (Avancé)

```env
USE_LOCAL_CLAUDE=false
ANTHROPIC_API_KEY=your_key_here
```

✅ **En plus du mode local:**
- RAG avancé avec Claude Sonnet
- Résumés de haute qualité
- Réponses contextuelles sophistiquées

## 📚 Documentation

- [⚙️ Configuration Claude + Obsidian](./CONFIGURATION_CLAUDE_OBSIDIAN.md) **← START HERE!**
- [📡 API Documentation](./docs/API.md)
- [🏗️ Architecture](./docs/ARCHITECTURE.md)
- [🚀 Deployment Guide](./docs/DEPLOYMENT.md)

## 🛠️ Development

```cmd
REM View logs
docker-compose logs -f processor

REM Restart a service
docker-compose restart processor

REM Access container
docker exec -it documind-processor bash

REM Stop all services
docker-compose down

REM Test system
python scripts\test_system.py --wait 20
```

## 🔗 Obsidian Integration

### Workflow

1. **Upload a document** via web interface
2. **System automatically:**
   - Extracts text and metadata
   - Analyzes with NLP (entities, keywords)
   - Generates embeddings for semantic search
   - **Creates a structured note in your Obsidian vault**
3. **In Obsidian:**
   - View the generated note with frontmatter
   - See extracted entities and keywords
   - Create manual links
   - Use tags for organization

### Example Note Structure

```markdown
---
title: My Document
source: document.pdf
created: 2025-11-18
tags:
  - auto-generated
  - document-analysis
  - person/John_Doe
---

# My Document

## 🏷️ Entities
**PERSON:** John Doe, Jane Smith
**ORGANIZATION:** Acme Corp

## 🔑 Keywords
- analysis (15)
- document (12)

## 📄 Content
[Full document content...]
```

## 📊 Project Structure
```
documind-intelligence-hub/
├── services/           # Backend services
│   ├── processor/     # Document processing & AI
│   ├── api/           # REST API
│   └── scraper/       # Web scraping
├── frontend/          # Web interface
├── data/              # Data storage
├── scripts/           # Utility scripts
└── docs/              # Documentation
```

## 🤝 Contributing

Contributions welcome! Please read our contributing guidelines.

## 📄 License

MIT License"# documind-intelligence-hub" 
