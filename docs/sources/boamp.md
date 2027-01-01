# Étude de source — BOAMP

**Projet :** VIGIA  
**Tâche :** S0-02  
**Date de l'étude :** 1er janvier 2027  
**Statut :** évaluation favorable avec réserves — étude fonctionnelle complémentaire requise avant développement du connecteur.

## 1. Conclusion exécutive

**Décision proposée : retenir le BOAMP comme première source publique de VIGIA, avec réserves.**

La DILA met à disposition une API gratuite, sans authentification apparente pour la consultation testée, ainsi qu'un flux de données ouvertes téléchargeable. Une requête réelle sur l'API Explore v2.1 a répondu et a renvoyé un enregistrement JSON.

La source expose des champs directement utiles à VIGIA : identifiant d'avis, objet, acheteur, date de publication, date limite de réponse, département, type/nature d'avis, procédure, état, codes et libellés de descripteurs, liens entre annonces et URL de l'avis.

Les réserves à lever avant de coder :
- quotas, limites de débit et politique de disponibilité non trouvés dans la documentation publique consultée ;
- syntaxe et efficacité des filtres à valider sur des annonces récentes ;
- relation exacte entre avis initial, rectificatif, annulation et avis d'attribution à éprouver sur plusieurs cas réels ;
- l'exhaustivité n'est pas garantie : le BOAMP ne couvre pas toutes les publicités possibles, notamment certains MAPA sous 90 000 € HT publiés sur d'autres supports ;
- les données historiques et les versions de schéma imposent une normalisation prudente.

## 2. Sources officielles consultées

- Fiche API BOAMP sur data.gouv.fr : https://www.data.gouv.fr/dataservices/api-bulletin-officiel-des-annonces-des-marches-publics-boamp
- Jeu de données BOAMP : https://www.data.gouv.fr/datasets/boamp
- Console API : https://boamp-datadila.opendatasoft.com/explore/dataset/boamp/api/
- API Explore v2.1 : https://boamp-datadila.opendatasoft.com/api/explore/v2.1
- Documentation BOAMP / données ouvertes : https://www.boamp.fr/pages/donnees-ouvertes-et-api/
- Répertoire des flux et schémas DILA : https://echanges.dila.gouv.fr/OPENDATA/BOAMP/
- Avertissement relatif aux données personnelles : https://echanges.dila.gouv.fr/OPENDATA/AVERTISSEMENT-Donnees_a_caractere_personnel.pdf

Producteur : Direction de l'information légale et administrative (DILA).

## 3. Accès et test réel de l'API

### 3.1 Endpoint testé

Une requête de lecture a été exécutée avec succès :

```http
GET https://boamp-datadila.opendatasoft.com/api/explore/v2.1/catalog/datasets/boamp/records?limit=1
```

La réponse JSON contenait notamment :
- `total_count` : 1 741 540 enregistrements au moment du test ;
- `results` : tableau d'enregistrements ;
- les champs indexés listés à la section 4 ;
- des champs `gestion` et `donnees` contenant des structures sérialisées ;
- `url_avis` : lien vers l'avis BOAMP.

**Limite du test :** la requête sans filtre ni tri a renvoyé un avis ancien (2015). Cela démontre l'accès et la structure de réponse, mais ne valide pas encore la sélection des seules annonces récentes. Le filtre temporel et le tri doivent être testés lors de l'échantillonnage S0-04.

### 3.2 Recherche et récupération

La documentation DILA décrit une API de recherche/filtrage et de récupération des données, avec sorties JSON, CSV et Excel. L'API Explore v2.1 expose les enregistrements du jeu de données `boamp`.

Pour le premier connecteur, privilégier les réponses JSON et demander explicitement les seuls champs utiles. Ne pas télécharger l'intégralité de l'historique à chaque exécution.

### 3.3 Exports et flux alternatifs

Le jeu de données data.gouv.fr référence également :
- des fichiers XML de métadonnées ;
- les annonces au format HTML ;
- des schémas XSD et des exemples XML ;
- un répertoire DILA accessible en HTTPS et FTPS.

