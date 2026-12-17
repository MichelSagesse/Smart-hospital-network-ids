# Réseau hospitalier intelligent : conception, simulation et détection d’intrusions

Projet en deux parties :

1. **Réseau** : conception et simulation d’un réseau hospitalier multi-sites avec Cisco Packet Tracer.
2. **Intelligence artificielle** : détection et classification d’attaques réseau à partir de données CIC-IDS2017.

**Auteur :** Michel Sagesse KOLIE
**Encadrante :** Pr. Ikhlass Boukrouh
**Établissement :** ENSA Tétouan, Université Abdelmalek Essaâdi

## Contenu du dépôt

| Fichier | Description |
|---|---|
| `projet-reseaux-cicids2017.ipynb` | Notebook de prétraitement, d’entraînement et d’évaluation |
| `Rapport_projet_reseaux.pdf` | Rapport complet, avec captures de la simulation |
| `presentation_test_data.csv` | Dataset |
| `projet_reseaux_hopital_intelligent.pkt` | Simulation Réseau sur Cisco Packet Tracer |

## Partie 1 : réseau

### Architecture

Quatre sites, chacun avec un routeur, un commutateur et son réseau local, interconnectés par un commutateur central.

| Site | Routeur | Réseau local (passerelle) | Interface inter-sites |
|---|---|---|---|
| Hôpital principal | R0 | 192.168.10.1 | 10.0.0.1 |
| Clinique des urgences | R1 | 192.168.20.1 | 10.0.0.2 |
| Télémédecine | R2 | 192.168.30.1 | 10.0.0.3 |
| Hôpital pédiatrique | R3 | 192.168.40.1 | 10.0.0.4 |

**Équipements :** 4 routeurs, 5 commutateurs, 2 serveurs, 18 PC, 6 ordinateurs portables, 3 imprimantes, 2 points d’accès, 2 smartphones, 2 tablettes et 2 moniteurs de température (IoT).

### Services et sécurité

- Adressage IPv4 et attribution automatique par DHCP
- Services DNS, HTTP, FTP et messagerie (SMTP)
- Accès Internet par NAT/PAT
- Wi-Fi protégé par WPA2-PSK (AES)

Le rapport documente la configuration et les tests (ping, DHCP, DNS, FTP).

## Partie 2 : détection d’intrusions

### Données

Un échantillon de CIC-IDS2017 (`presentation_test_data.csv`) : 10 000 lignes et 79 colonnes, dont 9 563 lignes après suppression des doublons. Il contient 13 classes (trafic normal et 12 types d’attaques), très déséquilibrées.

### Pipeline

1. Nettoyage : doublons, colonnes à variance nulle, valeurs infinies et manquantes.
2. Création de caractéristiques (ratios, asymétries, indicateurs TCP).
3. Transformation `log1p` de 48 variables asymétriques.
4. Suppression des variables corrélées (|r| > 0,90), pour obtenir 61 caractéristiques.
5. Séparation entraînement/test (80/20, stratifiée) : 7 650 et 1 913 lignes.
6. Normalisation avec `RobustScaler`.
7. Rééchantillonnage de l’entraînement uniquement : BENIGN réduit à 3 000, puis chaque classe portée à 5 000 (65 000 lignes).

### Résultats initiaux (jeu de test)

| Modèle | Accuracy | Macro F1 |
|---|---|---|
| Decision Tree | 98,28 % | 74,88 % |
| Random Forest | 99,16 % | 80,91 % |
| XGBoost | 99,43 % | 85,23 % |
| LightGBM | 99,43 % | 86,30 % |
| CatBoost | 99,06 % | 86,46 % |

### Après optimisation

`RandomizedSearchCV`, validation croisée stratifiée à 3 plis, suréchantillonnage à l’intérieur de chaque pli.

| Modèle | Macro F1 en validation croisée | Accuracy (test) | Macro F1 (test) |
|---|---|---|---|
| LightGBM | **84,18 %** | 99,37 % | 86,05 % |
| CatBoost | 81,32 % | 99,32 % | **88,09 %** |

Le notebook sélectionne **LightGBM** sur le score de validation croisée, afin de ne pas choisir le modèle à partir du jeu de test. CatBoost obtient cependant le meilleur Macro F1 sur le test.

Le Macro F1 est la métrique principale, car il donne le même poids à chaque classe, y compris les attaques rares.

## Exécution

### Simulation réseau

Ouvrir le fichier de simulation (`.pkt`) avec Cisco Packet Tracer. Ce fichier n’est pas listé ci-dessus : il doit être ajouté au dépôt.

### Notebook

Le notebook a été développé sur Kaggle.

```bash
pip install numpy pandas matplotlib seaborn scikit-learn imbalanced-learn xgboost lightgbm catboost scipy joblib kagglehub jupyter
jupyter notebook projet-reseaux-cicids2017.ipynb
```

Hors de Kaggle, remplacer le chemin passé à `pd.read_csv` par celui de votre fichier CSV. Le jeu de données original est publié par le [Canadian Institute for Cybersecurity](https://www.unb.ca/cic/datasets/ids-2017.html).

## Limites

- Certaines classes sont trop rares pour être évaluées de façon fiable. `SQL Injection` n’a qu’un exemple, absent du test, et aucun des 2 exemples `XSS` du test n’est détecté par LightGBM optimisé.
- La sélection des variables corrélées utilise les étiquettes avant la séparation entraînement/test, ce qui peut rendre les scores optimistes.
- Les résultats portent sur un petit échantillon et ne garantissent pas les performances sur un réseau réel.
- Le modèle n’est pas intégré à la simulation Packet Tracer ni à un système de supervision.