| Critère | Manuel (TP 3) | H2O AutoML | FLAML |
|---|---|---|---|
| F1 sur le jeu test | À vérifier | 0.8623 | À compléter |
| Modèle retenu | Random Forest | Stacked Ensemble | À compléter |
| Latence médiane | À mesurer | 242.7 ms | 2.0 ms |
| Latence p95 | À mesurer | 265.1 ms | 2.7 ms |
| Taille du modèle | À mesurer | À mesurer | À mesurer |
| Dépendances en production | Python + bibliothèques | Python + Java + serveur H2O | Python + bibliothèques |
| Explicabilité | Importance des variables disponible | Plus complexe : combinaison de plusieurs modèles | Dépend du modèle retenu |

H2O atteint un F1 de 0.8623, mais dépend d'un serveur Java.
Après un redémarrage de H2O, le service doit recharger le modèle.
FLAML reste opérationnel lorsque H2O est arrêté.
Sur nos mesures, FLAML est environ 121 fois plus rapide en latence médiane.
Le choix final doit aussi tenir compte du F1, de la taille et de la maintenance.
