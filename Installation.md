# Installation

## Prérequis

- Python 3.11 ou supérieur
- Git

## Mise en place en local

1. Cloner le dépôt principal :
   `git clone https://github.com/gestion-notes-keyce-b3/gestion-notes.git`
   `cd gestion-notes`

2. Créer et activer l'environnement virtuel :
   `python -m venv .venv`
   `source .venv/Scripts/activate`

3. Installer le projet et les outils de développement (`pytest`, `ruff`) :
   `pip install -e ".[dev]"`

## Vérification et exécution

- `python -m gestion_notes donnees/exemple.csv`
- `python -m gestion_notes donnees/exemple.csv --tri nom`
- `ruff check .`
- `pytest`
