# Étude de source — BOAMP

**Projet :** VIGIA  
**Tâche :** S0-02  
**Date de l'étude :** 1er janvier 2027  
**Statut :** évaluation favorable avec réserves — filtres et pagination testés directement sur l'API (section 12) ; conditions d'usage automatisé à confirmer par la DILA. Filtres géographiques et cycle de vie des avis étudiés en section 13.

## 1. Conclusion exécutive

**Décision proposée : retenir le BOAMP comme première source publique de VIGIA, avec réserves.**

La DILA met à disposition une API gratuite, sans authentification apparente pour la consultation testée, ainsi qu'un flux de données ouvertes téléchargeable. Une requête réelle sur l'API Explore v2.1 a répondu et a renvoyé un enregistrement JSON.

La source expose des champs directement utiles à VIGIA : identifiant d'avis, objet, acheteur, date de publication, date limite de réponse, département, type/nature d'avis, procédure, état, codes et libellés de descripteurs, liens entre annonces et URL de l'avis.

Les réserves à lever avant de coder :
- quotas affichés par l'API mais non documentés, et `robots.txt` excluant `/api/` : usage automatisé à confirmer par la DILA (12.4) ;
- pas de champ CPV : recherche dans le contenu, puis contrôle local (12.2) ;
- statut d'une consultation à reconstituer à partir de tous ses avis : l'avis initial n'est jamais mis à jour (13.3) ;
- département d'exécution absent des champs filtrables pour les avis récents (13.2) ;
- heure limite de réponse à lire dans le contenu de l'avis, pas dans `datelimitereponse` (13.4) ;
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
| Recherche filtrée récente | Confirmée (12.1) |
| CPV et filtres | Pas de champ CPV ; recherche dans `donnees` testée, contrôle local nécessaire (12.2) |
| Rectificatifs/annulations | Liens vérifiés sur 30 355 avis ; règles proposées (13.3 à 13.6) |
| Filtre par département | `code_departement` utilisable ; il ne correspond ni à l'acheteur ni au lieu d'exécution de façon sûre (13.2) |
| Fréquence de mise à jour | 2 fois/jour, 7 j/7 annoncées ; publication quotidienne confirmée, rythme de l'API à mesurer (12.5) |
| Quotas | Compteur de 2 000 000 par jour affiché par l'API, partagé et non documenté (12.4) |
| Licence | Licence Ouverte 2.0 indiquée |
| Couverture exhaustive | Non |

### Actions restant nécessaires avant clôture complète de S0-02

- [x] Tester une recherche filtrée sur les annonces publiées récemment (12.1).
- [x] Vérifier le filtrage par CPV, nature et date limite (12.1, 12.2).
- [x] Vérifier le filtrage par département (13.2).
- [x] Étudier un échantillon de rectificatifs, annulations et avis d'attribution (13.3).
- [x] Vérifier la pagination et les erreurs de dépassement (12.3). Le dépassement de quota n'a pas été provoqué.
- [ ] Lire les conditions générales API et confirmer les limites de débit auprès de la DILA si nécessaire.
- [x] Consigner les résultats des tests dans cette fiche (section 12).

### Références principales

- DILA / API BOAMP : https://www.data.gouv.fr/dataservices/api-bulletin-officiel-des-annonces-des-marches-publics-boamp
- DILA / jeu de données : https://www.data.gouv.fr/datasets/boamp
- API Explore v2.1 : https://boamp-datadila.opendatasoft.com/api/explore/v2.1/catalog/datasets/boamp/records?limit=1
- Répertoire DILA : https://echanges.dila.gouv.fr/OPENDATA/BOAMP/
- Avertissement données personnelles : https://echanges.dila.gouv.fr/OPENDATA/AVERTISSEMENT-Donnees_a_caractere_personnel.pdf


## 11. Vérifications complémentaires — 1er janvier 2027

> Les réserves de cette section sur les filtres, la pagination et les quotas sont levées ou précisées par la section 12.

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

Exemple officiel : avis n° 26-104794, publié le 29 octobre 2026 (`dateparution`), avec `etat = ANNULATION`.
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

## 12. Tests directs de l'API — 1er janvier 2027

Requêtes exécutées le 1er janvier 2027 entre 20 h et 21 h (heure de Paris), sans clé, sur
`https://boamp-datadila.opendatasoft.com/api/explore/v2.1/catalog/datasets/boamp/records`.
Le jeu comptait 1 741 540 avis. Les nombres ci-dessous évolueront.

### 12.1 Filtres date et type