Les exports sont une solution de secours ou une base de comparaison, mais l'API paraît mieux adaptée à une collecte incrémentale ciblée. La documentation Explore v2.1 précise que l'endpoint `records` limite le nombre d'enregistrements retournés, alors que l'endpoint `exports` n'a pas cette limitation de résultats. La console expose les paramètres `limit` et `offset` pour parcourir les résultats. Le plafond numérique de `limit`, le comportement de pagination à grande échelle et les quotas de requêtes ne sont pas établis dans les éléments consultés. Le flux XML/HTML mérite une étude complémentaire seulement si l'API ne permet pas de retrouver de manière fiable les rectificatifs ou le contenu complet.

## 4. Champs utiles identifiés

Les champs suivants ont été observés dans la réponse réelle de l'API :

| Champ API | Utilité VIGIA | Traitement envisagé |
|---|---|---|
| `idweb` | Identifiant BOAMP de l'avis | Identifiant source stable à conserver |
| `id` | Identifiant technique | Conserver en complément |
| `objet` | Objet court | Recherche et préqualification |
| `dateparution` | Date de publication | Historique et collecte incrémentale |
| `datelimitereponse` | Date limite de réponse | Échéance, avec fuseau et vérification |
| `datefindiffusion` | Fin de diffusion | Indice de disponibilité, pas une preuve d'annulation |
| `nomacheteur` | Acheteur public | Organisation émettrice |
| `code_departement` | Département de publication | Filtre géographique indicatif |
| `code_departement_prestation` | Département d'exécution | Filtre géographique prioritaire si renseigné |
| `type_marche` | Famille du marché | Filtre métier |
| `nature`, `nature_libelle` | Nature de l'avis | Distinguer consultation, attribution, etc. |
| `etat` | État technique de l'avis | À interpréter avec la documentation métier |
| `type_procedure`, `procedure_libelle` | Procédure | Qualification et filtres |
| `descripteur_code`, `descripteur_libelle` | Descripteurs | Aide au repérage métier |
| `annonce_lie`, `annonces_anterieures` | Liens entre annonces | Piste pour rectificatifs et historique |
| `url_avis` | URL officielle | Lien source à conserver impérativement |
| `donnees` | Contenu détaillé sérialisé | Extraction ciblée après sélection |
| `gestion` | Métadonnées de gestion sérialisées | Analyse des références et statuts |

Le contenu détaillé observé peut contenir le titre complet, l'objet, les CPV, le lieu d'exécution, les critères d'attribution, les conditions de participation et les coordonnées de l'acheteur. La présence et le format de chaque sous-champ doivent être contrôlés selon le type et la version de l'avis.

### Champs à normaliser dans VIGIA

- Identifiant source + identifiant interne VIGIA ;
- date de publication ;
- date limite, éventuellement absente ;
- acheteur et localisation ;
- nature/type de marché ;
- CPV et texte descriptif ;
- état source brut et état interprété, distincts ;
- identifiants des avis liés ;
- URL officielle ;
- date et heure de collecte ;
- empreinte ou comparaison du contenu pour repérer les changements.

Ne jamais transformer une valeur absente en date ou statut supposé.

## 5. Pertinence métier pour VIGIA

Le BOAMP peut contenir des consultations relatives à :
- des applications métier, logiciels et progiciels ;
- des prestations de développement, maintenance ou tierce maintenance applicative ;
- des plateformes web, portails et services numériques ;
- l'intégration, l'interopérabilité et les API ;
- l'hébergement, l'infogérance et les services informatiques ;
- la donnée, le reporting et certains projets d'IA.

Les champs texte, les CPV, les descripteurs et le type de marché devront être combinés. Une recherche par mot-clé seule produira des faux positifs et des faux négatifs.

**À ne pas figer maintenant :** la liste des CPV et les mots-clés. Ils doivent être établis à partir d'un échantillon récent et qualifié dans S0-04.

## 6. Rectificatifs, annulations et résultats

