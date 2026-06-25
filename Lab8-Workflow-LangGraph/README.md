# Lab 8 : Workflows avec LangGraph

Ce laboratoire présente les concepts fondamentaux des workflows avec LangGraph.

## Partie 1 : Nouveau projet Hello Graph

Création d'un premier graphe simple contenant un seul nœud `hello`.

Fichier :

* `hello_graph.py`

---

## Partie 2 : Un Workflow avec deux étapes

Création d'un workflow composé de deux nœuds :

* `refine_topic`
* `write_joke`

Fichier :

* `workflows/two_step_workflow.py`

---

## Partie 3 : Ajouter un Reducer

Utilisation d'un reducer avec `Annotated` et `add` pour fusionner plusieurs valeurs dans le même état.

Fichier :

* `workflows/reducers_demo.py`

---

## Partie 4 : Ajouter un état du graphe de type message

Création d'un état contenant une liste de messages et une variable `steps`.

Fichier :

* `workflows/message_state.py`

---

## Partie 5 : Workflow conditionnel

Création d'un workflow avec un routage conditionnel permettant de décider si une blague doit être améliorée ou non.

Fichier :

* `workflows/conditional_workflow.py`

---

## Partie 6 : Workflow en boucle

Création d'une boucle dans LangGraph avec une condition d'arrêt.

Fichiers :

* `workflows/workflow_loop.py`
* `workflows/graph2.png`

---

## Exécution

Depuis le dossier principal :

```bash
uv run --active python hello_graph.py
```

Depuis le dossier `workflows` :

```bash
uv run --active python two_step_workflow.py
uv run --active python reducers_demo.py
uv run --active python message_state.py
uv run --active python conditional_workflow.py
uv run --active python workflow_loop.py
```

---

## Auteur

Najlaa Nacif
