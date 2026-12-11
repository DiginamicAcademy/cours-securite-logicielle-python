# Syllabus : Sécurité logicielle avec Python

## Fiche signalétique

| Information | Valeur |
| --- | --- |
| Intitulé | Sécurité logicielle avec Python |
| Titre visé | Titre professionnel Concepteur développeur d'applications (RNCP37873), niveau 6, certificateur : Ministère du Travail et des Solidarités |
| Blocs travaillés | BC01 : Développer une application sécurisée ; BC02 : Concevoir et développer une application sécurisée organisée en couches ; BC03 : Préparer le déploiement d'une application sécurisée |
| Durée | 2 jours, soit 14 heures |
| Modalité | mixte : la formation peut se dérouler en présentiel, en distanciel ou en mode mixte |
| Encadrement | par un formateur ou une formatrice, qui peut intervenir en présentiel ou à distance |
| Rythme | 9h00 à 12h30 et 13h30 à 17h00 |

## Public visé

Le module s'adresse aux personnes inscrites à un parcours de préparation du titre professionnel Concepteur développeur d'applications (RNCP37873), niveau 6, délivré par le Ministère du Travail et des Solidarités. Il constitue le dernier module du parcours API Python.

## Prérequis

Les quatre modules précédents du parcours, ou un niveau équivalent, sont nécessaires :

- savoir écrire une API REST avec FastAPI ;
- la brancher sur une base SQLite avec SQLModel ;
- disposer d'une suite de tests pytest qui passe ;
- disposer d'un pipeline d'intégration continue.

Le module ne repart pas d'un projet neuf : chaque apprenant durcit l'API de réservation construite dans les journées précédentes. Le socle tient en deux ressources, `salle` et `reservation`, et six routes, sans préfixe.

- Python 3.12 ou plus récent.
- Les bibliothèques du module, bcrypt, PyJWT, cryptography et pydantic-settings, s'installent avec pip.
- Aucun compte externe n'est requis : les chapitres OAuth2 et OpenID Connect déroulent des échanges et lisent des jeux de jetons, sans créer de client chez un fournisseur d'identité.

## Objectifs pédagogiques et contribution au bloc

### Objectifs pédagogiques

À l'issue du module, les apprenants sont capables de :

- **O1.** authentifier une requête au bon endroit de la chaîne, et savoir ce qu'une dépendance de route empêche et n'empêche pas ;
- **O2.** stocker un mot de passe sans jamais pouvoir le relire, en réglant le coût du hachage par la mesure ;
- **O3.** tenir une session ou un jeton, avec les attributs, les durées de vie et les points de révocation qui vont avec ;
- **O4.** autoriser côté serveur, par une matrice de droits qui refuse par défaut, et distinguer 401, 403 et 404 ;
- **O5.** déléguer une authentification par OAuth2 et OpenID Connect, en lisant les jetons plutôt qu'en croyant les promesses du client ;
- **O6.** protéger les données au repos et sortir les secrets du dépôt, du code vers le fichier local puis vers un coffre ;
- **O7.** minimiser ce qui est collecté et conservé, et supprimer une donnée partout où elle survit à sa suppression.

### Contribution au bloc

Le module travaille les compétences suivantes du référentiel RNCP37873.

**BC01 : Développer une application sécurisée**

- Installer et configurer son environnement de travail en fonction du projet.
- Développer des composants métier.

**BC02 : Concevoir et développer une application sécurisée organisée en couches**

- Définir l'architecture logicielle d'une application.
- Développer des composants d'accès aux données SQL et NoSQL.

**BC03 : Préparer le déploiement d'une application sécurisée**

- Préparer et exécuter les plans de tests d'une application.
- Préparer et documenter le déploiement d'une application.

## Programme minuté

La formation se déroule sur deux journées, de 9h00 à 12h30 et de 13h30 à 17h00, avec une pause déjeuner de 12h30 à 13h30. Chaque journée comprend une pause le matin et une pause l'après-midi.

### Journée 1