L'enregistrement testé expose `annonce_lie`, `annonces_anterieures`, `etat`, `nature` et `type_avis`. Ces champs sont de bons candidats pour reconstruire les liens entre publications, mais leur sémantique complète n'a pas encore été vérifiée sur des cas réels.

Règles de conception à retenir :
1. Ne jamais écraser un avis initial par un avis ultérieur.
2. Conserver chaque avis comme une publication source distincte.
3. Relier les avis par leurs identifiants source quand les liens sont fournis.
4. Garder un historique des dates limites et des changements de statut.
5. Afficher le statut comme « à vérifier » si les données sont ambiguës ou contradictoires.
6. Consulter l'avis officiel avant toute décision commerciale ou dépôt de candidature.
7. Distinguer rectificatif, annulation, attribution et simple mise à jour.

**Test restant :** sélectionner plusieurs chaînes d'avis (initial + rectificatif, annulation, attribution) et vérifier les relations ainsi que les changements de date limite.

## 7. Fréquence, quotas et disponibilité

Les pages officielles consultées ne sont pas cohérentes sur la périodicité : la page « Données ouvertes et API » indique six mises à jour par semaine (du lundi au samedi), tandis que la fiche de données/API consultée précédemment mentionnait deux diffusions quotidiennes. La documentation API décrit par ailleurs une version bêta susceptible d'évoluer. En l'absence de mesure indépendante et d'une clarification de la DILA, VIGIA ne doit pas coder une fréquence supposée : la périodicité effective reste à confirmer.

Aucun quota chiffré ni plafond de requêtes n'a été identifié dans les pages publiques consultées. Il ne faut donc pas supposer que l'API est sans limite.

Mesures proposées :
- collecte incrémentale plutôt qu'aspiration complète ;
- temporisation et reprise progressive en cas d'erreur HTTP ;
- cache local et déduplication ;
- journalisation du nombre d'appels et des erreurs ;
- fréquence initiale modérée, à décider après vérification des conditions d'usage ;
- demander confirmation à la DILA si le volume envisagé ou la fréquence augmente.

## 8. Licence et conformité

La fiche du jeu de données indique la Licence Ouverte / Open Licence 2.0. La fiche de l'API indique également la gratuité et renvoie aux conditions générales d'utilisation de l'API.

Le jeu de données peut contenir des données à caractère personnel. La DILA rappelle que leur réutilisation reste soumise au cadre Informatique et Libertés et qu'il ne faut pas chercher à réidentifier des personnes ayant été anonymisées.

Mesures VIGIA :
- conserver la provenance et le lien officiel ;
- afficher l'attribution DILA et la licence dans la documentation et les exports lorsque requis ;
- minimiser les coordonnées personnelles collectées ;
- ne pas réutiliser les données personnelles à des fins étrangères à la qualification de l'opportunité ;
- vérifier les conditions générales API avant mise en production.

## 9. Limites de couverture

Le BOAMP n'est pas un inventaire exhaustif de tous les besoins publics. La fiche officielle précise notamment que, pour certains MAPA inférieurs à 90 000 € HT, l'acheteur peut choisir d'autres supports de publicité.

Conséquence : VIGIA devra combiner plusieurs sources publiques à terme et ne jamais présenter le BOAMP comme exhaustif.

## 10. Décision et suites

**Décision : RETENIR AVEC RÉSERVES comme première source publique.**

| Sujet | Évaluation |
|---|---|
| Accès gratuit | Confirmé |
| Accès API sans clé | Requête de lecture testée sans clé |
| Réponse JSON réelle | Confirmée |
| Volume et structure | Confirmés (1,74 M enregistrements au test) |
| Champs métier utiles | Identifiés |
| Recherche filtrée récente | À tester |
| CPV et filtres | Présence de champs confirmée, syntaxe/qualité à tester |
| Rectificatifs/annulations | Champs de liaison repérés, cas réels à tester |
| Fréquence de mise à jour | 2 fois/jour selon la fiche actuelle du jeu de données |
| Quotas | Non documentés dans les pages consultées |
| Licence | Licence Ouverte 2.0 indiquée |
| Couverture exhaustive | Non |

