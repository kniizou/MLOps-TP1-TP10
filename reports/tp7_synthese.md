# Synthèse du TP7 — Automatiser les workflows MLOps

| Outil | Déclenchement | Qui peut le modifier ? | Comportement en cas d'échec | Versionnement | Tâches adaptées |
|---|---|---|---|---|---|
| Prefect | Lancement manuel, planification ou appel API. | Une personne maîtrisant Python et ayant accès au code. | Réessaie les tâches selon leur configuration. Si l'erreur persiste, l'exécution échoue ; les états et les journaux permettent de comprendre la cause. | Fichier Python suivi avec Git : `flow_mlops.py`. | Orchestrer des traitements de données et des réentraînements récurrents. |
| Node-RED | Événement : clic, minuterie, message ou erreur. | Une personne ayant accès à l'éditeur graphique et connaissant les nœuds. | Un nœud `catch` peut récupérer les erreurs pour afficher une alerte ou enregistrer un incident, comme dans ce TP. | Export des flux en JSON, puis suivi avec Git : `nodered/flows.json`. | Relier des services, déclencher un workflow et surveiller un modèle en service. |
| Intégration continue — GitHub Actions ou GitLab CI | Généralement un push ou une demande de fusion ; aussi un lancement manuel ou planifié. | Une personne ayant accès au dépôt et connaissant la configuration YAML. | Le job est marqué en échec. Selon la configuration, cela peut bloquer la fusion ou le déploiement et notifier l'équipe. | Fichier YAML suivi avec Git dans le dépôt. | Tester et valider le code, construire l'application et automatiser son déploiement. |

## Conclusion

Ces trois outils sont complémentaires. Prefect organise et surveille les traitements Python. Node-RED les relie à des événements et permet de surveiller le service de prédiction. Une chaîne d'intégration continue vérifie le code à chaque modification pour détecter les erreurs avant son intégration ou son déploiement.