| Horaire | Phase | Contenu | Objectifs |
| --- | --- | --- | --- |
| 09h00-09h30 | Ouverture | Présentation du module, du fil rouge de l'API de réservation, du contrat des six routes et des modalités d'évaluation. | O1 à O7 |
| 09h30-11h00 | Chapitre 01 et exercices 1 et 2 | Authentifier : principes et menaces. Identification, authentification, autorisation ; familles de facteurs ; attaques contre une page de connexion ; point de contrôle ; journalisation sans secret. | O1, O7 |
| 11h00-11h15 | Pause | | |
| 11h15-12h30 | Chapitre 02 et exercices 3 à 5 | Stocker et vérifier les mots de passe. Hachage lent, sel, coût mesuré, politique de mots de passe et migration. | O2 |
| 12h30-13h30 | Déjeuner | | |
| 13h30-14h45 | Chapitre 03 et exercices 6 et 7 | Sessions et cookies. Cycle de vie, identifiant opaque, attributs de sécurité, fixation de session et CSRF. | O3 |
| 14h45-15h00 | Pause | | |
| 15h00-16h15 | Chapitre 04 et exercices 8 à 10 | Jetons JWT : émettre, transmettre, valider. Structure, claims, validation, durée de vie, renouvellement et révocation. | O3 |
| 16h15-17h00 | Chapitre 05, début | Autorisation et contrôle d'accès côté serveur. Rôle, permission et propriétaire ; matrice de droits. | O4 |

### Journée 2

| Horaire | Phase | Contenu | Objectifs |
| --- | --- | --- | --- |
| 09h00-10h15 | Chapitre 05, suite et exercices 11 à 13 | Dépendance qui refuse par défaut, contrôle au niveau objet, matrice de droits et tests. | O4 |
| 10h15-10h30 | Pause | | |
| 10h30-11h30 | Chapitre 06 et exercice 14 | OAuth2 : déléguer sans partager le mot de passe. Quatre rôles, flux par code avec PKCE, client credentials et portées. | O5 |
| 11h30-12h30 | Chapitre 07 et exercices 15 et 16 | OpenID Connect : lire les notions et un jeu de jetons. Document de découverte, trois jetons, validation du jeton d'identité et `sub` comme clé stable. | O5 |
| 12h30-13h30 | Déjeuner | | |
| 13h30-14h30 | Chapitre 08 et exercices 17 et 18 | Chiffrement et protection des données. Propriétés, modes authentifiés, nonce, création, stockage et rotation des clés. | O6 |
| 14h30-15h15 | Chapitre 09 et exercices 19 et 20 | Secrets, clés et configuration sensible. Configuration par environnement, coffre, rotation et fuite dans Git. | O6 |
| 15h15-15h30 | Pause | | |
| 15h30-16h15 | Chapitre 10 et exercices 21 et 22 | Minimisation, conservation et droits des personnes. Fiche de traitement, purge, journal et routes de droits. | O7 |
| 16h15-17h00 | TP-05 | Durcir une API de bout en bout. Présentation du démarrage depuis un clone neuf, des six chantiers, du registre de durcissement, de la fiche de protection des données et de la note de synthèse ; lancement du travail. | O1 à O7 |

Le TP-05 est le travail de fin de parcours. La séance en présente le cadre et lance le travail ; sa réalisation se poursuit hors séance, avec l'appui du formateur ou de la formatrice, jusqu'au rendu au tag `tp-05`.

## Méthodes pédagogiques

- La formation alterne des apports courts, des démonstrations sur l'API de réservation et des exercices individuels corrigés en séance. Chaque notion est mise à l'épreuve dans le code et dans les tests, pas seulement décrite.
- Le fil rouge est l'API de réservation, avec ses deux ressources et ses six routes. Les apprenants partent du socle corrigé du TP-04 et le durcissent progressivement ; le TP-05 assemble les mécanismes.
- Les chapitres fournissent le support de référence. La séance en reprend les décisions clés, les exercices et les retours d'erreur.
- L'encadrement est assuré par un formateur ou une formatrice, qui peut intervenir en présentiel ou à distance selon la modalité retenue.
- Le QCM formatif et les exercices donnent des retours réguliers. Le TP-05 fait l'objet d'une auto-évaluation et d'une relecture.

