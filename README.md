# Neural Game of Life

Projet réalisé dans le cadre du cours d'analyse et conception d'algorithmes.  
Implémentation du **Jeu de la vie** de Conway avec deux modes de calcul des voisins :

- `MODE_STANDARD` : comptage classique des voisins vivants.
- `MODE_NEURAL` : comptage approximatif via un réseau de neurones (MLPRegressor).

L’objectif est de comparer un mode algorithmique traditionnel et une approche neuronale pour estimer le nombre de voisins d’une cellule dans une grille.

---

## 🧠 Partie 1 – Réseau de neurones (MLP)

- Génération de données binaires (8 caractéristiques) et cible = somme des bits.
- Entraînement d’un modèle `MLPRegressor` (scikit-learn) pour approximer le nombre de voisins.
- Évaluation du modèle avec :
  - Erreur quadratique moyenne (MSE)
  - Coefficient de détermination (R²)
- Tests unitaires avec plusieurs configurations de voisins pour vérifier la cohérence des prédictions.

---

##  Partie 2 – Jeu de la vie

- Grille 2D de taille `TAILLE x TAILLE` (ex. 100 x 100) initialisée aléatoirement.
- Deux fonctions de voisinage :
  - `voisin(i, j)` : calcul standard des voisins (somme locale).
  - `voisin_mlp(i, j)` : calcul via `mlp.predict()` sur le voisinage (8 cases).
- Paramètre `mode` :
  - `MODE_STANDARD = 0`
  - `MODE_NEURAL   = 1`

En fonction du mode choisi, le jeu utilise soit le voisinage classique, soit le modèle neuronal pour appliquer les règles du Jeu de la vie.

Animation réalisée avec **matplotlib.animation**.

---

##  Technologies

- Python
- NumPy  
- scikit-learn (`MLPRegressor`)
- Matplotlib

---

## ▶️ Exécution (en local)

1. Installer les dépendances :

```bash
pip install -r requirements.txt
