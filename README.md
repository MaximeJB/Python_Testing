# 🏋️ Güdlft - Plateforme de réservation pour compétitions régionales

## 🎯 Présentation du projet

**Güdlft Regional** est une application web développée avec **Flask** qui permet aux clubs de force régionaux de gérer les inscriptions aux compétitions de manière équitable et transparente.

> ⚡ **Statut du projet** : Phase 1 terminée • Phase 2 terminée • Tests et débogage terminés

> 📌 **Où se trouve le travail** : la branche `master` contient le code de départ fourni par OpenClassrooms. Les corrections de bugs, la phase 2 et les tests de performance (Locust) sont sur la branche `qa`, qui regroupe les branches `bug/*` et `feature/*`. Les tests pytest n'ont pas été versionnés (le dossier `tests/` est exclu par `.gitignore`).

## 🎓 Contexte de l'exercice

### Mission :
En tant que développeurs chez Güdlft, nous devions :
- **🔍 Déboguer** l'application existante de la Phase 1
- **🧪 Implémenter** une suite de tests complète (TDD)
- **🚀 Développer** les fonctionnalités de la Phase 2

## GUDLFT Regional - Documentation

## Phase 1 - Espace club 

- Tableau de bord club
- Système de réservation intelligent
- Messages d'erreur gérés
- Gestion des sessions

## Phase 2 - Fonctionnalités publiques

- Tableau public des points
- Optimisation des performances

## Installation & démarrage

### Prérequis

- Python 3.8 ou supérieur
- pip (gestionnaire de paquets Python)
- Navigateur web moderne

### 🚀 Installation express

```bash
# 1. Cloner le projet
git clone https://github.com/MaximeJB/Python_Testing.git
cd Python_Testing
git checkout qa

# 2. Créer l'environnement virtuel
python -m venv venv

# 3. Activer l'environnement
# Sur Windows :
venv\Scripts\activate
# Sur Mac/Linux :
source venv/bin/activate

# 4. Installer les dépendances
pip install -r requirements.txt

# 5. Lancer l'application
export FLASK_APP=server.py
python -m flask run
```

L'application sera accessible sur : http://localhost:5000

## 📁 Structure du projet

```text
Python_Testing/
├── server.py                 # Application Flask principale
├── clubs.json            # Base de données des clubs
├── competitions.json     # Base de données des compétitions
├── requirements.txt      # Dépendances Python
└── templates/           # Templates HTML
    ├── index.html       # Page de connexion
    ├── welcome.html     # Tableau de bord
    ├── booking.html     # Page de réservation
    └── points.html      # Tableau public des points
```

## Tour de l'application

### 1. Page d'accueil (/)

- Interface de connexion simple avec email
- Validation des emails existants dans la base
- Redirection vers le tableau de bord personnel

### 2. Tableau de bord (/showSummary)

```python
# Données affichées :
- Club: "Simply Lift"
- Points: 12
- Compétitions à venir:
  * "Spring Festival" (23 places disponibles)
  * "Fall Classic" (13 places disponibles)
```

### 3. Réservation de places (`/book/<competition>/<club>`)

- Sélection du nombre de places (1-12 max)
- Vérification en temps réel des contraintes
- Confirmation avec mise à jour immédiate des points

### 4. Tableau public (/points)

- Classement de tous les clubs
- Affichage des points disponibles
- Accessible sans connexion

### 📊 Métriques de qualité

- Couverture de code : > 60 % visé
- Temps de réponse : < 5 s (compétitions), < 2 s (points)
- Tests automatisés : pytest 

## Développement & bonnes pratiques

### Conventions de code

#### Gestion des branches

```bash
# Types de branches
feature/tableau-points-public    # Nouvelle fonctionnalité
bug/email-issue       # Correction de bug
```

#### Méthodologie TDD

```python
# Cycle Red-Green-Refactor
1. Écrire un test qui échoue (Red)
2. Implémenter le code minimal pour passer (Green)  
3. Optimiser et nettoyer le code (Refactor)
```

## 🐛 Débogage et résolution de problèmes

## 🚀 Performance et optimisation

### Contraintes

- 6 utilisateurs simultanés minimum
- Temps de chargement < 5 secondes
- Mises à jour < 2 secondes

### Ressources utiles

📚 Documentation Flask : https://flask.palletsprojects.com/

🧪 Documentation pytest : https://docs.pytest.org/

📊 Documentation Locust : https://docs.locust.io/

### Workflow de contribution

```bash
# 1. Créer une branche
git checkout -b feature/ma-nouvelle-fonctionnalite

# 2. Développer avec tests
# 3. Vérifier la couverture
pytest --cov=server

# 4. Tests de performance
pip install locust
locust --headless -u 6 -r 2

# 5. Merge après validation
git checkout master
git merge feature/ma-nouvelle-fonctionnalite
```

---

