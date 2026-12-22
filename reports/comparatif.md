| Approche | F1 cl. 1 | Temps humain | Temps machine | Coût | Explicabilité | Export |
|---|---:|---|---|---|---|---|
| Manuel (TP 3) | 0.8669 | Non mesuré | Non mesuré | 0 MAD | Contrôle du code et des paramètres | MLflow |
| FLAML 60 s | 0.8636 | Non mesuré | Environ 1 min | 0 MAD | Modèle et configuration accessibles | MLflow |
| Orange, Gradient Boosting | 0.837 | Non mesuré | Non mesuré | 0 MAD | Workflow visuel et paramètres accessibles | .pkcls |
| KNIME, meilleur modèle manuel : régression logistique | 0.5338 | Non mesuré | Non mesuré | 0 MAD | Workflow visuel et coefficients accessibles | .knwf |
| KNIME, composant AutoML : XGBoost | 0.8426 | Non mesuré | Non mesuré | 0 MAD | Classement et workflow de déploiement accessibles | Workflow Writer |

Les scores reposent sur des partages différents : test de 25 % pour FLAML, Orange et KNIME manuel, contre 20 % pour KNIME AutoML. Leur comparaison reste indicative.

Le réglage manuel convient lorsqu'on veut contrôler précisément le code et les paramètres.
FLAML convient pour rechercher rapidement une bonne configuration depuis Python.
Orange convient à l'apprentissage et à l'exploration visuelle sans programmation.
KNIME manuel convient pour construire un traitement visuel dont chaque étape est explicite.
KNIME AutoML convient pour comparer automatiquement plusieurs modèles et exporter le workflow de déploiement.