### Actions restant nécessaires avant clôture complète de S0-02

- [ ] Tester une recherche filtrée sur les annonces publiées récemment.
- [ ] Vérifier le filtrage par CPV, département, nature et date limite.
- [ ] Étudier un échantillon de rectificatifs, annulations et avis d'attribution.
- [ ] Vérifier la pagination et le comportement en cas d'erreur / limitation.
- [ ] Lire les conditions générales API et confirmer les limites de débit auprès de la DILA si nécessaire.
- [ ] Consigner les résultats des tests dans cette fiche.

### Références principales

- DILA / API BOAMP : https://www.data.gouv.fr/dataservices/api-bulletin-officiel-des-annonces-des-marches-publics-boamp
- DILA / jeu de données : https://www.data.gouv.fr/datasets/boamp
- API Explore v2.1 : https://boamp-datadila.opendatasoft.com/api/explore/v2.1/catalog/datasets/boamp/records?limit=1
- Répertoire DILA : https://echanges.dila.gouv.fr/OPENDATA/BOAMP/
- Avertissement données personnelles : https://echanges.dila.gouv.fr/OPENDATA/AVERTISSEMENT-Donnees_a_caractere_personnel.pdf


## 11. Vérifications complémentaires — 1er janvier 2027

Cette section complète l'étude initiale à partir des pages et enregistrements officiels BOAMP consultables à la date indiquée. Elle distingue les éléments confirmés par des exemples publiés des essais d'API qui restent à exécuter directement.

### 11.1 Annonces récentes et tri chronologique

La table officielle BOAMP consultée avec un tri sur `dateparution` présente des avis publiés le 31 décembre 2026, dont :
- avis n° 26-126030, publié le 31 décembre 2026 ;
- avis n° 26-125532, publié le 31 décembre 2026, de type rectificatif ;
- avis n° 26-125544, publié le 31 décembre 2026.

Cela confirme que les données publiques indexées contiennent des publications récentes et que le tri chronologique est disponible dans la vue officielle. La syntaxe de filtre ODSQL et son exécution directe par requête API n'ont toutefois pas pu être validées de bout en bout dans cet environnement. Ne pas considérer le test API filtré comme terminé.

### 11.2 Rectificatif réel

Exemple officiel : avis BOAMP n° 26-125532, publié le 31 décembre 2026.
- État : `RECTIFICATIF`.
- Avis antérieur lié : n° 26-117720.
- Objet : accord-cadre de travaux maritimes et dragages 2027-2031.
- Le détail indexé indique un report de la date limite de remise des offres du 18 janvier 2027 au 25 janvier 2027.
- L'avis contient des informations structurées de modification et l'identifiant de l'avis antérieur.

Un second exemple est visible dans les données : avis n° 26-118249, rectificatif du 7 décembre 2026, lié à l'avis n° 26-117658 ; le contenu détaille également une modification de date limite.

**Conséquence VIGIA :** conserver chaque publication comme un enregistrement source distinct, relier l'avis rectificatif à l'avis antérieur et historiser les valeurs de date limite. Ne jamais écraser silencieusement l'avis initial.

### 11.3 Annulation réelle

Exemple officiel : avis n° 26-104794, publié le 28 octobre 2026.
Le détail de l'avis mentionne une modification dont la raison principale est « Avis annulé » et explique que la procédure est déclarée sans suite à la suite d'une erreur matérielle dans la publication initiale.

Cet exemple confirme qu'une annulation peut être portée par un avis de modification et que le motif peut se trouver dans le contenu détaillé, pas uniquement dans un champ d'état indexé.

**Conséquence VIGIA :** ne pas déduire une annulation du seul champ `etat`. Conserver le type d'avis, le motif textuel, l'identifiant de l'avis antérieur et l'URL officielle ; présenter le statut interprété avec sa provenance et un niveau de confiance.

### 11.4 CPV et filtres métier

