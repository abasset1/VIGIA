# Registre des risques — VIGIA
**Version :** 0.1  
**Date :** 1er janvier 2027

Les risques viennent du [Sprint 0](SPRINT_00.md) et du [dossier fondateur](../00_DOSSIER_FONDATEUR.md), sauf R-09 et R-10, issus du contrôle documentaire. Les niveaux sont une première estimation, à confirmer en revue S0-08.

| ID | Risque | Probabilité | Impact | Réponse prévue | Suivi |
|---|---|---|---|---|---|
| R-01 | Couverture incomplète des sources publiques | Moyenne | Moyen | Documenter la couverture de chaque source, sans promettre l'exhaustivité | S0-02 |
| R-02 | Opportunités privées fragmentées | Élevée | Moyen | Se limiter à 2 ou 3 sources évaluées avec la même fiche | S0-03 |
| R-03 | Conditions d'utilisation limitant l'automatisation | Moyenne | Élevé | Lire les conditions avant tout développement, écarter la source sans contournement | S0-02, S0-03 |
| R-04 | Annonces modifiées, retirées ou prolongées | Élevée | Élevé | Dater chaque vérification, relier les rectificatifs, afficher un niveau de confiance | S0-04, S0-06 |
| R-05 | Temps disponible limité à 5–7 h par semaine | Élevée | Moyen | Sprints courts, environ 12 h par sprint, périmètre réduit en premier | S0-08 |
| R-06 | Obligations contractuelles ou juridiques non vérifiées avant une activité | À évaluer | Élevé | Faire les vérifications du dossier (§8) avant tout échange commercial, demander un avis professionnel en cas de doute | S0-07 |
| R-07 | Collecte excessive de données de contact | Moyenne | Élevé | Limiter au nécessaire, fixer une durée de conservation, ne rien verser dans le dépôt | S0-04, S0-06 |
| R-08 | Nom VIGIA indisponible | À évaluer | Faible | Vérifier la disponibilité avant tout usage public du nom | À planifier |
| R-09 | Informations internes lisibles dans un dépôt public | Élevée | Moyen | Dépôt public provisoirement (D-12). À surveiller jusqu'au passage éventuel en privé : ne rien ajouter de sensible, car une suppression de texte ne l'efface pas de l'historique Git. | Chaque revue de sprint |
| R-10 | Qualification peu fiable faute d'échantillon suffisant | Moyenne | Moyen | Fixer la taille de l'échantillon et tester la grille sur des cas réels | S0-04, S0-05 |

## Mise à jour
Le registre est relu à chaque revue de sprint. Un risque clos reste dans le tableau avec la mention « clos » et la date.
