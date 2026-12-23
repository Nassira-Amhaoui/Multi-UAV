# Multi-UAV
# Multi-UAV : étude de la coordination de drones par GNN
Dépôt d’étude de **Nassira Amhaoui**, élève ingénieure en Télécommunications et Réseaux à l’ENSA d’Oujda.

## Objectif

Comprendre comment des drones servant de stations de base peuvent apprendre à couvrir des utilisateurs au sol, et ce qu’apportent les réseaux de neurones sur graphes (GNN).

## Principe

- **Graphe hétérogène :** les nœuds représentent les drones et les utilisateurs au sol.
- **Encodage des observations :** des couches d’attention sur graphes (GATv2).
- **Décision :** apprentissage par renforcement profond (Q-learning récurrent).
- **Communication entre drones :** plusieurs protocoles, dont TarMAC.

## Structure

| Dossier ou fichier | Contenu |
|---|---|
| `envs/` | Environnements de simulation et modèle de canal air-sol |
| `algos/` | Agents et algorithmes d’apprentissage |
| `run_exp1.py` | Un drone : encodeur classique contre encodeur GNN |
| `run_exp2.py` | Plusieurs drones : apport de la communication |
| `run_exp3.py` | Observation et communication par graphes |

## Installation et exécution

Principales versions indiquées par les auteurs : Python 3.9, PyTorch 1.12.1, DGL 0.9.0, Gym 0.21.0. La liste complète, prévue pour macOS ARM, est dans `requirements.txt`.

```bash
python run_exp1.py
```

L’expérience complète est longue : plusieurs configurations, répétées avec trois graines aléatoires.

## Mon avancement

- [ ] Installer l’environnement
- [ ] Comprendre la construction du graphe
- [ ] Lancer une version réduite de l’expérience 1
- [ ] Analyser les résultats
Article : https://ieeexplore.ieee.org/document/9892688