## Moyens

- Un poste de travail par apprenant, avec Python 3.12 ou plus récent, FastAPI, SQLModel, pytest, bcrypt, PyJWT, cryptography, pydantic-settings et SQLite.
- Un dépôt Git par apprenant, un accès à un outil d'évaluation en ligne (LMS) pour le QCM, et les chapitres du cours.
- En présentiel : une salle équipée, un vidéoprojecteur et un tableau. En distanciel : une visioconférence, le partage d'écran et l'accès aux supports numériques. En mode mixte, les deux dispositifs sont possibles.
- L'encadrement est assuré par un formateur ou une formatrice, sur place en présentiel et à distance en distanciel.

## Modalités d'évaluation

### Évaluation formative

- Les 22 exercices des chapitres 01 à 10 sont corrigés en séance et ne sont pas notés pour le bulletin.
- Le QCM formatif Sécurité logicielle avec Python (M7) comporte 20 questions à choix unique, quatre options, deux par chapitre de 01 à 10, sans item sur le TP-05. Il se réalise sur un outil d'évaluation en ligne (LMS), en une seule tentative, sans limitation de temps, sans note minimale et sans note au bulletin ; la correction commentée est affichée.

### Évaluation certificative

- Le TP-05, Durcir une API de bout en bout, est noté sur 20. Il porte sur 12 items, complétés par 3 items demandés hors barème et par une grille d'auto-évaluation.
- Le rendu est le dépôt mené du tag `tp-04` au tag `tp-05`, avec le rapport de preuves, le registre de durcissement, la fiche de protection des données et la note de synthèse. Chaque ligne du registre doit porter une preuve ; une preuve contenant un secret ou une donnée personnelle est retirée et la ligne n'est pas créditée.
- Quatre défauts sont éliminatoires : un mot de passe en clair en base, un jeton accepté sans vérification de signature, une route de gestion ouverte à un rôle non administrateur, une clé privée versionnée.
- Une seconde passe porte sur les seuls items non crédités, avec le registre mis à jour.

## Accessibilité

- La formation peut se dérouler en présentiel, en distanciel ou en mode mixte.
- En présentiel, la salle et les postes sont choisis pour permettre l'accès et la circulation. En distanciel, la visioconférence et le partage d'écran permettent de suivre les démonstrations.
- Les supports sont fournis en format numérique. Les personnes qui rencontrent une difficulté de vue, d'audition, de mobilité ou de rythme signalent leurs besoins au formateur ou à la formatrice ; les supports, les pauses et le rythme sont adaptés.
- Les exercices et le TP-05 peuvent faire l'objet d'aménagements de temps ou de format de rendu, sans modifier les compétences évaluées.

## Ressources

Les chapitres et le TP-05 sont les ressources du module. Chaque entrée donne le contenu et la portée pédagogique, reliée aux objectifs ci-dessus.

