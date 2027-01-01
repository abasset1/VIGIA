# Sprint 0 — Cadrage et validation des sources de VIGIA
**Période :** 4 au 17 janvier 2027  
**Capacité cible :** environ 12 heures (6 h/semaine)  
**Statut :** prêt à démarrer

## Objectif
Établir un socle fiable pour VIGIA : dépôt et documentation, compréhension des premières sources publiques et privées, échantillon de données, critères métier et architecture minimale.

VIGIA couvre les marchés publics et opportunités privées pour l'usage interne du fondateur uniquement. Aucun travail de commercialisation de VIGIA, de gestion multi-client ou de SaaS n'est prévu.

## Backlog du sprint

| ID | Tâche | Charge | Critère d'acceptation |
|---|---|---:|---|
| S0-01 | Créer le dépôt GitHub et l'arborescence documentaire | 1 h | README, vision, dossier fondateur, backlog, décisions et risques présents |
| S0-02 | Étudier une première source publique (BOAMP) | 2 h | API/exports, champs, filtres, limites, fréquence et conditions d'utilisation documentés |
| S0-03 | Identifier 2 à 3 sources privées candidates | 2 h | Sources, modes d'accès, qualité, couverture, coût et conditions documentés |
| S0-04 | Constituer un échantillon d'opportunités | 2 h | Échantillon public/privé, liens sources conservés, doublons et données manquantes repérés |
| S0-05 | Définir les critères de qualification métier | 1 h | Grille : pertinence, compétences, valeur si connue, délai, localisation, charge et risques |
| S0-06 | Définir le modèle de données et l'architecture minimale | 1 h | Schéma commun et architecture de connecteurs isolés documentés |
| S0-07 | Tester le positionnement commercial avec quelques prospects/cas réels | 2 h | Besoins, catégories de prestations et objections consignés |
| S0-08 | Revue de sprint et décisions de suite | 1 h | Résultats relus, risques mis à jour et Sprint 1 préparé |

## Modèle minimal d'une opportunité
Identifiant interne ; type public/privé ; source et URL officielle ; organisme/entreprise ; titre et description ; catégorie métier ; localisation ; date de publication/détection ; date limite et statut avec niveau de confiance ; date de dernière vérification ; documents/liens ; score et motifs ; décision ; prochaine action et échéance ; historique des mises à jour.

## Règles de qualité
1. Ne jamais inventer un statut ou une date limite.
2. Conserver la source officielle et la date de collecte.
3. Distinguer données absentes et données négatives.
4. Détecter les doublons et relier les rectificatifs lorsque possible.
5. Signaler les données périmées ou non vérifiées.
6. Rendre les critères de qualification compréhensibles.
7. Respecter les conditions d'accès, licences et limites de chaque source.

## Hors périmètre
Interface web complète, notifications automatiques, IA générative de notation/rédaction, réponse automatique, scraping généralisé, hébergement payant, commercialisation de VIGIA ou fonctionnalités multi-utilisateur.

## Livrables
Dépôt structuré ; analyse BOAMP ; fiches d'évaluation des sources privées ; échantillon sourcé ; grille de qualification v0.1 ; modèle de données v0.1 ; architecture minimale ; registre des risques et décisions ; proposition de Sprint 1.

## Définition de terminé
Les livrables sont versionnés, relus et reproductibles dans la mesure du possible. Les limites connues sont documentées. Une source inaccessible ou inexploitable est déclarée comme telle, sans contournement.

## Risques
Couverture incomplète des sources publiques ; fragmentation des opportunités privées ; conditions d'utilisation limitant l'automatisation ; annonces modifiées/retirées/prolongées ; disponibilité limitée à 5–7 h/semaine.

## Décisions en revue
Sources à intégrer en premier ; champs obligatoires ; pondération initiale ; fréquence de collecte ; périmètre du premier connecteur automatisé.

## Répartition indicative
Semaine 1 : dépôt et documentation (1 h), BOAMP (2 h), sources privées (2 h), échantillon (1 h).  
Semaine 2 : échantillon (1 h), qualification (1 h), architecture (1 h), validation commerciale (2 h), revue (1 h).
