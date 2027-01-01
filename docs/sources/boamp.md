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

Les exports sont une solution de secours ou une base de comparaison, mais l'API paraît mieux adaptée à une collecte incrémentale ciblée. Le flux XML/HTML mérite une étude complémentaire seulement si l'API ne permet pas de retrouver de manière fiable les rectificatifs ou le contenu complet.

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

La fiche actuelle du jeu de données BOAMP indique une mise à disposition le jour de publication, deux fois par jour, sept jours sur sept. Une ancienne fiche de service API évoque une mise à jour hebdomadaire : cette information paraît ancienne et ne doit pas être reprise comme fréquence actuelle sans confirmation.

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