| Filtre `where` | Résultat |
|---|---|
| `dateparution = date'2026-12-31'` | 225 avis |
| `dateparution >= date'2026-12-01' and dateparution < date'2027-01-01'` | 9 733 avis |
| `dateparution >= date'2026-12-01' and type_marche = 'SERVICES'` | 5 362 avis |
| `dateparution >= date'2026-12-01' and type_marche in ('SERVICES','FOURNITURES')` | 7 342 avis |
| `dateparution >= date'2026-12-01' and nature = 'APPEL_OFFRE' and etat = 'INITIAL'` | 5 257 avis |
| `datelimitereponse >= now()` | 6 550 avis |

Pièges constatés :

- **Le type d'avis demande deux champs.** `nature` donne la famille de l'avis, `etat` son cycle de vie. En décembre, `nature = 'RECTIFICATIF'` ne trouve que 422 avis, contre 956 pour `etat = 'RECTIFICATIF'`. Le rectificatif 26-125532 porte ainsi `nature = 'APPEL_OFFRE'`.
- **Même prudence pour les annulations** : en décembre, 4 avis ont `etat = 'ANNULATION'` et 11 ont `nature = 'ANNULATION'`. Tester les deux champs.
- **`datelimitereponse` ne se convertit pas de façon uniforme.** L'avis 26-125532 (JOUE) affiche `11:00+00:00` pour une échéance à 12 h, heure de Paris, mais les avis FNS et MAPA y portent déjà l'heure locale. Voir 13.4, qui corrige la première version de ce point.
- `type_marche` est multivalué et parfois vide (115 avis en décembre).

### 12.2 Filtre CPV

Il n'existe **aucun champ CPV** : `cpv='72000000'` renvoie une erreur 400 (`Unknown field: cpv`). Les codes se trouvent dans le texte JSON du champ `donnees`.

Contrôle sur les 788 avis publiés du 28 au 31 décembre, en extrayant les CPV de chaque avis :

| Recherche dans `donnees` | Trouvés par l'API | Réellement concernés | En trop |
|---|---|---|---|
| Codes 72 exacts reliés par `or` : `search(donnees,'72260000') or …` | 18 | 18 | 0 |
| `donnees like '7226*'` | 5 | 5 | 0 |
| `donnees like '722*'` | 18 | 11 | 7 |
| `donnees like '72*'` | 98 | 18 | 80 |

Un préfixe court capte tout nombre commençant par ces chiffres, pas seulement un CPV. Le code exact ne donne pas ses sous-catégories. La première ligne utilise les codes 72 déjà présents dans l'échantillon : elle prouve que la recherche exacte fonctionne, pas qu'une liste établie d'avance serait complète.

**Un CPV absent ne veut pas dire hors sujet.** En décembre, seuls 24 des 432 avis de la famille `MAPA` mentionnent un CPV. Sur les 277 avis dont un descripteur contient « informatique » :

| Famille | CPV 72 ou 48 | Autre CPV | Sans CPV |
|---|---|---|---|
| JOUE | 144 | 60 | 0 |
| FNS | 37 | 16 | 2 |
| MAPA | 1 | 0 | 17 |

Un filtre limité aux CPV 72 et 48 aurait donc manqué 95 de ces 277 avis. Tous ne sont pas forcément pertinents pour VIGIA : c'est à juger dans S0-04.

**Méthode proposée :** présélection par CPV **ou** descripteur, puis lecture du CPV dans la structure JSON côté VIGIA. Descripteurs repérés : 163 (informatique, services), 453 (assistance), 454 (serveurs et réseaux), 186 (logiciel), 283 (progiciel), 171 (site internet).

### 12.3 Pagination

| Test | Résultat |
|---|---|
| `limit=100` | Accepté, 100 avis |
| `limit=101` | Erreur 400 : maximum 100 |
| `offset=9900&limit=100` | Accepté |
| `offset=9901&limit=100` | Erreur 400 : `offset + limit` au plus égal à 10 000 |
| Parcours de 788 avis en 8 pages, trié par `dateparution desc, idweb desc` | 788 avis, aucun doublon, aucun manquant |
| `/exports/json` depuis le 1er novembre | 19 038 avis en un seul appel, aucun doublon |

- Le plafond de 10 000 s'applique **par requête filtrée**. Avec 9 733 avis, décembre y tient de justesse : découper par jour ou par semaine.
- Ajouter `idweb` au tri pour un ordre stable entre les pages.
- Pour un rattrapage plus large, utiliser `/exports/json`. Le champ `donnees` est lourd : 15,5 Mo pour 788 avis.

### 12.4 Limites d'utilisation

