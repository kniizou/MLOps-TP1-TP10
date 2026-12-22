# Fiche modele - detection-fraude (foret du TP 3)

## Usage prevu
Signaler une transaction pour verification humaine.
Fournir une explication et un contrefactuel simule.

## Usages exclus
Blocage definitif sans revue humaine. Octroi de credit.

## Donnees
transactions.csv, 5 000 lignes, environ 11,4 % de fraudes.
Donnees suivies avec DVC.

## Performances (test, 1 250 transactions)
F1 : 0.8636.

## Explicabilite
SHAP (TreeExplainer) par decision.
Graphiques globaux journalises dans MLflow.
Mme Benali : P(fraude) = 0.6771.
Principales contributions : nuit +0.2985 et montant +0.1674.
Contrefactuel simule : meme paiement de jour, P(fraude) = 0.035.

## Equite (groupe A/B fictif du TP)
Valeurs de reference du TP, a verifier avec la sortie locale :
Fausses alertes : A 1,08 % ; B 2,13 %.
Variable liee au groupe : anciennete.

## Alternatives interpretables mesurees
Logistique avec log(montant) : F1 0.8593.
Arbre de profondeur 3 : F1 0.5737.

## Limites connues
- Evaluation sur un seul decoupage entrainement/test.
- Representativite des donnees pour des paiements reels non etablie.
- Les explications decrivent le modele, pas des relations causales.
- Certaines contributions LIME varient avec la graine et le nombre de voisins.
- Un contrefactuel simule ne garantit pas l'acceptation d'un paiement reel.
- L'anciennete ne peut pas etre modifiee immediatement par la cliente.
- L'analyse sur des groupes fictifs ne prouve pas l'equite sur des groupes reels.
- La calibration des probabilites et la derive doivent etre verifiees avant usage reel.
- Les resultats locaux de Mme Benali different des valeurs de reference du TP.

## Revue
Auteurs : Kenza Assahili.
Revue prevue dans six mois, ou avant en cas de derive.