Les enregistrements exposent des champs de descripteurs (`descripteur_code`, `descripteur_libelle`) et le contenu détaillé peut contenir des codes CPV. Un exemple publié dans le jeu de données comporte un CPV explicite dans le bloc de données métier.

Cela confirme la disponibilité de données de classification utiles, mais ne valide pas encore la syntaxe exacte ni la qualité d'un filtre API CPV. Il faudra tester plusieurs avis, notamment lorsque le CPV est absent, multiple ou présent seulement dans le contenu détaillé.

### 11.5 Pagination, limites et conditions

La documentation officielle Explore API v2.1 indique :
- API en lecture HTTP GET et réponses JSON ;
- paramètres de requête ODSQL ;
- endpoint `records` limité en nombre d'enregistrements retournés ;
- endpoint `exports` sans cette limitation de résultats.

La console BOAMP expose notamment `where`, `order_by`, `limit` et `offset`. Le mécanisme de parcours par offset est donc documenté, mais le plafond numérique par page et les quotas de requêtes ne sont pas explicitement établis par les pages consultées.

L'API est annoncée gratuite. Les conditions de réutilisation des données ouvertes imposent notamment l'attribution de la DILA et le respect des avertissements relatifs aux données personnelles. Les pages officielles consultées ne donnent pas de quota chiffré.

### 11.6 Fréquence de mise à jour — réserve

Les informations officielles consultées divergent :
- la page « Données ouvertes et API » indique six mises à jour par semaine, du lundi au samedi ;
- une fiche de présentation de l'API évoque une ancienne périodicité hebdomadaire en version bêta ;
- la fiche de données/API consultée lors de l'étude initiale mentionnait deux diffusions quotidiennes.

La fréquence réelle doit être mesurée ou confirmée auprès de la DILA avant de paramétrer une collecte périodique. Aucune fréquence ne doit être considérée comme contractuellement garantie à ce stade.

### 11.7 État des critères après complément

| Critère | État au 01/01/2027 | Commentaire |
|---|---|---|
| API JSON sans clé apparente | Confirmé | Requête de lecture initiale réussie |
| Annonces récentes et tri | Partiellement confirmé | Exemples récents et tri de la table observés ; requête API filtrée directe encore à exécuter |
| CPV / descripteurs | Partiellement confirmé | Champs et exemples présents ; filtre API CPV non validé |
| Rectificatif | Confirmé sur exemples | Avis 26-125532 lié à 26-117720 |
| Annulation | Confirmé sur exemple | Avis 26-104794, motif d'annulation explicite |
| Pagination | Partiellement confirmé | `limit` / `offset` documentés ; plafond à vérifier |
| Quotas de requêtes | Non documentés | Aucun quota chiffré identifié |
| Conditions / coût | Partiellement confirmé | API gratuite et réutilisation ouverte ; avertissements données personnelles à respecter |
| Fréquence de mise à jour | À confirmer | Pages officielles incohérentes |

### 11.8 Références officielles complémentaires

- Console API Explore v2.1 : https://www.boamp.fr/api-console/explore/v2.1/
- Documentation API et endpoints : https://boamp-datadila.opendatasoft.com/api-console/explore/v2.1/
- Données ouvertes et API DILA : https://www.boamp.fr/pages/donnees-ouvertes-et-api/
- Table BOAMP triée par date de publication : https://www.boamp.fr/explore/dataset/boamp/table/?sort=dateparution
- Avis rectificatif n° 26-125532 : https://www.boamp.fr/pages/avis/?q=idweb:26-125532
- Avis d'annulation n° 26-104794 : https://www.boamp.fr/pages/avis/?q=idweb:26-104794

**Conclusion actualisée :** conserver le BOAMP comme première source publique candidate, avec réserves. Les cas réels de rectificatif et d'annulation confirment l'intérêt des liens d'avis et du contenu détaillé. La clôture complète de S0-02 reste conditionnée à une exécution directe de requêtes API filtrées et paginées, ainsi qu'à la confirmation de la fréquence et des limites opérationnelles.
