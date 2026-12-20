# Détection de fraudes Mobile Money par Machine Learning

Projet de fin d'année (L2), Université Chouaïb Doukkali, El Jadida. Réalisé en 2024-2025 (noté 18/20), version corrigée et publiée en 2026.

Auteur : Dieudonné Adjouahouki Koriyia

## Objectif

Détecter les transactions frauduleuses sur des services de Mobile Money au Burkina Faso (Orange Money, Moov Money, Coris Money) et expliquer les comportements à risque.

Les données réelles de Mobile Money étant confidentielles, le projet utilise un **jeu de 60 000 transactions synthétiques** généré par le code (type d'opération, opérateur, ville, heure, jour, montant, soldes). Le taux de fraude est de **4,30 %**. Le notebook est entièrement reproductible (graine aléatoire fixée).

## Démarche

1. **Génération et exploration des données** : taux de fraude par type d'opération, opérateur, heure et ville.
2. **Détection d'une fuite d'information** : dans la version initiale, la variable `nouveau_solde` révélait indirectement la réponse. Sur 295 dépôts ou recharges dont le solde baissait, 100 % étaient des fraudes (11,4 % de toutes les fraudes). Cette variable a été retirée.
3. **Préparation** : encodage one-hot, normalisation, variables dérivées (nuit, log du montant, ratio montant / solde), pipeline scikit-learn.
4. **Gestion du déséquilibre des classes** : pondération des classes (`class_weight`).
5. **Comparaison de 4 modèles** par validation croisée stratifiée à 5 plis, avec la **PR-AUC** comme métrique principale (plus adaptée que l'exactitude quand la fraude est rare).
6. **Ajustement du seuil de décision** sur le jeu d'entraînement pour maximiser le F1 de la classe fraude.
7. **Comparaison à deux références** : un modèle naïf et un plafond théorique (modèle qui connaîtrait la vraie probabilité de fraude du générateur).
8. **Règles d'association (Apriori)** ciblées sur la fraude, pour rendre les résultats explicables.

## Résultats

### Comparaison des modèles (validation croisée, 5 plis)

| Modèle | PR-AUC | ROC-AUC |
|---|---|---|
| Modèle naïf | 0,043 | 0,500 |
| **Régression logistique** | **0,078 (± 0,005)** | **0,684** |
| Gradient Boosting | 0,074 (± 0,005) | 0,673 |
| Random Forest | 0,072 (± 0,003) | 0,668 |
| Arbre de décision | 0,069 (± 0,005) | 0,667 |

### Évaluation finale sur le jeu de test (12 000 transactions)

Modèle retenu : régression logistique, seuil de décision 0,62.

| Indicateur | Modèle | Modèle naïf | Plafond théorique |
|---|---|---|---|
| PR-AUC | **0,077** | 0,043 | 0,079 |
| ROC-AUC | **0,697** | 0,500 | 0,704 |
| F1 classe fraude | **0,143** | | 0,148 |

- **94 % du potentiel atteignable** (écart entre le modèle naïf et le plafond théorique).
- **Rappel fraude : 36 %** (186 fraudes détectées sur 516).
- **Précision fraude : 8,9 %**, soit 2 fois le taux de fraude de base.

![Résultats du modèle](images/resultats_modele.png)

### Variables les plus importantes

Le type de transaction et le fait que l'opération ait lieu la nuit sont les deux variables déterminantes, ce qui correspond aux règles réelles du générateur de données.

![Importance des variables](images/importance_variables.png)

### Règles d'association menant à la fraude

57 règles mènent à la fraude (taux de référence : 4,30 %). Les principales :

| Conditions | Confiance | Lift |
|---|---|---|
| Nuit + transfert + Ouagadougou | 9,9 % | 2,29 |
| Nuit + transfert | 9,0 % | 2,10 |
| Nuit + montant moyen + transfert | 8,9 % | 2,07 |
| Montant très élevé (plus de 50 000 FCFA) | 8,7 % | 2,02 |
| Nuit + retrait | 8,7 % | 2,01 |

Lecture : un transfert effectué la nuit présente un risque de fraude environ 2 fois supérieur à la moyenne.

## Version initiale et améliorations

| | Version initiale | Version actuelle |
|---|---|---|
| Exactitude | 91,65 % | 81 % |
| Fraudes détectées (rappel) | 11 % | **36 %** |
| Fuite d'information | présente | corrigée |
| Métrique d'évaluation | exactitude, F1 macro | PR-AUC, précision et rappel sur la fraude |

L'exactitude initiale était trompeuse : un modèle qui répond toujours « légitime » atteint déjà 95,7 %. La version actuelle détecte plus de 3 fois plus de fraudes, sans fuite d'information.

## Limites

- Les données sont synthétiques : la fraude y est tirée au hasard avec une probabilité de 18 % au maximum, ce qui limite les performances atteignables par n'importe quel modèle.
- Le projet ne tient pas compte de l'historique des clients (fréquence des opérations, comportement habituel), qui serait déterminant sur des données réelles.

## Pistes d'amélioration

- Ajouter des variables comportementales par client (nombre d'opérations récentes, écart au montant habituel).
- Tester le modèle sur un jeu de données public de fraude financière.
- Déployer le modèle sous forme d'API de scoring.

## Technologies

Python, Pandas, NumPy, scikit-learn, mlxtend (Apriori), Matplotlib, Google Colab.

## Lancer le projet

1. Ouvrir `detection_fraude_mobile_money.ipynb` dans Google Colab ou Jupyter.
2. Exécuter toutes les cellules (Exécution → Tout exécuter). Les données sont générées automatiquement, aucun fichier n'est nécessaire.
