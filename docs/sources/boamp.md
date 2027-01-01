# Étude de source — BOAMP

**Projet :** VIGIA  
**Tâche :** S0-02  
**Date de l'étude :** 1er janvier 2027  
**Statut :** évaluation favorable avec réserves — filtres et pagination testés directement sur l'API (section 12) ; conditions d'usage automatisé à confirmer par la DILA.

## 1. Conclusion exécutive

**Décision proposée : retenir le BOAMP comme première source publique de VIGIA, avec réserves.**

La DILA met à disposition une API gratuite, sans authentification apparente pour la consultation testée, ainsi qu'un flux de données ouvertes téléchargeable. Une requête réelle sur l'API Explore v2.1 a répondu et a renvoyé un enregistrement JSON.

La source expose des champs directement utiles à VIGIA : identifiant d'avis, objet, acheteur, date de publication, date limite de réponse, département, type/nature d'avis, procédure, état, codes et libellés de descripteurs, liens entre annonces et URL de l'avis.

Les réserves à lever avant de coder :
- quotas affichés par l'API mais non documentés, et `robots.txt` excluant `/api/` : usage automatisé à confirmer par la DILA (12.4) ;
- pas de champ CPV : recherche dans le contenu, puis contrôle local (12.2) ;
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
| Recherche filtrée récente | Confirmée (12.1) |
| CPV et filtres | Pas de champ CPV ; recherche dans `donnees` testée, contrôle local nécessaire (12.2) |
| Rectificatifs/annulations | Champs de liaison repérés, cas réels à tester |
| Fréquence de mise à jour | 2 fois/jour, 7 j/7 annoncées ; publication quotidienne confirmée, rythme de l'API à mesurer (12.5) |
| Quotas | Compteur de 2 000 000 par jour affiché par l'API, partagé et non documenté (12.4) |
| Licence | Licence Ouverte 2.0 indiquée |
| Couverture exhaustive | Non |

### Actions restant nécessaires avant clôture complète de S0-02

- [x] Tester une recherche filtrée sur les annonces publiées récemment (12.1).
- [x] Vérifier le filtrage par CPV, nature et date limite (12.1, 12.2).
- [ ] Vérifier le filtrage par département.
- [ ] Étudier un échantillon de rectificatifs, annulations et avis d'attribution.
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
- **`datelimitereponse` est en UTC.** L'avis 26-125532 affiche `11:00+00:00` pour une échéance à 12 h, heure de Paris. Convertir avant affichage.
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