| Ressource | Résumé | Portée pédagogique |
| --- | --- | --- |
| Chapitre 01, Authentifier : principes et menaces | Distingue identification, authentification et autorisation, nomme les trois familles de facteurs et les quatre attaques d'une page de connexion, place le contrôle dans une dépendance FastAPI unique et journalise un refus sans écrire le secret. | Contribue à O1, authentifier une requête au bon endroit, et à O7, ne pas laisser un identifiant ou un secret dans un journal. Il fournit le vocabulaire et le point de contrôle que les chapitres suivants réutilisent. |
| Chapitre 02, Stocker et vérifier les mots de passe | Explique pourquoi un hachage rapide ne convient pas, règle le coût de bcrypt par la mesure, vérifie sans comparer en clair, écrit une politique de mots de passe et migre un stockage ancien. | Contribue à O2, stocker un mot de passe sans jamais pouvoir le relire. Il donne la première brique du socle, l'empreinte qui ne se relit pas, et la mesure qui règle son coût. |
| Chapitre 03, Sessions et cookies | Décrit le cycle de vie d'une session, l'identifiant opaque tenu côté serveur, les attributs Secure, HttpOnly et SameSite, la fixation de session et le CSRF. | Contribue à O3, tenir une session ou un jeton avec ses attributs et ses points de révocation. Il montre l'alternative à état du jeton et les protections propres au cookie. |
| Chapitre 04, Jetons JWT : émettre, transmettre, valider | Décompose le JWT en trois segments, choisit les claims qui décident, valide en imposant l'algorithme, la clé, l'audience et l'émetteur, puis traite la durée de vie, le renouvellement et la révocation. | Contribue à O3. Il fournit le mécanisme porteur retenu pour l'API de réservation et les trois refus que le TP-05 doit provoquer. |
| Chapitre 05, Autorisation et contrôle d'accès côté serveur | Distingue rôle, permission et propriétaire, écrit une dépendance qui refuse par défaut, ferme l'accès au niveau objet en filtrant la requête et couvre une matrice de droits par des tests. | Contribue à O4, autoriser côté serveur par une matrice qui refuse par défaut. Il transforme l'identité vérifiée en décision d'accès et fournit la matrice que le TP-05 applique case par case. |
| Chapitre 06, OAuth2 : déléguer sans partager le mot de passe | Nomme les quatre rôles, déroule le flux par code avec PKCE et le flux client credentials, explique les portées et ce qu'OAuth2 ne dit pas de l'identité. | Contribue à O5, déléguer une authentification par OAuth2 et OpenID Connect. Il donne la délégation d'autorisation et prépare la lecture d'OIDC. |
| Chapitre 07, OpenID Connect : lire les notions et un jeu de jetons | Ajoute la couche d'identité à OAuth2, lit le document de découverte, distingue jeton d'accès, jeton d'identité et jeton de rafraîchissement, valide un jeton d'identité et relie le `sub` à un compte local. | Contribue à O5. Il apprend à lire un jeu de jetons et à ne pas recopier les claims dans le modèle. |
| Chapitre 08, Chiffrement et protection des données | Distingue confidentialité, intégrité et authenticité, choisit entre chiffrement symétrique et asymétrique, chiffre un champ avec AES-GCM et un nonce par écriture, puis crée, stocke et fait tourner les clés. | Contribue à O6, protéger les données au repos et sortir les secrets du dépôt. Il fournit le chiffrement de la colonne du téléphone et la rotation des clés. |
| Chapitre 09, Secrets, clés et configuration sensible | Range une valeur en configuration, donnée sensible ou secret, explique ce qu'un fichier d'environnement ne protège pas, charge et valide la configuration au démarrage, décrit le coffre et la réaction à une fuite dans Git. | Contribue à O6. Il sort les clés du dépôt et fait échouer le démarrage quand un réglage obligatoire manque. |
| Chapitre 10, Minimisation, conservation et droits des personnes | Applique la minimisation à un modèle existant, distingue donnée personnelle, pseudonymisation et anonymisation, fixe une durée de conservation avec une purge, nettoie les journaux et sert les droits d'accès, de rectification et d'effacement. | Contribue à O7, minimiser ce qui est collecté et conservé, et supprimer une donnée partout où elle survit. Il donne la fiche de protection des données et les routes `GET /moi/donnees` et `DELETE /moi` du TP-05. |
| TP-05, Durcir une API de bout en bout | Reprend l'API de réservation au tag `tp-04` et la mène au tag `tp-05` : démarrage depuis un clone neuf, mots de passe, jeton, autorisation, données sensibles, jeu d'identité et non-régression, avec un rapport de preuves, un registre de durcissement, une fiche de protection des données et une note de synthèse. | Mobilise O1 à O7 et sert d'évaluation certificative. Chaque ligne du registre relie un mécanisme à une preuve et à une limite connue. |
| Annexe A, Glossaire et ressources | Rassemble les définitions du module et les références officielles, RFC, fiches OWASP, CNIL et bibliothèques. | Soutient tous les objectifs par le vocabulaire commun. Ce n'est pas un chapitre à travailler en séance, mais une référence à consulter au fil des chapitres. |

## Mise à jour

- Dernière mise à jour : 11 décembre 2026.
- Version du cours : v0.0.5.
- Référentiel RNCP consulté le 11 décembre 2026 : https://www.francecompetences.fr/recherche/rncp/37873/
