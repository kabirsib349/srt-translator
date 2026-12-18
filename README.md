# SRT Translator

Application web qui traduit automatiquement des fichiers de sous-titres **SubRip (.srt) de l'anglais vers le français**, avec suivi de la progression en temps réel.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

## Fonctionnalités

- Traduction de sous-titres anglais → français via Google Translate (bibliothèque `deep-translator`)
- Traitement asynchrone avec progression en temps réel par WebSocket
- Interface glisser-déposer au design sombre « glassmorphism »
- Téléchargement du fichier `.srt` traduit en un clic

## Stack technique

| Composant | Technologie |
|---|---|
| Backend | Python, FastAPI, Uvicorn |
| Traduction | deep-translator, pysrt |
| Frontend | HTML5, CSS3, JavaScript vanilla (WebSockets) |

## Installation

Prérequis : Python 3.8+ et pip.

```bash
git clone https://github.com/kabirsib349/srt-translator.git
cd srt-translator
pip install -r requirements.txt
```

## Utilisation

1. Lance l'application :

```bash
python -m uvicorn main:app --port 8000
```

2. Ouvre http://localhost:8000 dans ton navigateur.
3. Glisse-dépose ton fichier `.srt` en anglais dans la zone prévue.
4. Suis la progression de la traduction en temps réel jusqu'à 100 %.
5. Clique sur « Download » pour récupérer le fichier traduit en français.
