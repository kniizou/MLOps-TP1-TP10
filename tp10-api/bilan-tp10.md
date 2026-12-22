# TP 10 - Bilan

## Modele utilise

Le modele local donne une probabilite de 0.6771 pour Mme Benali,
contre 0.8899 dans le document du TP.
Les tests utilisent donc la reference 0.6771.

## Tests automatiques

5 tests reussis en 0.86 seconde.

## Mesures (etapes 6 et 7)

| Mesure | req/s | Mediane (ms) | p95 (ms) |
|---|---:|---:|---:|
| Modele charge une seule fois | 144 | 6.5 | 8.5 |
| Modele recharge a chaque appel | 44 | 21.9 | 24.6 |
| 1 processus, 20 clients | 154 | 131.9 | 163.3 |
| 2 processus, 20 clients | 305 | 63.0 | 114.0 |

Le rechargement multiplie la latence mediane par environ 3.37.
Avec deux processus, le debit est multiplie par environ 1.98.

## Securite (etapes 9 a 16)

| Pratique | Attaque ou observation | Brouillon / mauvaise image | Version securisee |
|---|---|---|---|
| 1 HTTPS | Espion local | Cle et transaction lisibles en HTTP | Contenu chiffre en HTTPS |
| 2 Cle d'API | Dictionnaire | admin trouve en 11 essais | 14 essais refuses avec 401 |
| 3 Secrets | docker history et printenv | Cle visible dans l'image | Aucune cle embarquee dans l'image |
| 4 Validation | Six entrees piegees | Trois acceptees avec 200, trois erreurs 500 | Six refus avec 422 |
| 5 Limite de debit | 100 requetes | 100 reponses 200 en 0.6 s | 60 reponses 200 et 40 reponses 429 en 0.4 s |
| 6 Erreurs discretes | montant=abc | 500 avec 6787 caracteres ; apres correction, 21 caracteres | 422 sans trace interne |
| 7 Sans privileges | touch dans models/ | root peut creer le fichier | app recoit Permission denied |
| 8 Journal | Lecture des logs | Le code journalise la cle et la transaction | Le code journalise identifiant, version, probabilite et duree |

## Limites observees

Le compteur de debit est propre a chaque processus et disparait au
redemarrage. Il ne limite pas les essais de cles invalides, car ceux-ci
sont refuses avant le comptage.

Des tests fonctionnels seuls ne detectent pas un ralentissement :
il faut aussi mesurer les performances.
