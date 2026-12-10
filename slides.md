---
marp: true
theme: default
style: |
  section {
    background: #121114;
    color: #ccc;
    font-size: 20px;
    padding: 60px;
    font-family: "Segoe UI", "Noto Sans", sans-serif;
  }
  h1, h2, h3 { color: #8393f0; }
  h1 { font-size: 50px; }
  h2 { font-size: 34px; }
  h3 { font-size: 26px; }
  strong { color: inherit; font-weight: 700; }
  table { font-size: 0.85em; }
  th { color: #8393f0; }
  pre { background: #17151a; color: #ccc; }
  pre code, pre code.hljs, .hljs { color: inherit !important; }
  blockquote { border-left: 4px solid #67b26f; padding-left: 16px; color: inherit; opacity: 0.9; font-style: normal; }
  header { color: inherit; opacity: 0.7; font-size: 0.6em; }
  section.lead { justify-content: center; text-align: center; }
  section.lead h1 { font-size: 60px; }
  section.lead h2 { font-size: 26px; color: inherit; opacity: 0.72; font-weight: normal; }
  section.statement { justify-content: center; }
  section.statement h1 { font-size: 44px; }
  section.intercalaire { justify-content: center; text-align: center; }
  section.intercalaire h1 { font-size: 42px; }
  section.intercalaire h2 { font-size: 24px; color: inherit; opacity: 0.72; font-weight: normal; }
  section.intercalaire ul { font-size: 0.8em; text-align: left; display: inline-block; margin: 1.2em auto 0; }
  section.exercise { border-top: 10px solid #4a90d9; }
  section.correction { border-top: 10px solid #67b26f; }
  .hljs-keyword, .hljs-built_in { color: #8261f1; }
  .hljs-string { color: #298b52; }
  .hljs-number { color: #d24e45; }
  .hljs-comment { color: #717c88; }
  .hljs-title, .hljs-function { color: #9d6d0e; }
  .hljs-type, .hljs-params { color: #118797; }
paginate: true
header: "Module 7 - Sécurité logicielle avec Python"
footer: "![height:20px](assets/Logo-diginamic-color-blk.png)"
---

<!-- _class: lead -->
<!-- _header: "" -->
<!-- _paginate: false -->

# Sécurité logicielle avec Python

## Module 7 - Authentifier, autoriser, protéger

---

<!-- _class: statement -->
<!-- _header: "" -->

# Une sécurité qui se raconte ne protège pas.

Une dépendance de route, un coût de hachage, une matrice de droits : ce qui tient ne se déclare pas, il se mesure et se teste. Un mécanisme dont on ne sait pas ce qu'il refuse n'a pas été écrit, il a été espéré.

---

## Ce que couvre ce module

- Situer les trois verbes de l'identité, les familles de facteurs et les campagnes qu'une page de connexion subit.
- Remplacer un stockage en clair, régler le coût du hachage par la mesure, migrer sans invalider un compte.
- Tenir une session ou un jeton, avec les durées de vie, le renouvellement et les points de révocation.
- Décider côté serveur, par rôle et par propriétaire, et prouver la décision par une matrice testée.
- Lire OAuth2 et OIDC sans fournisseur, protéger une donnée au repos, sortir un secret du dépôt.

Dix chapitres, vingt-deux exercices, un registre de durcissement : le diagnostic des faiblesses n'est pas refait ici.

---

## Le programme du module

| # | Chapitre | Ce qu'il traite |
| --- | --- | --- |
| 01 | Authentifier : principes et menaces | trois verbes, et un point de contrôle |
| 02 | Stocker et vérifier les mots de passe | une empreinte, jamais un clair |
| 03 | Sessions et cookies | un état côté serveur, un identifiant opaque |
| 04 | Jetons JWT : émettre, transmettre, valider | signé n'est pas chiffré |
| 05 | Autorisation et contrôle d'accès côté serveur | la décision, prise sur l'objet |
| 06 | OAuth2 : déléguer sans partager le mot de passe | quatre rôles, un code |
| 07 | OpenID Connect : lire les notions et un jeu de jetons | trois jetons, un seul à valider |
| 08 | Chiffrement et protection des données | trois propriétés, deux familles de clés |
| 09 | Secrets, clés et configuration sensible | ce qui vit hors du dépôt |
| 10 | Minimisation, conservation et droits des personnes | ce qu'on garde, ce qu'on efface |

- TP-05 : durcir une application Python
- Glossaire et ressources du module

---

<!-- _class: intercalaire -->
<!-- header: "Module 7 · 01 - Authentifier : principes et menaces" -->
<!-- _header: "" -->

# 01 - Authentifier : principes et menaces

## Trois verbes, et un seul point de contrôle

- Trois questions, trois réponses
- Preuves d'identité et facteurs
- Quatre attaques dans une trace
- Un point de contrôle, un journal

Exercices 1 et 2.

---

## Trois questions, trois réponses

| Verbe | La question qu'il tranche | Ce qu'il laisse après lui |
| --- | --- | --- |
| Identification | qui prétendez-vous être | un nom, pas encore une preuve |
| Authentification | ce que vous avancez est-il vrai | une identité vérifiée, à cet instant |
| Autorisation | ce que vous avez le droit de faire | une décision, à chaque appel |

- L'ordre ne s'inverse pas : une autorisation décidée sur un nom non prouvé ne protège rien.
- Une API qui vérifie tous ses jetons et n'en tire aucun contrôle reste ouverte, avec une trace d'authentification en plus.

---

## Preuves d'identité et facteurs

![h:220](assets/svg/controle-authentification.svg)

- Trois familles : une connaissance, une possession, ce que l'on est.
- Un facteur ne vaut que par ce qu'il résiste ; deux facteurs de la même famille n'en font pas deux.
- Le contrôle se place en un seul endroit : une dépendance, lue avant la fonction de la route.

---

## Quatre attaques dans une trace

| Attaque | Ce qu'elle essaie | Le signal qui la trahit |
| --- | --- | --- |
| Force brute | tous les mots de passe d'un compte | un compte, beaucoup d'échecs, peu d'adresses |
| Bourrage d'identifiants | des couples déjà volés ailleurs | beaucoup de comptes, un ou deux essais chacun |
| Énumération | quels comptes existent | deux réponses différentes pour deux cas voisins |
| Rejeu | une preuve déjà capturée | la même preuve présentée deux fois |

- L'axe du compteur se choisit avant l'incident : par compte, par adresse, ou par le couple des deux.
- Un verrouillage définitif arrête l'attaquant sur un compte et le pousse au suivant : la fenêtre glissante tient mieux.

---

<!-- _class: exercise -->

## Exercices du chapitre 01

Énoncés et corrigés : [exercices 1 et 2](https://github.com/DiginamicAcademy/cours-securite-logicielle-python/blob/main/01-authentification-principes.md#01-exercices).

- 1\. Un mécanisme par contexte, la preuve et sa famille, le contexte qui justifie un second facteur, et le risque que celui sans humain conserve quel que soit le choix.
- 2\. Six lignes de journal : les deux mots de passe en clair, le jeton recopié, leur réécriture, et ce que les séries d'échecs révèlent.

---

<!-- _class: intercalaire -->
<!-- header: "Module 7 · 02 - Stocker et vérifier les mots de passe" -->
<!-- _header: "" -->

# 02 - Stocker et vérifier les mots de passe

## Un mot de passe ne se stocke pas, il se transforme

- Pourquoi un hachage rapide ne convient pas
- Sel, coût et choix de la bibliothèque
- Vérifier sans jamais comparer en clair
- Une politique, puis une migration

Exercices 3 à 5.

---

## Pourquoi un hachage rapide ne convient pas

- Une fonction rapide est rapide par construction : elle sert à vérifier beaucoup de données, pas à garder un secret.
- Un attaquant muni de la base emploie la même machine, et le même temps lui rend le même service.
- Le sel empêche une liste précalculée de casser deux comptes d'un coup ; il ne ralentit personne.
- Ce qui protège est le coût : chaque vérification coûte un temps qu'on choisit.
- Une empreinte ne se relit pas : on recalcule, puis on compare deux transformations.

---

## L'empreinte bcrypt

![h:220](assets/svg/empreinte-bcrypt.svg)

- Quatre morceaux dans une seule chaîne : l'algorithme, le coût, le sel, le condensat.
- Rien à ranger à côté : la bibliothèque relit le sel et le coût dans l'empreinte qu'on lui donne.
- Soixante caractères, quelle que soit la longueur du mot de passe.

---

## Stocker et vérifier

```python
import bcrypt

COUT = 12


def hash_password(clair: str) -> str:
    """Rend une empreinte bcrypt, sel et coût compris dans la chaîne."""
    return bcrypt.hashpw(clair.encode(), bcrypt.gensalt(COUT)).decode()


def verify_password(clair: str, empreinte: str) -> bool:
    """Compare un clair à une empreinte, sans jamais comparer deux clairs."""
    return bcrypt.checkpw(clair.encode(), empreinte.encode())
```

- `gensalt` tire un sel neuf à chaque appel : deux comptes de même mot de passe n'ont pas la même empreinte.
- Le clair ne vit que le temps de la requête, et n'est jamais écrit.

---

## Le coût se règle par la mesure

| Coût | Durée par vérification |
| --- | --- |
| 10 | 56 ms |
| 12 | 292 ms |
| 14 | 961 ms |

- Deux incréments multiplient le travail par quatre : le coût 16 demanderait près de quatre secondes.
- Le coût se règle sur la machine qui sert, et se remesure quand elle change.
- À cinquante connexions par minute, le coût 12 tient ; c'est la rafale de tentatives que la limitation de débit borne.

---

## Une politique qui refuse les compromis

- Une longueur minimale, sans règles de composition : les majuscules imposées produisent des variantes prévisibles.
- Une liste de mots de passe compromis, refusée à la création comme au changement.
- Pas de rotation imposée : elle pousse à écrire le mot de passe sur un papier.
- L'identifiant inconnu se vérifie quand même, sur une empreinte factice, pour que la durée ne dise rien.
- Une empreinte d'un format ancien se réécrit à la connexion réussie, jamais sur un échec.

---

<!-- _class: exercise -->

## Exercices du chapitre 02

Énoncés et corrigés : [exercices 3 à 5](https://github.com/DiginamicAcademy/cours-securite-logicielle-python/blob/main/02-mots-de-passe.md#02-exercices).

- 3\. Deux fonctions bcrypt au coût 12, trois tests, puis la passe de migration de trois comptes et l'explication des deux empreintes différentes.
- 4\. Trois durées relevées aux coûts 10, 12 et 14, le coût 16 par le calcul, et le coût à retenir pour cinquante connexions par minute.
- 5\. Trois tests d'écriture : une empreinte ancienne reconnue, un refus qui ne réécrit rien, un format inconnu qui lève une erreur nommée.

---

<!-- _class: intercalaire -->
<!-- header: "Module 7 · 03 - Sessions et cookies" -->
<!-- _header: "" -->

# 03 - Sessions et cookies

## Un état côté serveur, un identifiant opaque

- Le cycle de vie d'une session
- Un identifiant, et rien d'autre
- Trois attributs qui protègent
- Fixation, rotation, CSRF

Exercices 6 et 7.

---

## Le cycle de vie d'une session

![h:220](assets/svg/sequence-session.svg)

- HTTP ne garde aucune mémoire : l'état est créé à la connexion et vit côté serveur.
- Le cookie ne transporte qu'un identifiant ; la table des sessions porte l'utilisateur et l'expiration.
- La déconnexion détruit la ligne côté serveur, pas seulement le cookie du client.

---

## Ce que le cookie porte

```http
set-cookie: session_id=<identifiant>; Path=/; Max-Age=1800; HttpOnly; Secure; SameSite=strict
```

- Un identifiant tiré par `secrets.token_urlsafe`, sans rien qui se lise.
- Trente minutes décidées par le serveur : le client ne choisit pas sa durée.
- Aucune donnée d'utilisateur dedans : un cookie se lit dans le navigateur.

---

## Trois attributs, trois protections

| Attribut | Ce qu'il ferme | Ce qu'il laisse ouvert |
| --- | --- | --- |
| HttpOnly | la lecture du cookie par un script de la page | le vol du cookie sur le poste |
| Secure | l'envoi du cookie en clair | l'usage du cookie par un autre site |
| SameSite | l'envoi depuis une requête d'un autre site | une faille sur le site qui héberge l'application |

- Une session donnée à l'avance devient un accès : l'identifiant change à chaque connexion.
- Sans navigateur, il n'y a pas de cookie : une API qui lit un en-tête d'autorisation n'emploie aucun des trois.

---

<!-- _class: exercise -->

## Exercices du chapitre 03

Énoncés et corrigés : [exercices 6 et 7](https://github.com/DiginamicAcademy/cours-securite-logicielle-python/blob/main/03-sessions-cookies.md#03-exercices).

- 6\. La route qui pose un cookie de trente minutes avec les trois attributs, l'en-tête recopié tel qu'il sort, puis le retrait de `Secure` expliqué.
- 7\. Le défaut de la route telle qu'écrite d'abord, l'identifiant qui change à chaque connexion, la déconnexion qui détruit la session, puis les deux tests dont l'un échoue avant le correctif.

---

<!-- _class: intercalaire -->
<!-- header: "Module 7 · 04 - Jetons JWT : émettre, transmettre, valider" -->
<!-- _header: "" -->

# 04 - Jetons JWT : émettre, transmettre, valider

## Signé n'est pas chiffré

- Trois segments, une signature
- Les claims qui portent une décision
- Valider en imposant l'algorithme
- Durée de vie et révocation

Exercices 8 à 10.

---

## Anatomie d'un jeton

![h:220](assets/svg/anatomie-jwt.svg)

- En-tête, charge utile, signature : deux blocs encodés, puis une signature sur ces deux blocs.
- La charge utile se lit sans clé, et ce n'est pas une fuite : elle est signée, pas chiffrée.
- Un octet changé dans l'un des deux blocs, et la vérification échoue.

---

## Les claims qui portent une décision

| Claim | Ce qu'il porte | Ce qu'il décide |
| --- | --- | --- |
| `iss` | qui a émis le jeton | si l'émetteur est celui qu'on attend |
| `sub` | pour qui il a été émis | quelle identité, et rien de plus |
| `aud` | à quelle cible il s'adresse | s'il concerne cette API |
| `exp` | jusqu'à quand il vaut | le refus d'un jeton périmé |
| `iat` | depuis quand il vaut | la fraîcheur, et l'âge de la session |
| `jti` | lequel, parmi d'autres | la révocation d'un seul jeton |

Un claim de confort reste dehors : ce qui ne décide rien n'a pas à voyager.

---

## Émettre et valider

```python
import jwt


def valider(jeton: str, cle_publique: str) -> dict[str, Any]:
    """Rend la charge utile, ou lève une erreur PyJWT."""
    return jwt.decode(
        jeton,
        cle_publique,
        algorithms=["RS256"],
        audience=AUDIENCE,
        issuer=EMETTEUR,
        options={"require": ["exp", "iat", "iss", "sub", "aud"]},
    )
```

- La liste d'algorithmes s'écrit ici, jamais lue dans l'en-tête du jeton reçu.
- La clé se choisit par usage : la privée signe, la publique vérifie.

---

## Durée de vie, renouvellement, révocation

![h:220](assets/svg/cycle-de-vie-jeton.svg)

- Un accès court, un rafraîchissement à part, et un renouvellement qui se révoque.
- Révoquer par liste, par version de compte ou par `jti` : trois coûts, trois délais.
- Un jeton sans état ne se reprend pas : ce qui se révoque est une décision, gardée quelque part.

---

<!-- _class: exercise -->

## Exercices du chapitre 04

Énoncés et corrigés : [exercices 8 à 10](https://github.com/DiginamicAcademy/cours-securite-logicielle-python/blob/main/04-jwt.md#04-exercices).

- 8\. Une paire de clés générée hors du dépôt et vérifiée comme ignorée, un jeton pour un compte, puis la validation complétée et les mesures d'écart.
- 9\. Trois jetons fabriqués à la main, l'exception et le message de chacun, et la réponse que l'application rend à son client.
- 10\. Le test de l'émetteur écrit avant le correctif, la ligne d'échec relevée, puis le paramètre ajouté et les deux campagnes comparées.

---

<!-- _class: intercalaire -->
<!-- header: "Module 7 · 05 - Autorisation et contrôle d'accès côté serveur" -->
<!-- _header: "" -->

# 05 - Autorisation et contrôle d'accès côté serveur

## La décision d'accès se prend côté serveur

- Rôle, permission, propriétaire
- Une dépendance qui refuse par défaut
- Le contrôle au niveau objet
- La matrice, puis ses tests

Exercices 11 à 13.

---

## Rôle, permission, propriétaire

- Un rôle réunit des permissions ; une permission nomme un geste sur une famille d'objets.
- Le propriétaire n'est pas un rôle : c'est une relation entre l'appelant et la ligne.
- Une règle métier ne s'exprime ni par le rôle ni par l'attribut : elle s'écrit et se teste à part.
- Refuser par défaut : une route oubliée reste fermée.

---

## La matrice de droits

![h:220](assets/svg/matrice-droits.svg)

- Quatre routes, trois situations, douze cases, chacune portant le code attendu.
- Les colonnes sont des situations, pas des rôles : un rôle qui change selon le propriétaire occupe deux colonnes.
- Une matrice sans conditions initiales ne se lit pas, et le nombre de tests doit égaler le nombre de cases.

---

## Une dépendance qui refuse par défaut

```python
def require_role(*noms: str) -> Callable[..., Awaitable[Utilisateur]]:
    """Fabrique une dépendance qui n'ouvre l'accès qu'aux rôles nommés."""

    async def verificateur(
        utilisateur: Utilisateur = Depends(get_current_user),
    ) -> Utilisateur:
        if utilisateur.role not in noms:
            raise ErreurAPI(403, "acces_refuse", "Rôle requis : " + ", ".join(noms))
        return utilisateur

    return verificateur
```

- La condition s'écrit `not in` : une liste vide n'autorise personne.
- La route déclare ce qu'elle attend, et ne compare plus aucun rôle.

---

## 401, 403, 404

| Code | Situation | Ce qu'il apprend à celui qui essaie |
| --- | --- | --- |
| 401 | aucun jeton, jeton invalide ou expiré | qu'il n'est pas identifié, et rien de plus |
| 403 | identifié, rôle insuffisant | que son compte est valide et que la route existe |
| 404 | ressource absente, ou pas la sienne | rien sur l'existence de la ressource |
| 409 | la règle métier refuse maintenant | que l'objet existe et que l'action est fermée |

- La ressource d'autrui rend un 404, jamais un 403 : le 403 en ferait un annuaire.
- Le filtre se met dans la requête : posé après lecture, il laisse fuir le total des lignes qu'on ne voit pas.

---

<!-- _class: exercise -->

## Exercices du chapitre 05

Énoncés et corrigés : [exercices 11 à 13](https://github.com/DiginamicAcademy/cours-securite-logicielle-python/blob/main/05-autorisation.md#05-exercices).

- 11\. La ligne de dépendance de trois routes, le code rendu à un membre sur la création de salle, et la route qu'un rôle seul ne protège pas.
- 12\. La route réécrite pour qu'un membre n'obtienne jamais la réservation d'un autre, le code rendu, et ce que la forme évite.
- 13\. Le test paramétré des douze cases, le compte que le rapport doit sélectionner, et ce qu'une case sans test laisse à la relecture.

---

## Ce que vous savez de l'authentification

- Trois verbes distincts, et un point de contrôle unique où le refus se décide.
- Un mot de passe se transforme, se compare, et ne se relit jamais.
- Une session tient son état côté serveur ; un jeton le porte, signé et vérifiable.
- Une autorisation se prend sur l'objet, dans la requête, et se prouve case par case.

---

<!-- _class: intercalaire -->
<!-- header: "Module 7 · 06 - OAuth2 : déléguer sans partager le mot de passe" -->
<!-- _header: "" -->

# 06 - OAuth2 : déléguer sans partager le mot de passe

## Déléguer une autorisation, pas une identité

- Quatre rôles, et ce qui circule
- Le flux par code avec PKCE
- Le flux client credentials
- Portées, et ce qu'OAuth2 ne dit pas

Exercice 14.

---

## Quatre rôles, ce qui circule

| Rôle | Ce qu'il fait | Ce qu'il ne voit jamais |
| --- | --- | --- |
| Propriétaire de la ressource | consent à l'accès | le jeton d'accès |
| Client | demande l'autorisation, échange le code | le mot de passe |
| Serveur d'autorisation | authentifie, délivre les jetons | la ressource protégée |
| Serveur de ressource | rend la donnée sur un jeton valide | les identifiants du propriétaire |

Ce qui circule entre eux est un code, puis un jeton : jamais le mot de passe.

---

## Le flux par code et PKCE

![h:220](assets/svg/sequence-code-pkce.svg)

- Un code intermédiaire plutôt qu'un jeton dans l'URL, échangé par un appel direct.
- `state` contre la requête forgée, `code_challenge` contre l'interception du code.
- `code_verifier` ne traverse jamais le navigateur, et c'est ce qui compte.
- Le client sans navigateur n'emploie ni code ni défi : il s'authentifie lui-même.

---

<!-- _class: exercise -->

## Exercice du chapitre 06

Énoncé et corrigé : [exercice 14](https://github.com/DiginamicAcademy/cours-securite-logicielle-python/blob/main/06-oauth2.md#06-exercices).

- 14\. Sept paramètres replacés sur la séquence avec l'attaque que chacun empêche, celui qui ne traverse jamais le navigateur, le client sans navigateur, et ce que le jeton obtenu ne prouve pas.

---

<!-- _class: intercalaire -->
<!-- header: "Module 7 · 07 - OpenID Connect : lire les notions et un jeu de jetons" -->
<!-- _header: "" -->

# 07 - OpenID Connect : lire les notions et un jeu de jetons

## Lire un jeu de jetons plutôt que le croire

- Une couche d'identité sur OAuth2
- Le document de découverte
- Trois jetons dans un jeu fourni
- Valider un jeton d'identité

Exercices 15 et 16.

---

## Trois jetons, trois usages

![h:220](assets/svg/trois-jetons.svg)

- Le jeton d'identité dit ce que le fournisseur affirme de la personne, et s'adresse au client.
- Le jeton d'accès dit ce que l'API accepte, et se présente au serveur de ressource.
- Le jeton de rafraîchissement est opaque : il ne quitte jamais le serveur qui le détient.
- Aucun des trois ne se lit à l'aveugle : chacun a son destinataire et son contrôle.

---

## Valider un jeton d'identité

```python
jwt.decode(
    jeton_identite,
    cle_publique,
    algorithms=["RS256"],
    audience="api-reservation-labo",
    issuer="https://fournisseur.exemple.test",
    options={"require": ["iss", "sub", "aud", "exp", "iat"]},
)
```

- La clé publique se lit dans le document de découverte, choisie par le `kid`.
- Quatre vérifications dans l'ordre : signature, émetteur, audience, expiration.
- Ce qu'on ne peut pas vérifier sans le fournisseur se dit, il ne se tait pas.

---

## `sub` comme clé stable

- `sub` est stable chez le fournisseur ; l'email change, et se recycle.
- Un compte local se rattache par `sub`, jamais par l'email recopié.
- Les claims ne se recopient pas dans le modèle : on garde la clé, pas la fiche.

---

<!-- _class: exercise -->

## Exercices du chapitre 07

Énoncés et corrigés : [exercices 15 et 16](https://github.com/DiginamicAcademy/cours-securite-logicielle-python/blob/main/07-oidc.md#07-exercices).

- 15\. Trois objets nommés et destinés, celui qui ne se présente jamais à l'API, l'usage du jeton opaque, et ce que le jeton d'accès ne porte pas.
- 16\. L'appel de validation qui impose l'algorithme, l'audience et l'émetteur, l'exception de chacun des deux jetons, et la réponse faite à une personne dont le jeton a expiré.

---

<!-- _class: intercalaire -->
<!-- header: "Module 7 · 08 - Chiffrement et protection des données" -->
<!-- _header: "" -->

# 08 - Chiffrement et protection des données

## Trois propriétés, deux familles de clés

- Trois propriétés à ne pas confondre
- Symétrique, asymétrique, et l'usage
- Chiffrement authentifié et nonce
- Générer, stocker, faire tourner

Exercices 17 et 18.

---

## Trois propriétés à ne pas confondre

| Propriété | La question qu'elle tranche | Ce qui la porte |
| --- | --- | --- |
| Confidentialité | qui peut lire | le chiffrement |
| Intégrité | qui peut modifier sans qu'on le voie | l'étiquette d'un mode authentifié |
| Authenticité | qui a écrit | la signature, ou l'étiquette calculée avec la clé |

- TLS ferme le transit et s'arrête à la porte du serveur : la base, la sauvegarde et l'export restent en clair.
- Une chaîne illisible n'est pas une chaîne protégée, et personne ne vérifie ce qui a l'air de marcher.

---

## Symétrique et asymétrique

![h:220](assets/svg/cle-partagee-cle-paire.svg)

- Une clé partagée suffit quand le partage est clos : le même secret des deux côtés.
- Une paire sert à deux choses qu'on confond : signer, et échanger une clé.
- L'asymétrie ne remplace pas tout : elle est lente, et sert à l'échange ou à la signature.

---

## Chiffrer avec un mode authentifié

```python
TAILLE_NONCE = 12


def chiffrer(cle: bytes, clair: str) -> bytes:
    """Rend le nonce suivi du chiffre, en une seule valeur stockable."""
    nonce = os.urandom(TAILLE_NONCE)
    return nonce + AESGCM(cle).encrypt(nonce, clair.encode("utf-8"), None)


def dechiffrer(cle: bytes, enveloppe: bytes) -> str:
    """Rend le clair, ou lève InvalidTag si la clé ou l'enveloppe ont bougé."""
    nonce, chiffre = enveloppe[:TAILLE_NONCE], enveloppe[TAILLE_NONCE:]
    return AESGCM(cle).decrypt(nonce, chiffre, None).decode("utf-8")
```

- L'enveloppe range le nonce puis le chiffre : 45 octets pour 17 de donnée, dont 16 d'étiquette.
- Une autre clé et un octet modifié lèvent la même `InvalidTag` ; le nonce se tire à chaque écriture.

---

## Clés : générer, stocker, faire tourner

- Une clé se génère sur la machine, se range hors du dépôt, et n'entre dans aucun fichier suivi.
- Faire tourner, c'est accepter l'ancienne et la neuve, puis retirer l'ancienne : dans cet ordre.
- Ce qui a été chiffré avec l'ancienne se déchiffre encore : la rotation se prépare avant, pas après.

---

<!-- _class: exercise -->

## Exercices du chapitre 08

Énoncés et corrigés : [exercices 17 et 18](https://github.com/DiginamicAcademy/cours-securite-logicielle-python/blob/main/08-chiffrement-donnees.md#08-exercices).

- 17\. La paire `chiffrer` et `dechiffrer`, la taille de l'enveloppe d'un numéro de 17 caractères décomposée, et le test qui refuse une autre clé.
- 18\. Un octet changé dans les deux chiffrés, ce que chacun rend au déchiffrement, et ce que l'application fait de l'exception.

---

<!-- _class: intercalaire -->
<!-- header: "Module 7 · 09 - Secrets, clés et configuration sensible" -->
<!-- _header: "" -->

# 09 - Secrets, clés et configuration sensible

## Ce qui vit hors du dépôt

- Configuration, donnée sensible, secret
- Charger par environnement
- Ce qu'un coffre apporte
- Une fuite dans Git

Exercices 19 et 20.

---

## Trois niveaux de secret

![h:220](assets/svg/trois-niveaux-secrets.svg)

- La configuration se publie, la donnée sensible se protège, le secret ne sort pas.
- Un fichier d'environnement protège d'un dépôt public, pas d'un poste compromis ni d'une image livrée avec lui.
- Un coffre apporte trois choses qu'un fichier ne donne pas : un accès nominatif, une trace, une révocation.

---

## Charger et valider au démarrage

```python
class Reglages(BaseSettings):
    """Réglages lus dans l'environnement, validés une fois au démarrage."""

    model_config = SettingsConfigDict(env_file=".env", extra="forbid")

    duree_jeton_minutes: int = 30
    cle_signature: SecretStr = Field(min_length=32)
    cle_chiffrement: SecretStr = Field(min_length=32)
```

- Une clé absente arrête le démarrage, avant l'ouverture du port d'écoute.
- `extra="forbid"` refuse une faute de frappe au lieu de l'ignorer en silence.
- Un `try` qui retombe sur une clé par défaut signe avec une valeur écrite dans le code.

---

## Une clé dans Git est une clé compromise

- Un secret versionné est compromis dès le premier push : il vit dans l'histoire, les clones et les caches.
- Supprimer le commit ne le retire pas : il se révoque, puis on en produit un autre.
- `.env.example` documente les noms sans rendre l'application démarrable, et c'est voulu.
- Le fichier d'exclusion se pose avant le premier commit, jamais après.

---

<!-- _class: exercise -->

## Exercices du chapitre 09

Énoncés et corrigés : [exercices 19 et 20](https://github.com/DiginamicAcademy/cours-securite-logicielle-python/blob/main/09-secrets.md#09-exercices).

- 19\. Quatre variables rangées en trois catégories, un `.env.example` qui documente sans démarrer, les deux gestes contre le retour du fichier, et ce que son retrait ne répare pas.
- 20\. Une clé de remplacement produite hors du dépôt, la vérification qui accepte l'ancienne et la neuve, la condition de fin de rotation, et le cas d'une clé qui a fuité.

---

<!-- _class: intercalaire -->
<!-- header: "Module 7 · 10 - Minimisation, conservation et droits des personnes" -->
<!-- _header: "" -->

# 10 - Minimisation, conservation et droits des personnes

## Ce qu'on garde, et ce qu'on efface

- Finalité et minimisation
- Donnée personnelle, pseudonymisation
- Durée de conservation et purge
- Les droits des personnes, côté technique

Exercices 21 et 22.

---

## Le cycle de vie d'une donnée

![h:220](assets/svg/cycle-de-vie-donnee.svg)

- Collecte, usage, conservation, purge : quatre moments, et une règle pour chacun.
- Un champ sans finalité identifiée se retire du modèle, pas seulement du formulaire.
- Une donnée survit à sa suppression dans les sauvegardes, les journaux et les exports.

---

## Ce qui n'entre jamais dans un journal

| Ce qui entre | Ce qui n'entre jamais | Pourquoi |
| --- | --- | --- |
| le code de refus, l'horodatage, la route | le mot de passe, le jeton | le journal part vers des systèmes moins protégés que la base |
| l'identifiant du compte | la valeur saisie | une valeur recopiée devient un secret publié |
| un identifiant de requête | le contenu du corps | un journal se conserve, s'agrège et s'exporte |

- Le journal est plus exposé que la base, et le code interne y reste précis quand la réponse au client reste muette.
- Pseudonymiser n'est pas anonymiser : une table de correspondance suffit à revenir.

---

<!-- _class: exercise -->

## Exercices du chapitre 10

Énoncés et corrigés : [exercices 21 et 22](https://github.com/DiginamicAcademy/cours-securite-logicielle-python/blob/main/10-protection-donnees.md#10-exercices).

- 21\. Le champ `telephone` retiré du modèle et du schéma d'entrée, la purge de la règle de conservation avec son compte de lignes, et ce qu'elle ne supprime pas.
- 22\. Deux lignes de journal nettoyées par un filtre, le test qui empêche le défaut de revenir, et la fiche de la ressource en quatre colonnes.

---

## Ce que vous savez de la protection des données

- Ce qu'on garde se justifie par une finalité, et se date.
- Une durée de conservation s'applique par une purge, pas par une intention.
- Ce qui sort du modèle revient par les journaux, les sauvegardes et les exports.
- Les droits d'accès, de rectification et d'effacement se servent par des routes, avec ce qu'elles ne peuvent pas effacer.

---

<!-- _class: exercise -->
<!-- header: "Module 7 - Sécurité logicielle avec Python" -->

## Le TP-05, un registre de durcissement

- Point de départ : le socle corrigé des faiblesses du module précédent, six routes au contrat inchangé, plus deux routes de droits à écrire.
- Six chantiers : mots de passe, jeton et session écartée, autorisation, données sensibles, jeu d'identité, non-régression.
- Livrable : le dépôt, un registre à six colonnes, le schéma de protection des données, une note de synthèse.
- Aucune ligne du registre sans preuve : une colonne de vérification vide ne compte pas.
- Énoncé : [TP-05, durcir une application Python](https://github.com/DiginamicAcademy/cours-securite-logicielle-python/blob/main/11-TP-05-durcissement.md)

---

<!-- _class: lead -->
<!-- _header: "" -->

# Ce qu'on emporte

- Un identifiant se transforme, ne se relit pas, et son coût se mesure.
- Une session tient l'état côté serveur ; un jeton le porte, signé, avec une expiration et une révocation décidées.
- Une autorisation se prend sur l'objet, dans la requête, et se prouve case par case.
- Une clé vit hors du dépôt et se fait tourner en deux temps ; un secret publié se révoque, il ne se supprime pas.
- Une donnée sans finalité ne se collecte pas, et ce qu'on garde se date puis se purge.