L'API renvoie un compteur dans ses en-têtes `X-RateLimit-*` :

| Endpoint | Limite affichée | Remise à zéro |
|---|---|---|
| `/records` et `/exports` | 2 000 000 | Chaque jour à 0 h UTC |
| Fiche du jeu de données | 10 000 | Chaque jour à 0 h UTC |

- Le compteur n'est **pas propre à VIGIA** : environ 812 000 unités étaient déjà consommées après quelques dizaines d'appels. Il est partagé, sans qu'on sache si c'est par adresse IP ou pour tout le portail.
- Ces chiffres sont observés, pas garantis : aucune page consultée de la DILA ne les mentionne.
- **Réserve :** le fichier [`robots.txt`](https://boamp-datadila.opendatasoft.com/robots.txt) interdit `/api/` aux robots génériques, alors que la DILA présente cette API comme ouverte et gratuite. L'intention est probablement de limiter l'indexation, mais c'est une hypothèse. Faire confirmer l'usage automatisé par la DILA (`donnees-dila@dila.gouv.fr`) avant de développer le connecteur (risque R-03).

### 12.5 Fréquence de mise à jour

- **Annoncé :** « 2 fois par jour, 7 jours/7 » sur les deux fiches data.gouv.fr ([BOAMP](https://www.data.gouv.fr/datasets/boamp), [API BOAMP](https://www.data.gouv.fr/datasets/api-boamp)). La mention « du lundi au samedi » relevée en 11.6 est contredite par les données.
- **Confirmé :** des avis portent chaque date du 20 novembre au 31 décembre, dimanches et 25 décembre compris.
- **Dépôt de fichiers DILA** ([répertoire](https://echanges.dila.gouv.fr/OPENDATA/BOAMP/2026/12/)) : un gros lot vers 4 h 45, puis des ajouts jusqu'en début de soirée. Relevé sur les 16 et 30 décembre ; ces deux jours comptent autant de fichiers que d'avis dans l'API (294 et 261).
- **API :** le champ `data_processed` de la fiche du jeu donne la dernière mise à jour. Le 1er janvier à 20 h 20, il indiquait le 31 décembre à 19 h 14, et aucun avis du 1er janvier n'était présent.
- **Non établi :** le nombre de mises à jour de l'API dans une journée. Il faut plusieurs relevés de `data_processed`.

**Proposition :** deux collectes par jour, une le matin et une en soirée, en relisant les trois derniers jours et en dédoublonnant sur `idweb`. À décider en revue de sprint (S0-08).

### 12.6 Ce qui reste ouvert

- [ ] Réponse de la DILA sur l'usage automatisé et les quotas.
- [ ] Rythme réel de mise à jour de l'API sur une journée ouvrée.

Plafonds de pagination également décrits dans la [documentation Explore v2.1](https://data.enseignementsup-recherche.gouv.fr/api/explore/v2.1/documentation) d'un autre portail Opendatasoft.

## 13. Géographie et cycle de vie des avis — 1er janvier 2027

Étude documentaire menée le 1er janvier 2027 au soir sur l'API publique, sans clé ni scraping. **Ces tests ne valent pas autorisation d'automatiser** : la réserve de la section 12.4 reste entière.

Convention : **[Vérifié]** signale un fait observé dans les données, **[Hypothèse]** une interprétation ou une proposition à confirmer.

### 13.1 Données et requêtes

Base des appels : `https://boamp-datadila.opendatasoft.com/api/explore/v2.1/catalog/datasets/boamp`. Les valeurs `where` sont à encoder dans l'URL.

| Usage | Endpoint | Paramètre `where` | Avis |
|---|---|---|---|
| Décembre (`DEC`) | `/records` | `dateparution >= date'2026-12-01' and dateparution < date'2027-01-01'` | 9 733 |
| Avis citant le 13 ou le 84 | `/exports/json` | `DEC and code_departement in ('13','84')` | 525 |
| Trimestre (`T4`) | `/exports/json` | `dateparution >= date'2026-10-01' and dateparution < date'2027-01-01'` | 30 355 |
| Avis liés plus anciens | `/records` | `idweb in ('…','…')`, par lots de 100 | 8 906 |
| Annulations | `/exports/json` | `T4 and (etat='ANNULATION' or nature='ANNULATION')` | 57 |
| Rectificatifs JOUE | `/exports/json` | `DEC and famille='JOUE' and etat='RECTIFICATIF'` | 534 |
| Rectificatifs simples | `/exports/json` | `DEC and nature='RECTIFICATIF'` | 422 |
| Avis `INITIAL` déjà liés | `/exports/json` | `T4 and nature='APPEL_OFFRE' and etat='INITIAL' and annonce_lie is not null` | 540 |
| Attributions | `/exports/json` | `dateparution >= date'2026-12-15' and dateparution < date'2026-12-23' and nature='ATTRIBUTION'` | 1 046 |
| Avis qui citent un avis | `/records` | `annonce_lie='26-103978'` | 2 |
| Avis d'un même dossier | `/records` | `contractfolderid='794d0928-6cab-4dac-a2df-526554dacc20'` | 2 |

`DEC` et `T4` sont des abréviations à remplacer par la condition de date correspondante.

### 13.2 Filtres géographiques

| Champ | Constat [Vérifié] |
|---|---|
| `code_departement` | Rempli sur tous les avis de décembre, multivalué. Vient de `DEP_PUBLICATION` dans `gestion` : c'est le département **de publication**. |
| `code_departement_prestation` | Vide sur tous les avis de décembre. Rempli sur 191 553 avis, presque tous de 2015 et 2016. Le dernier date de novembre 2023. |
| `donnees` | Contient l'adresse de l'acheteur et souvent le lieu d'exécution, avec une structure propre à chaque famille d'avis. |

Résultats sur décembre :

| Condition ajoutée à `DEC` | Avis |
|---|---|
| `code_departement='13'` | 457 |
| `code_departement='84'` | 149 |
| `code_departement in ('13','84')` | 525 |
| `code_departement='13' and code_departement='84'` | 81 |
| `code_departement_prestation='13'` (ou `'84'`) | 0 |
| `code_departement='1'` | 120 |
| `code_departement='01'` | 0 |
| `code_departement='2A'` | 0 |

Les codes n'ont pas de zéro initial (`1`, pas `01`). La Corse est codée `20A` et `20B`.

**Acheteur, exécution et publication.** Contrôle sur les avis JOUE de décembre, à partir des codes NUTS `FRL04` (13) et `FRL06` (84) lus dans chaque avis :

| Situation | 13 | 84 |
|---|---|---|
| Avis JOUE trouvés par `code_departement` | 303 | 89 |
| Acheteur et exécution dans le département | 237 | 40 |
| Exécution dans le département, acheteur ailleurs | 8 | 11 |
| Acheteur dans le département, exécution ailleurs | 11 | 0 |
| Ni l'un ni l'autre | 39 | 34 |
| Lieu d'exécution non renseigné | 8 | 4 |

Exemples [Vérifié] :

- Acheteur francilien, exécution dans le 13 : [26-125386](https://www.boamp.fr/pages/avis/?q=idweb:26-125386).
- Acheteur du 13, exécution dans les Hautes-Alpes : [26-124340](https://www.boamp.fr/pages/avis/?q=idweb:26-124340), publié dans le 13 seulement.
- Acheteur et exécution dans le Var, publié aussi dans le 13 : [26-123698](https://www.boamp.fr/pages/avis/?q=idweb:26-123698).

**Oublis du filtre [Vérifié].** La recherche `DEC and search(donnees,'FRL04') and not code_departement='13'` renvoie 236 avis, dont 6 s'exécutent réellement dans le 13. Pour le 84, 3 sur 32. Deux exemples : [26-117194](https://www.boamp.fr/pages/avis/?q=idweb:26-117194), une maintenance applicative publiée seulement dans le 75, et [26-121912](https://www.boamp.fr/pages/avis/?q=idweb:26-121912), exécuté notamment dans le 84 mais publié dans le 13.

**Limites.** La comparaison porte sur les avis JOUE, les seuls à fournir un code NUTS régulier. Les avis FNS et MAPA donnent le lieu d'exécution en texte libre ou sous forme d'adresse, quand il est présent.

### 13.3 Cycle de vie : échantillon réel

Dates limites telles que renvoyées par l'API, sans conversion (voir 13.4). Les identifiants mènent à l'URL officielle fournie par le champ `url_avis`.

| Cas | Avis | Famille | `nature` / `etat` | Publié le | Date limite (API) | `annonce_lie` | Ce qui relie les avis |
|---|---|---|---|---|---|---|---|
| A | [26-103978](https://www.boamp.fr/pages/avis/?q=idweb:26-103978) | JOUE | `APPEL_OFFRE` / `INITIAL` | 2026-10-27 | 2026-11-30 11:00 | — | Avis initial |
| A | [26-114493](https://www.boamp.fr/pages/avis/?q=idweb:26-114493) | JOUE | `APPEL_OFFRE` / `RECTIFICATIF` | 2026-11-27 | 2026-12-21 11:00 | 26-103978 | Échéance repoussée, même `contractfolderid` |
| A | [26-122383](https://www.boamp.fr/pages/avis/?q=idweb:26-122383) | JOUE | `APPEL_OFFRE` / `ANNULATION` | 2026-12-19 | 2026-12-21 11:00 | 26-103978, 26-114493 | Code `cancel` : les trois lots sont déclarés sans suite |
| B | [26-104575](https://www.boamp.fr/pages/avis/?q=idweb:26-104575) | FNS | `APPEL_OFFRE` / `INITIAL` | 2026-10-27 | 2026-11-23 12:00 | — | Avis initial |
| B | [26-110587](https://www.boamp.fr/pages/avis/?q=idweb:26-110587) | FNS | `RECTIFICATIF` / `RECTIFICATIF` | 2026-11-13 | — | 26-104575 | Report au 7 décembre, écrit seulement dans le texte |
| B | [26-115324](https://www.boamp.fr/pages/avis/?q=idweb:26-115324) | FNS | `ANNULATION` / `INITIAL` | 2026-11-27 | — | 26-104575 | Sans suite. Cite l'avis initial, pas le rectificatif |
| C | [26-100787](https://www.boamp.fr/pages/avis/?q=idweb:26-100787) | JOUE | `APPEL_OFFRE` / `INITIAL` | 2026-10-18 | 2026-11-18 11:00 | — | Avis initial |
| C | [26-111225](https://www.boamp.fr/pages/avis/?q=idweb:26-111225) | JOUE | `APPEL_OFFRE` / `RECTIFICATIF` | 2026-11-18 | 2026-11-26 11:00 | 26-100787 | Échéance repoussée, même `contractfolderid` |
| C | [26-125608](https://www.boamp.fr/pages/avis/?q=idweb:26-125608) | JOUE | `ATTRIBUTION` / `INITIAL` | 2026-12-31 | — | 26-100787, 26-111225 | Attribué (`selec-w`) |
| D | [26-102399](https://www.boamp.fr/pages/avis/?q=idweb:26-102399) | FNS | `APPEL_OFFRE` / `INITIAL` | 2026-10-21 | 2026-11-13 18:00 | — | Avis initial |
| D | [26-109424](https://www.boamp.fr/pages/avis/?q=idweb:26-109424) | FNS | `RECTIFICATIF` / `RECTIFICATIF` | 2026-11-10 | — | 26-102399 | « Au lieu de 13/11/2026 à 18h00, lire 19/11/2026 à 12h00 » |
| D | [26-123386](https://www.boamp.fr/pages/avis/?q=idweb:26-123386) | FNS | `ATTRIBUTION` / `INITIAL` | 2026-12-21 | — | 26-102399 | Attribué. Cite l'avis initial, pas le rectificatif |
| E | [26-116469](https://www.boamp.fr/pages/avis/?q=idweb:26-116469) | FNS | `APPEL_OFFRE` / `INITIAL` | 2026-12-01 | 2027-01-19 12:00 | — | Avis initial, échéance toujours future |
| E | [26-116649](https://www.boamp.fr/pages/avis/?q=idweb:26-116649) | FNS | `ANNULATION` / `INITIAL` | 2026-12-02 | — | 26-116469 | Sans suite pour erreur dans le dossier |
| E | [26-117753](https://www.boamp.fr/pages/avis/?q=idweb:26-117753) | FNS | `APPEL_OFFRE` / `INITIAL` | 2026-12-04 | 2027-01-19 12:00 | — | Nouvelle consultation, même objet, sans lien avec l'ancienne |
| F | [26-106948](https://www.boamp.fr/pages/avis/?q=idweb:26-106948) | JOUE | `APPEL_OFFRE` / `INITIAL` | 2026-11-05 | 2026-12-17 14:00 | — | Avis initial |
| F | [26-119124](https://www.boamp.fr/pages/avis/?q=idweb:26-119124) | JOUE | `APPEL_OFFRE` / `INITIAL` | 2026-12-10 | 2027-01-06 14:00 | 26-106948 | Report d'échéance, pourtant marqué `INITIAL` |
| F | [26-125029](https://www.boamp.fr/pages/avis/?q=idweb:26-125029) | JOUE | `APPEL_OFFRE` / `INITIAL` | 2026-12-26 | 2027-01-06 14:00 | 26-106948, 26-119124 | Correction de montants, marqué `INITIAL` |
| F | [26-125656](https://www.boamp.fr/pages/avis/?q=idweb:26-125656) | JOUE | `APPEL_OFFRE` / `INITIAL` | 2026-12-31 | 2027-01-15 14:00 | 26-106948, 26-119124, 26-125029 | Nouveau report d'échéance, marqué `INITIAL` |
| G | [26-118358](https://www.boamp.fr/pages/avis/?q=idweb:26-118358) | JOUE | `APPEL_OFFRE` / `INITIAL` | 2026-12-09 | 2027-01-15 17:00 | — | Avis initial |
| G | [26-119287](https://www.boamp.fr/pages/avis/?q=idweb:26-119287) | JOUE | `APPEL_OFFRE` / `RECTIFICATIF` | 2026-12-11 | 2027-01-15 17:00 | 26-118358 | Code `cancel` mais `etat = RECTIFICATIF` : ambigu |
| H | [26-114339](https://www.boamp.fr/pages/avis/?q=idweb:26-114339) | JOUE | `APPEL_OFFRE` / `INITIAL` | 2026-11-26 | 2027-01-11 11:00 | — | Avis initial, échéance future |
| H | [26-119101](https://www.boamp.fr/pages/avis/?q=idweb:26-119101) | JOUE | `APPEL_OFFRE` / `ANNULATION` | 2026-12-10 | 2027-01-11 11:00 | — | Sans suite, sans `annonce_lie` et avec un autre `contractfolderid`. Lien retrouvé par l'identifiant eForms |
| I | [26-70650](https://www.boamp.fr/pages/avis/?q=idweb:26-70650) | JOUE | `APPEL_OFFRE` / `INITIAL` | 2026-07-17 | 2026-09-16 11:00 | — | Avis initial |
| I | [26-123273](https://www.boamp.fr/pages/avis/?q=idweb:26-123273) | JOUE | `ATTRIBUTION` / `INITIAL` | 2026-12-22 | — | 26-70650 | Avis d'attribution sans titulaire (`clos-nw`) |
| J | [26-91195](https://www.boamp.fr/pages/avis/?q=idweb:26-91195) | MAPA | `APPEL_OFFRE` / `INITIAL` | 2026-09-21 | 2026-11-02 12:00 | — | Avis initial |
| J | [26-103047](https://www.boamp.fr/pages/avis/?q=idweb:26-103047) | MAPA | `RECTIFICATIF` / `RECTIFICATIF` | 2026-10-22 | — | 26-91195 | Rectificatif sans texte lisible dans `infosRectif` |
| J | [26-113918](https://www.boamp.fr/pages/avis/?q=idweb:26-113918) | MAPA | `ATTRIBUTION` / `INITIAL` | 2026-11-24 | — | 26-91195 | Avis d'attribution |
| K | [26-99269](https://www.boamp.fr/pages/avis/?q=idweb:26-99269) | FNS | `APPEL_OFFRE` / `INITIAL` | 2026-10-13 | 2026-11-04 12:00 | — | Avis initial (Vaucluse et Drôme) |
| K | [26-116898](https://www.boamp.fr/pages/avis/?q=idweb:26-116898) | FNS | `ATTRIBUTION` / `INITIAL` | 2026-12-02 | — | 26-99269 | Attribué, titulaire et montant dans le texte |

Objets : A, traduction et interprétariat ; B, aménagement d'une piste à Saint-Laurent-du-Maroni ; C, imprimantes, copieurs et solutions logicielles ; D, scénographie d'exposition ; E, raccordement au froid urbain à Lyon ; F, bornes de recharge ; G, agence de voyages ; H, performance énergétique d'un mémorial ; I, maintenance d'équipements de simulation ; J, maîtrise d'œuvre en rivière ; K, réseau d'eau potable.

**Faits vérifiés sur le trimestre :**

- **Liens fiables.** Tous les avis cités par `annonce_lie` existent et aucun n'est postérieur à celui qui le cite.
- **Liens vers le passé seulement.** L'avis initial ne change pas. Après l'annulation A, l'avis 26-103978 reste `INITIAL`.
- **Deux familles de structure.** Les avis JOUE (format eForms) sont republiés en entier et partagent un `contractfolderid`. Les avis FNS et MAPA n'ont pas ce champ : ils citent l'avis initial et décrivent le changement en texte.
- **`contractfolderid` cohérent.** Sur les 16 419 dossiers des avis chargés, tous les avis d'un même dossier sont aussi reliés par `annonce_lie`. Le nom de l'acheteur, lui, varie dans 98 dossiers.
- **Rectificatifs cachés.** 540 avis `APPEL_OFFRE` / `INITIAL` citent un avis antérieur : ce sont de nouvelles versions. 354 repoussent l'échéance, 8 l'avancent, 142 la gardent et 36 ne permettent pas la comparaison.
- **Nouvelle échéance en texte libre.** Aucun des 422 rectificatifs simples de décembre ne remplit `datelimitereponse`. 294 parlent d'une date limite ou d'un report dans leur texte (détection par mots-clés, donc approximative).
- **Liens manquants.** 80 rectificatifs JOUE `APPEL_OFFRE` et 2 annulations `APPEL_OFFRE` du trimestre n'ont pas d'`annonce_lie`. Le contenu porte alors `ChangedNoticeIdentifier`. Sur 11 cas testés, les 9 identifiants de type UUID ont permis de retrouver un avis antérieur ; les 2 numéros de publication européens n'ont rien donné.

**Codes de modification eForms** (`ChangeReason/ReasonCode`) observés : `cor-buy`, `update-add`, `cor-pub`, `cancel` et `cancel-intent`. Les 17 avis JOUE avec `etat = ANNULATION` portent tous `cancel`. L'inverse est faux : 4 rectificatifs de décembre ont aussi `cancel`, et 4 autres avis étudiés ont `cancel-intent`, dont [26-105645](https://www.boamp.fr/pages/avis/?q=idweb:26-105645), marqué `INITIAL` alors que son texte annonce une annulation.

**Attributions.** Sur les 796 attributions JOUE étudiées, 690 ont un titulaire pour tous les lots (`selec-w`), 25 n'en ont aucun (`clos-nw`) et 79 mélangent les deux ; les deux dernières comportent aussi des lots encore ouverts (`open-nw`). Un avis `ATTRIBUTION` ne prouve donc pas qu'un marché a été attribué. Les avis FNS l'indiquent en texte, et 17 avis portent la mention « pas d'avis initial ».

### 13.4 Heure limite de réponse

[Vérifié] Le même champ suit deux logiques :

- **FNS et MAPA :** l'heure locale est stockée avec un suffixe `+00:00` trompeur. L'avis 26-102399 affiche `18:00+00:00` et son rectificatif confirme « 18h00 ». Sur 135 rectificatifs FNS comparables, 122 citent exactement l'heure de l'API et aucun ne correspond à une conversion en heure de Paris. Les 13 autres citent une autre valeur. Pour les MAPA, le constat repose sur l'absence de décalage horaire dans l'avis examiné (26-91195) : à confirmer.
- **JOUE :** l'heure est convertie en UTC à partir du décalage saisi par l'acheteur, parfois faux. En décembre, 388 avis de métropole déclarent `+02:00` pour une échéance d'hiver. Pour 26-119124, le texte annonce 16 h, le contenu porte `16:00+02:00` et l'API renvoie `14:00+00:00`, soit 15 h à Paris.

[Hypothèse] L'heure saisie dans `gestion` (`DATE_LIMITE_REPONSE`) ou dans `donnees`, lue sans conversion, est la meilleure valeur à afficher. L'avis officiel reste la seule référence, surtout outre-mer.

### 13.5 Effet sur les opportunités affichées

Parmi les avis `APPEL_OFFRE` du trimestre, 6 318 avaient une date limite future le 1er janvier à 21 h :

| Situation d'après les avis liés | Avis |
|---|---|
| Aucune suite connue | 5 751 |
| Remplacés par une version plus récente | 334 |
| Visés par un rectificatif simple, à lire | 210 |
| Visés par une attribution, au moins partielle | 14 |
| Annulés par un autre avis | 7 |
| Eux-mêmes des annulations | 2 |

Filtrer seulement sur la date limite donnerait donc 567 avis (9 %) périmés, à vérifier ou annulés. Le cas H montre que ce comptage reste un minimum : 26-114339 est annulé, mais `annonce_lie` ne le dit pas.

### 13.6 Règles métier proposées

Propositions à valider dans S0-06. Elles reposent sur les faits ci-dessus mais n'ont pas été mises en œuvre.

**Notions.** Un **avis** est une publication (`idweb`), jamais modifiée. Une **consultation** regroupe les avis liés. Son statut est calculé, jamais saisi dans l'avis.

**R1. Doublons**

1. Même `idweb` : même avis, à ne stocker qu'une fois.
2. Avis reliés par R2 : versions d'une même consultation, à regrouper et non à supprimer.
3. Même acheteur et même objet sans lien : **doublon possible**, à signaler sans fusion automatique. Le trimestre en compte 144 groupes, dont 28 avec la même date limite. Ce peut être un doublon entre familles ([26-117806](https://www.boamp.fr/pages/avis/?q=idweb:26-117806) et [26-117808](https://www.boamp.fr/pages/avis/?q=idweb:26-117808)) ou une relance (cas E).

**R2. Rattacher un avis**, dans cet ordre :

1. `annonce_lie`, en suivant toute la chaîne ;
2. `contractfolderid` identique (JOUE) ;
3. `ChangedNoticeIdentifier` cherché dans `donnees` (JOUE) ;
4. sinon, avis « non rattaché », à vérifier. Ne jamais rattacher sur le seul titre.

**R3. Rectificatifs**

1. Est une modification tout avis avec `etat = RECTIFICATIF`, ou `APPEL_OFFRE` / `INITIAL` avec un `annonce_lie` vers un avis de marché.
2. JOUE : la version la plus récente fait foi.
3. FNS et MAPA : l'avis initial reste la base et le texte du rectificatif s'affiche à côté. Une nouvelle date lue dans le texte est proposée, puis validée par une personne.
4. Tant que ce n'est pas fait, la date limite est « à vérifier ».

**R4. Annulations**

1. Annulation certaine : `nature = ANNULATION` (FNS, MAPA) ou `etat = ANNULATION` (JOUE).
2. Annulation possible : code `cancel` ou `cancel-intent` avec un autre `etat`. Statut « à vérifier », hors de la liste active.
3. L'annulation vaut pour la consultation visée et toutes ses versions.
4. Elle ne s'étend pas à une relance non liée (cas E), qui est une nouvelle consultation.
5. Annulation d'un avis de pré-information ou d'attribution : ne pas conclure que le marché est annulé.
6. Conserver le motif publié.

**R5. Attributions**

1. Reconnaître `nature = ATTRIBUTION`. Ne jamais la présenter comme une opportunité ouverte.
2. JOUE : lire le résultat de chaque lot. `selec-w` : attribué. `clos-nw` : clos sans titulaire. `open-nw` : pas encore de titulaire.
3. FNS et MAPA : le résultat est en texte, donc « attribution publiée, à lire ».
4. Un lot sans titulaire peut annoncer une relance : à surveiller, sans la présumer.
5. Une attribution sans avis rattaché est gardée comme information de marché.

**R6. Historique**

1. Ne jamais modifier ni supprimer un avis enregistré. Ajouter chaque nouvel avis.
2. Garder la date de publication, la date de collecte et une empreinte du contenu.
3. Conserver les valeurs successives de la date limite avec l'avis qui les porte.
4. Pouvoir justifier tout statut par l'`idweb` et l'URL de l'avis en cause.

**R7. Afficher une opportunité comme active** seulement si :

1. la dernière version est un avis `APPEL_OFFRE` ;
2. aucune annulation certaine ou possible ne la vise ;
3. aucune attribution ne la vise, sauf lots encore ouverts confirmés par lecture ;
4. sa date limite est future et n'est pas « à vérifier ».

Une date absente ou un lien douteux donne « à vérifier », jamais « active ». Les avis liés sont à revérifier juste avant l'affichage.

**R8. Géographie**

1. Présélectionner avec `code_departement`, sans zéro initial.
2. Afficher séparément publication, acheteur et exécution. Ne jamais appeler `code_departement` « lieu d'exécution ».
3. Lire le lieu d'exécution dans `donnees` et indiquer « non renseigné » s'il manque.
4. Pour les prestations numériques, souvent réalisables à distance, ne pas écarter un avis sur le seul département **[Hypothèse]**.

### 13.7 Limites et points à confirmer

**Limites de l'étude**

- Un seul trimestre, et une seule date d'observation.
- Les codes eForms ont été lus sur décembre pour les rectificatifs, et sur huit jours pour les attributions.
- La lecture des textes repose sur des mots-clés.
- Les pages `url_avis` n'ont pas été contrôlées dans un navigateur : les faits viennent du contenu renvoyé par l'API.
- Aucun nom de personne ni coordonnée n'a été repris. Le champ `donnees` en contient : à filtrer dès la collecte.

**À confirmer**

- [ ] Accord de la DILA sur l'usage automatisé (12.4).
- [ ] DILA : sens exact de `code_departement`, et abandon éventuel de `code_departement_prestation`.
- [ ] DILA : traitement du fuseau horaire de `datelimitereponse` selon la famille d'avis.
- [ ] DILA : pourquoi des rectificatifs eForms sont publiés avec `etat = INITIAL`.
- [ ] Sens de `cancel` avec `etat = RECTIFICATIF` (cas G), par lecture de l'avis officiel.
- [ ] Règles R1 à R8, à valider par Alex.
