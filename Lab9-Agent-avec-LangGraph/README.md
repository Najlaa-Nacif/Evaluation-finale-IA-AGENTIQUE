# Lab 9 : Agent avec LangGraph

## Partie 1 : LLM local avec outils

Création d'un modèle Ollama utilisant des outils :

- add
- multiply
- divide

Fichier :

- tools_setup.py

---

## Partie 2 : Agent comme nœud de LangGraph

Construction d'un agent LangGraph capable :

- de recevoir une question
- d'utiliser un outil
- d'exécuter l'outil
- de répondre à l'utilisateur
- de fonctionner en streaming

Fichier :

- agent_node.py

---

## Partie 3 : Workflow HITL

Workflow LangGraph permettant :

- la génération d'un texte
- une interruption pour validation humaine
- la reprise de l'exécution

Fichier :

- workflow_hitl.py

---

## Partie 4 : TP

Agent LangGraph avancé capable :

- d'utiliser des tools
- d'interrompre l'exécution
- de reprendre après validation
- de sauvegarder l'historique
- de revenir à un état précédent (fork)

Fichier :

- agent_hitl.py


## Exécution

```bash
uv run python agent_node.py
uv run python workflow_hitl.py
uv run python agent_hitl.py