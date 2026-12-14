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
- **protéger** les données au repos et sortir les secrets du dépôt, du code vers le fichier local puis vers un coffre ;
- **minimiser** ce qui est collecté et conservé, et supprimer une donnée partout où elle survit à sa suppression.

## Sommaire

| # | Chapitre | # | Chapitre |
| --- | --- | --- | --- |
| 01 | [Authentifier : principes et menaces](01-authentification-principes.md) | 08 | [Chiffrement et protection des données](08-chiffrement-donnees.md) |
| 02 | [Stocker et vérifier les mots de passe](02-mots-de-passe.md) | 09 | [Secrets, clés et configuration sensible](09-secrets.md) |
| 03 | [Sessions et cookies](03-sessions-cookies.md) | 10 | [Minimisation, conservation et droits des personnes](10-protection-donnees.md) |
| 04 | [Jetons JWT : émettre, transmettre, valider](04-jwt.md) | A | [Glossaire et ressources](A-Glossaire-et-ressources.md) |
| 05 | [Autorisation et contrôle d'accès côté serveur](05-autorisation.md) | | |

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
- **Aucun compte externe n'est requis.**

## Ce que le module ne couvre pas

Ni la délégation d'authentification par OAuth2 et OpenID Connect, ni
l'implémentation d'un serveur d'autorisation ou d'un fournisseur d'identité, ni
l'audit d'intrusion, ni la mise en oeuvre d'un coffre d'entreprise, ni le
traitement juridique d'une conformité. Les deux protocoles sont nommés en
ouverture de fin, avec ce qu'ils résolvent et le moment où on les rencontre, sans
être mis en oeuvre. Les autres sujets sont nommés là où ils se situent, sans être
mis en oeuvre.
