<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/Logo-diginamic-color-blk.png">
    <img src="assets/Logo-diginamic-color.svg" alt="Diginamic Formation" width="358">
  </picture>
</p>

# Sécurité logicielle avec Python

Module de 2 jours du parcours API Python, pour le titre de Concepteur
développeur d'applications (CDA, RNCP37873).

## Objectifs

À l'issue de ce module, vous serez capable de :

- **authentifier** une requête au bon endroit de la chaîne, et savoir ce qu'une dépendance de route empêche et n'empêche pas ;
- **stocker** un mot de passe sans jamais pouvoir le relire, en réglant le coût du hachage par la mesure ;
- **tenir** une session ou un jeton, avec les attributs, les durées de vie et les points de révocation qui vont avec ;
- **autoriser** côté serveur, par une matrice de droits qui refuse par défaut, et distinguer 401, 403 et 404 ;
- **déléguer** une authentification par OAuth2 et OpenID Connect, en lisant les jetons plutôt qu'en croyant les promesses du client ;
- **protéger** les données au repos et sortir les secrets du dépôt, du code vers le fichier local puis vers un coffre ;
- **minimiser** ce qui est collecté et conservé, et supprimer une donnée partout où elle survit à sa suppression.

## Sommaire

| # | Chapitre | # | Chapitre |
| --- | --- | --- | --- |
| 01 | [Authentifier : principes et menaces](01-authentification-principes.md) | 07 | [OpenID Connect : lire les notions et un jeu de jetons](07-oidc.md) |
| 02 | [Stocker et vérifier les mots de passe](02-mots-de-passe.md) | 08 | [Chiffrement et protection des données](08-chiffrement-donnees.md) |
| 03 | [Sessions et cookies](03-sessions-cookies.md) | 09 | [Secrets, clés et configuration sensible](09-secrets.md) |
| 04 | [Jetons JWT : émettre, transmettre, valider](04-jwt.md) | 10 | [Minimisation, conservation et droits des personnes](10-protection-donnees.md) |
| 05 | [Autorisation et contrôle d'accès côté serveur](05-autorisation.md) | A | [Glossaire et ressources](A-Glossaire-et-ressources.md) |
| 06 | [OAuth2 : déléguer sans partager le mot de passe](06-oauth2.md) | | |

### Et après les chapitres

|  | Support |
| --- | --- |
| 🟢 | [TP-05, durcir une API de bout en bout](11-TP-05-durcissement.md) |

## Organisation

- Durée : 2 jours.
- Modalité : mixte (présentiel ou distanciel).
- Encadrement : formateur.
- Auteur : Robin Hotton (robinhotton).

## Prérequis

Les quatre modules précédents du parcours, ou un niveau équivalent, sont
nécessaires : savoir écrire une API REST avec FastAPI, la brancher sur une base
SQLite avec SQLModel, disposer d'une suite de tests pytest qui passe et d'un
pipeline d'intégration continue.

Le module ne repart pas d'un projet neuf : chacun durcit l'API de réservation
construite dans les journées précédentes. Le socle tient en deux ressources,
`salle` et `reservation`, et six routes, sans préfixe.

- **Python 3.12 ou plus récent.** Les exemples du cours sont écrits pour cette version.
- **`bcrypt` et `PyJWT`**, installables par `pip`. Les deux chapitres concernés disent comment procéder.
- **Aucun compte externe n'est requis.** Les chapitres 06 et 07 lisent des échanges et des jetons réels, sans créer de client chez un fournisseur d'identité.

## Ce que le module ne couvre pas

Ni l'implémentation d'un serveur d'autorisation OAuth2 ou d'un fournisseur
d'identité, ni l'audit d'intrusion, ni la mise en oeuvre d'un coffre
d'entreprise, ni le traitement juridique d'une conformité. Ces sujets sont
nommés là où ils se situent, sans être mis en oeuvre.
