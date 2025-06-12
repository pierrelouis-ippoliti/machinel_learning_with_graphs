# Machine Learning with Graphs

Ce projet explore différentes tâches d'apprentissage automatique sur des données de type graphe, en utilisant des méthodes classiques (pré-neuronales) et des descripteurs structuraux extraits des graphes. L'objectif est de comparer l'efficacité de ces approches sur plusieurs benchmarks, sans recourir aux réseaux de neurones à graphes (GNNs).

## Tâches abordées

- **Classification de nœud** : Prédire une propriété (ex : contenu mature) pour chaque utilisateur dans un réseau social (Twitch Gamers), à partir de ses attributs et de sa position dans le graphe.
- **Prédiction de lien** : Prédire l'existence d'une interaction entre deux protéines dans un réseau biologique (Decagon), en utilisant des scores topologiques (voisins communs, Jaccard, Adamic-Adar, etc).
- **Classification de graphe** : Prédire la classe d'une enzyme à partir de la structure de son graphe moléculaire (ENZYMES), via l'extraction de descripteurs globaux et l'entraînement de modèles classiques (Random Forest, SVM, etc).

## Méthodologie

1. **Extraction de features** :
   - Calcul de descripteurs structuraux (degré, centralité, clustering, motifs, etc.) pour transformer les graphes en représentations tabulaires.
   - Encodage des attributs catégoriels et transformation des dates.
2. **Modélisation** :
   - Entraînement de modèles classiques (Random Forest, Logistic Regression, SVM, etc.) sur les features extraites.
   - Évaluation par validation croisée, accuracy, matrices de confusion, AUC, AP, etc.
3. **Comparaison** :
   - Analyse comparative des performances selon les tâches et les types de features utilisées (brutes vs structurales).

## Jeux de données utilisés

- **ENZYMES** (classification de graphes) :
  [ENZYMES.zip](https://www.chrsmrrs.com/graphkerneldatasets/ENZYMES.zip)
- **DECAGON** (prédiction de liens) :
  [bio-decagon-ppi.tar.gz](https://snap.stanford.edu/decagon/bio-decagon-ppi.tar.gz)
- **Twitch Gamers** (classification de nœuds) :
  [twitch_gamers.zip](https://snap.stanford.edu/data/twitch_gamers.zip)

## Structure du dépôt

- `notebooks/` : notebooks Jupyter pour chaque tâche (classification de nœuds, de graphes, prédiction de liens)
- `data/` : jeux de données (ou liens de téléchargement)
- `figures/` : figures générées pour le rapport
- `images/` : images utilisées dans le rapport
- `main.tex` : rapport principal (LaTeX)
- `requirements.txt` : dépendances Python

## Reproductibilité

Pour reproduire les expériences :
1. Télécharger les jeux de données depuis les liens ci-dessus et les placer dans le dossier `data/`.
2. Installer les dépendances Python :
   ```bash
   pip install -r requirements.txt
   ```
3. Exécuter les notebooks dans l'ordre pour chaque tâche.
4. Les figures sont générées automatiquement dans le dossier `figures/`.

## Auteurs

Cemalettin Dogan, Pierre-Louis Ippoliti

---
