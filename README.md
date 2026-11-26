# MAINTIDOC
> Assistant documentaire multimodal et agentique pour la maintenance industrielle.

## Description

MAINTiDOC est un assistant intelligent destiné aux techniciens de maintenance.
Il exploite des manuels techniques, des schémas, des photographies et des tableaux
pour répondre aux questions, consulter l'historique des interventions et préparer
des tickets de maintenance avec validation humaine obligatoire.

## Structure du projet

Le projet est organisé en quatre étapes successives :

| Étape | Objectif | Statut |
|---|---|---|
| Étape 1 | RAG Agentique Multimodal | 🔵 En cours |
| Étape 2 | Fine-Tuning du reranker | ⬜ À venir |
| Étape 3 | Orchestration MCP + LangGraph | ⬜ À venir |
| Étape 4 | Déploiement Docker + Bot Telegram | ⬜ À venir |

## Technologies

- **Python 3.11+**
- **LlamaIndex** — Ingestion et indexation documentaire
- **PostgreSQL + PGVector** — Stockage vectoriel
- **CLIP** — Représentation et recherche d'images
- **Qwen via Ollama** — Génération de réponses (LLM local)
- **LangChain** — Orchestration agentique (Étape 1)
- **Streamlit** — Interface utilisateur (Étape 1)
- **LangGraph** — Workflow agentique (Étape 3)
- **MCP** — Communication avec les outils de maintenance (Étape 3)
- **FastAPI + Docker Compose** — Déploiement (Étape 4)

## Prérequis

- Python 3.11+
- PostgreSQL 15+ avec l'extension PGVector
- Ollama installé localement
- Git

## Installation

```bash
# Cloner le dépôt
git clone https://github.com/ryad-1/MAINTIDOC.git
cd MAINTIDOC

# Créer un environnement virtuel
python -m venv venv
venv\Scripts\activate  # Windows

# Installer les dépendances
pip install -r requirements.txt

# Configurer les variables d'environnement
cp .env.example .env
# Remplir les valeurs dans .env
```

## Lancement

```bash
# Interface Streamlit (Étape 1)
streamlit run app.py
```

## Contraintes fondamentales

- Le système ne pilote aucun équipement.
- Le système ne commande aucune machine.
- Aucun ticket ne peut être créé sans validation humaine explicite.
- Les réponses sont toujours sourcées et vérifiables.

## Auteur

Projet académique — Ingénierie Data Science et Intelligence Artificielle.
