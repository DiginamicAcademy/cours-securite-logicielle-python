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
  section tr, section td { background-color: transparent !important; }
  section th { background-color: #272133 !important; font-weight: bolder; }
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

## Ce que le socle garantit, ce qu'il ne garantit pas

| Le mécanisme en place | Ce qui manque encore |
| --- | --- |
| le mot de passe est empreint, jamais rangé en clair | un seul secret signe et vérifie, et il vit dans le code de départ |
| la connexion ne distingue plus un compte inconnu d'un mot de passe faux | le jeton ne porte ni expiration courte ni identifiant, donc rien ne le révoque |
| les tentatives sont bornées dans une fenêtre glissante | le compteur vit dans la mémoire du processus, et meurt au redémarrage |
| le jeton est vérifié avec un algorithme imposé | `demandeur` reste une chaîne libre, choisie par l'appelant |

- Une route ajoutée sans la dépendance est ouverte, et rien dans le code ne le signale.
- Un `403` sur une preuve absente confond "je ne sais pas qui vous êtes" et "vous n'avez pas le droit".
- La preuve se vérifie une fois, à la connexion ; la décision se reprend à chaque appel, sur une ressource qui a pu changer.

---

## Ce qui se relaie, ce qui ne se remplace pas

- Un code TOTP se relaie : un site d'imitation le demande, la personne le lit sur son téléphone et le recopie.
- Sa force n'est pas là : une durée de vie de quelques dizaines de secondes et un usage unique.
- Une clé matérielle liée au domaine se calcule pour l'origine visitée, donc elle ne se relaie pas. C'est WebAuthn, hors périmètre du cours.
- Une clé d'API n'est pas un facteur d'humain : elle prouve qu'un programme autorisé parle, pas qui s'en sert.
- Une donnée biométrique ne se remplace pas : elle reste sur l'appareil, et rend un verdict, jamais une valeur.
- Deux facteurs se vérifient dans l'ordre, le mot de passe puis le code, et le refus reste identique quel que soit le facteur fautif.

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

## Un seul point de contrôle : la dépendance

```python
scheme = HTTPBearer(auto_error=False)
identifiants: HTTPAuthorizationCredentials | None = Depends(scheme)
```

- Intergiciel : il voit la requête brute, pas la route qui va la traiter, donc il lui faut une liste de chemins à exclure.
- Décorateur maison : il court-circuite l'injection de dépendances, et la documentation ne déclare plus le schéma d'authentification.
- Dépendance déclarée par la route : elle reçoit ce que la route reçoit, apparaît dans la documentation générée, et se teste comme une fonction.
- Sans `auto_error=False`, une requête sans en-tête rend `401 {"detail":"Not authenticated"}` : une seconde enveloppe, en anglais.
- Avec, la dépendance décide : `jeton_absent`, `jeton_invalide`, puis `200 {"demandeur":"Camille"}`, dans la même enveloppe.
- Le contrôle rend le nom du porteur, pas l'objet complet : le jour où la table change de forme, le contrôle ne change pas.

---

## La route oubliée reste ouverte

- Une dépendance déclarée route par route laisse ouverte toute route ajoutée sans elle.
- Une garde posée au niveau de l'application ferme ce trou ; une route publique vit alors dans une sous-application montée à côté.
- Le piège mesuré : une exception applicative levée par cette garde ne passe pas par le gestionnaire des routes, et le client reçoit `500 Internal Server Error`.
- Le test d'inventaire énumère les routes et nomme celles qui n'appellent pas le contrôle : `routes ouvertes : ['/salles']`.
- Il ne voit que les routes déclarées à FastAPI : un point d'entrée écrit à la main lui échappe.
- La liste des routes publiques se relit à chaque revue ; trois entrées se vérifient, trente ne se vérifient plus.

---

## Journaliser un refus sans écrire le secret

| À écrire | Jamais | Pourquoi |
| --- | --- | --- |
| l'instant, avec son décalage | le mot de passe reçu | le journal est copié, agrégé, exporté |
| l'identifiant présenté, avec une durée | le jeton et l'en-tête `Authorization` | la valeur vaut un accès |
| l'adresse d'origine, même durée | l'empreinte et son sel | elles se cassent hors ligne |
| un code interne court et stable | le corps de la requête entier | il contient les trois précédents |

- Un objet par ligne, en JSON : une phrase concaténée ne se compte qu'avec une expression régulière fragile.
- L'instant s'écrit avec son décalage, ou en UTC de bout en bout, jamais dans les deux formes dans le même journal.
- Un refus d'identifiants est un avertissement, une erreur interne sur la route est une alerte ; tout au même niveau, c'est n'avoir aucun niveau.
- Un jeton dans l'adresse atterrit dans le journal d'accès du serveur, celui du mandataire et celui du répartiteur.
- Le contrôle est un test qui sérialise une ligne et vérifie qu'aucun champ interdit n'y figure.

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

## L'identifiant inconnu se vérifie aussi

| Route | Compte connu | Compte inconnu |
| --- | --- | --- |
| sans précaution | 234 ms | 0 ms |
| avec parité | 237 ms | 245 ms |

- L'écart est un oracle : il dit quelles adresses ont un compte, donc il énumère.
- Le remède est une empreinte factice, calculée une fois au chargement du module, contre laquelle on vérifie quand le compte n'existe pas.
- Une empreinte absente ou nulle passe par la même branche : sans garde, `bcrypt` lève `ValueError - Invalid salt`, et l'erreur serveur remplace le refus.
- `if mot_de_passe == utilisateur.mot_de_passe` ne marche que parce que le clair est encore en base.
- `if verify_password(...): return utilisateur` sans `return None` derrière : un mot de passe faux rend tout de même le compte.
- Un refus par défaut se lit dans le code ; s'il n'y a qu'un chemin nominal, la fonction a un trou.

---

## Une politique qui refuse les compromis

- Une longueur minimale, sans règles de composition : les majuscules imposées produisent des variantes prévisibles.
- Une liste de mots de passe compromis, refusée à la création comme au changement.
- Pas de rotation imposée : elle pousse à écrire le mot de passe sur un papier.
- L'identifiant inconnu se vérifie quand même, sur une empreinte factice, pour que la durée ne dise rien.
- Une empreinte d'un format ancien se réécrit à la connexion réussie, jamais sur un échec.

---

## Migrer un stockage existant

| Ce qui est en base | Ce qu'on fait | Ce que cela donne |
| --- | --- | --- |
| le clair | hacher tout de suite | migration totale, sur une fuite déjà survenue |
| un `sha256` nu | rehacher à la connexion réussie | migration étalée sur les connexions réelles |
| un `bcrypt` d'un autre coût | rien | la vérification lit le coût dans l'empreinte |

- Le rehachage se fait au seul instant où le clair est disponible : pendant la connexion, juste après une vérification réussie.
- `type_empreinte` nomme le format stocké : `$2a$`, `$2b$`, `$2y$`, ou 64 caractères hexadécimaux.
- Un format qu'aucun vérificateur ne reconnaît lève `EmpreinteInconnue`, il ne rend pas faux.
- Le condensat se compare par `hmac.compare_digest`, qui ne s'arrête pas au premier octet différent.
- Faute irréversible : appliquer `bcrypt` à une empreinte, la chaîne devient `bcrypt(sha256(clair))` pour toujours.
- La migration se déclare finie sur un compteur de lignes encore au format ancien, pas sur une impression.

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

## Un identifiant qui ne se devine pas

| Ce que le cookie porterait | Ce que cela coûte |
| --- | --- |
| `utilisateur=3` | la valeur passe à 4, et l'on devient quelqu'un d'autre |
| `role=admin` | le rôle n'est plus vérifié, il est affirmé par le client |
| une charge utile en base64 | base64 est un encodage, pas un chiffrement |
| l'identifiant de session | rien, à une condition : qu'il soit imprévisible |

- `secrets.token_urlsafe(32)` rend 43 caractères, tirés du générateur du système.
- `random` produit une suite reproductible à partir de sa graine, et un compteur s'essaie 1, 2, 3.
- `uuid4` convient par sa source d'aléa ; `secrets` reste préférable parce qu'il annonce son usage.
- Un cookie signé corrige la modification, pas la lecture : un rôle dedans reste lisible, et il vieillit.
- L'identifiant est opaque : ni compte, ni date, ni numéro de série. Un identifiant lisible transforme une fuite de journal en fuite de comptes.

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

## Fixation de session : quatre temps

1. L'attaquant obtient un identifiant que le serveur accepte, sans être authentifié : il visite le site, ou il écrit un cookie depuis un sous-domaine voisin.
2. La victime le reçoit, par ce cookie planté ou par un lien qui le porte.
3. Elle se connecte, et le serveur garde l'identifiant présenté au lieu d'en créer un autre.
4. L'attaquant présente le même identifiant : il est dans une session authentifiée sans avoir connu le mot de passe.

- La correction est dans la route de connexion : l'ancienne ligne se supprime, puis une session neuve s'ouvre.
- Une rotation qui laisse l'ancien identifiant valable ne corrige rien : l'attaquant garde son entrée, il en a une seconde à côté.
- Deux connexions successives portent deux `Set-Cookie` différents ; la version qui réutilise échoue sur ce test.
- Un test de rotation qu'on n'a jamais vu rouge passe aussi quand la route ne fait rien.
- La déconnexion supprime la ligne : un cookie recopié avant ne désigne plus rien, et l'effacement côté client n'est qu'une politesse.

---

## CSRF, et ce que SameSite ne couvre pas

| Preuve d'identité | Ajoutée automatiquement | CSRF concerne |
| --- | --- | --- |
| cookie de session | oui, par le navigateur | oui, et les moyens ci-dessous s'appliquent |
| jeton dans un en-tête `Authorization` | non, c'est le code client qui l'écrit | non : aucune preuve ambiante à forger |

- Aucune faille de l'application : le navigateur joint les cookies du site à toute requête, quelle que soit la page d'où elle vient.
- La page hostile n'a pas besoin de lire le cookie, elle a besoin qu'il parte à sa place.
- `SameSite` compare des sites, pas des origines : un sous-domaine ou une autre application du domaine est du même site.
- En `Lax`, une navigation de niveau supérieur passe : une route qui change l'état sur un `GET` reste atteignable par un lien.
- Il dépend du client : un client ancien, un programme, un outil de test ne l'appliquent pas.
- Trois règles : aucune route ne change l'état sur un `GET`, puis le contrôle de l'en-tête `Origin`, puis un jeton anti-CSRF rangé dans la session.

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

## RS256 ou HS256

|  | `RS256` | `HS256` |
| --- | --- | --- |
| Qui signe | la clé privée d'une paire | une clé partagée |
| Qui vérifie | la clé publique, distribuable | la même clé partagée |
| Ce qu'un vol de la clé de vérification permet | vérifier, rien de plus | signer, donc émettre |
| Quand le choisir | un émetteur, plusieurs vérificateurs | un seul processus qui émet et vérifie |

- PyJWT refuse de décoder sans la liste : `It is required that you pass in a value for the "algorithms" argument when calling decode()`.
- La liste s'écrit une fois, en constante du module ; déduite du jeton reçu, elle laisse le client choisir la règle qui le vérifie.
- La paire se génère en local, une fois, et son dossier entre dans le fichier d'exclusion avant la première signature, pas après.

---

## Deux erreurs qui acceptent un jeton fabriqué

- L'algorithme déduit du jeton : l'en-tête est écrit par qui fabrique le jeton, donc par une donnée non fiable.
- La clé confondue : un vérificateur qui tend sa clé publique à un algorithme à clé partagée accepte une signature que peut produire quiconque détient cette clé publique.
- Les deux se ferment par la même ligne, écrite une fois pour toutes : `ALGO = "RS256"`, puis `jwt.decode(jeton, CLE_PUBLIQUE, algorithms=[ALGO])`.
- `jwt.get_unverified_header(jeton)` sert au diagnostic, jamais à la décision.
- Sans `audience`, un jeton qui porte un `aud` est refusé : `InvalidAudienceError -> Invalid audience`.
- Sans `issuer`, le même jeton émis par `autre-service` est rendu avec ses claims et sans erreur : l'émetteur ne se vérifie pas de lui-même.

---

## Durée de vie, renouvellement, révocation

![h:220](assets/svg/cycle-de-vie-jeton.svg)

- Un accès court, un rafraîchissement à part, et un renouvellement qui se révoque.
- Révoquer par liste, par version de compte ou par `jti` : trois coûts, trois délais.
- Un jeton sans état ne se reprend pas : ce qui se révoque est une décision, gardée quelque part.

---

## Révoquer : trois endroits, trois coûts

| Moyen | Ce qu'on stocke | Ce que ça coûte |
| --- | --- | --- |
| liste des `jti` révoqués | le `jti` et son `exp` | une lecture par requête, bornée par la durée de vie |
| version par compte | un entier dans la ligne du compte | une lecture par requête, et un seul compte visé |
| liste des `jti` valides | chaque jeton émis | une écriture à chaque émission, c'est une session sous un autre nom |

- La liste des `jti` se purge sur `exp`, sinon elle conserve des données personnelles sans raison.
- Un accès vit quinze minutes ; le rafraîchissement porte une autre valeur d'`aud`, donc il ne passe pas la validation de l'accès.
- Le rafraîchissement se remplace à chaque usage : présenté deux fois, c'est une copie, et la famille entière se révoque.
- La version par compte est la moins coûteuse à écrire : l'incrémenter invalide d'un coup tous les jetons d'un compte.

---

## Où ranger le jeton côté client

| Emplacement | Survit au rechargement | Lisible par un script | Envoyé automatiquement |
| --- | --- | --- | --- |
| variable en mémoire | non | le temps de la page | non |
| cookie `HttpOnly` | oui | non | oui |
| stockage local | oui | oui | non |

- Le stockage local est le plus commode et le plus exposé : une injection de script dans la page suffit à le lire, et il survit à la fermeture.
- Le cookie `HttpOnly` retire ce risque et en crée un autre : il part avec chaque requête, et c'est `SameSite` qui borne ce que le navigateur envoie.
- C'est pourquoi un cookie d'authentification se règle avec ses trois attributs à la fois.
- Pour un script, deux règles : ne pas écrire le jeton dans un fichier, ne jamais le recopier dans un journal.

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

## RBAC, ABAC, et la règle métier

- RBAC, contrôle fondé sur les rôles : chaque compte porte un rôle, chaque route déclare les rôles acceptés, la décision est une comparaison d'ensembles.
- ABAC, contrôle fondé sur les attributs : la décision se calcule sur les attributs du compte, de la ressource et du contexte.
- Le RBAC atteint sa limite dès qu'une décision dépend de la ligne elle-même, et pas seulement du rôle.
- La règle métier n'appartient ni à l'un ni à l'autre : un membre annule sa réservation jusqu'à 24 heures avant le début.
- Elle mêle le propriétaire, l'heure et l'existence de la ligne : elle vit dans la route, et son refus sort en `409`.
- Le refus porte un code métier, `annulation_tardive`, dans l'enveloppe `{code, message}` : un `409` seul ne dit rien à un client.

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

## Filtrer la requête, pas la réponse

```text
filtre après lecture  : {"total": 3, "items": ["alice@exemple.test", "alice@exemple.test"]}
filtre dans la requête: {"total": 2, "items": ["alice@exemple.test", "alice@exemple.test"]}
```

- Même liste, et la fuite tient dans un entier : le compte des lignes qu'on n'a pas le droit de voir.
- La forme correcte ajoute la restriction au `select` : rien n'existe en mémoire qui n'ait le droit d'être rendu.
- Une ligne d'autrui rend `404` avec le corps d'une ligne inexistante ; un administrateur obtient `200` avec la ligne.
- Un filtre posé après lecture se défait à la première pagination, qui compte avant de filtrer.
- Le contrôle au niveau objet se réécrit en deux gestes : la condition passe dans la requête, puis le test qui échoue sans elle.

---

## Un bouton masqué n'est pas un contrôle

- Masquer un bouton retire une envie, pas un chemin : la route reste joignable par un client qui l'appelle.
- L'appel direct produit le même chemin, le même corps et le même en-tête que le bouton absent de l'écran.
- Un client écrit ce qu'il veut dans son en-tête, y compris un rôle qu'il n'a pas.
- Le rôle se lit sur le compte, en base, après vérification du jeton ; un rôle lu dans l'appel n'est pas un contrôle, c'est un champ de formulaire.
- Le serveur décide, l'interface suggère, et la matrice est la seule liste des décisions.
- Une case de la matrice sans test est une ligne de code que personne n'a jamais vue refuser.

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

## Le flux client credentials

```http
POST /token
Authorization: Basic <identifiant et secret du client>
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials&scope=reservations%3Alire
```

- La réponse ne porte aucun `sub` : le jeton dit ce que le service peut faire, rien de la personne.
- Aucun jeton de rafraîchissement : le client détient déjà de quoi en redemander un.
- Ni adresse de retour, ni `state`, ni code, ni `code_challenge` : il ne reste que l'identifiant et le secret du client.
- Le piège : s'en servir pour représenter une personne. Le journal ne nomme plus que le service, et le contrôle de propriété perd son sujet.
- Le secret du client est toute son identité : il vit dans l'environnement, se remplace en deux temps, et sa fuite se révoque.

---

## Deux flux qu'on n'écrit plus

- Le flux implicite rendait le jeton directement dans le fragment de l'adresse de retour : il traversait le navigateur, son historique et tous les journaux du trajet.
- Le flux mot de passe faisait collecter le mot de passe par l'application pour le présenter elle-même : il défait ce que le protocole existe pour obtenir.
- RFC 9700 demande de ne plus employer le premier, et interdit le second.
- La règle qui reste : sans personne à faire consentir, client credentials ; avec une personne, le flux par code avec PKCE.
- Un fournisseur qui annonce encore les deux dans son document de découverte se lit avec cette grille, pas avec sa documentation commerciale.

---

## Portées : ce qu'un jeton autorise

| Route | Portée exigée |
| --- | --- |
| `GET /salles` | `salles:lire` |
| `POST /salles` | `salles:ecrire` |
| `GET /salles/{id}/reservations` | `salles:lire` et `reservations:lire` |
| `DELETE /reservations/{id}` | `reservations:annuler` |

- La portée s'écrit en mots séparés par des espaces ; le client la demande, le serveur d'autorisation peut la réduire, et le jeton rendu porte ce qui a été accordé.
- Le client lit la portée du jeton rendu, jamais celle qu'il a envoyée.
- Une portée n'est pas un rôle : le serveur vérifie l'un puis l'autre, et refuse au premier défaut.
- Une portée large ne réduit pas la probabilité d'une fuite, elle en augmente le prix.

---

## Le porteur, et où il ne va pas

- `Authorization: Bearer <jeton>`, selon RFC 6750 : quiconque le détient peut s'en servir, et rien ne distingue le client légitime de celui qui a recopié la valeur.
- Jamais dans une adresse : le jeton finit dans le journal d'accès du serveur, celui du mandataire, l'historique du navigateur et l'en-tête `Referer`.
- Un seul transport acceptable : l'en-tête, sur une connexion TLS. Un jeton passé par une adresse se révoque, il ne se nettoie pas.
- L'ordre de vérification : émis par qui je crois, encore valide, destiné à moi, puis la portée exigée.
- Le contrôle d'audience passe avant celui de la portée : un jeton émis pour une autre API est authentique, valide et hors sujet.

---

## Ce qu'OAuth2 ne dit pas

- Un jeton d'accès ne porte aucune identité normalisée : il dit un droit, pas une personne.
- "Se connecter avec" un fournisseur est une opération OIDC, jamais OAuth2.
- OIDC reprend le même flux et livre un `id_token`, JWT signé, avec `iss`, `sub`, `aud` et `exp`.
- Le compte local reste la référence : on relie le `sub` reçu à une ligne, jamais l'adresse électronique.
- On garde le `sub`, l'émetteur et les dates ; le profil se redemande quand un écran en a besoin.
- Une révocation chez le fournisseur ne remonte pas : l'application l'apprend au premier jeton refusé.
- Trois mécanismes, trois situations : session pour un navigateur, jeton signé pour une API, délégation quand un tiers détient l'identité.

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

## Ce qu'OAuth laisse ouvert, ce qu'OIDC ajoute

| Ce qu'OAuth 2.0 fournit | Ce qu'OIDC ajoute |
| --- | --- |
| le flux par code, le code intermédiaire | le scope `openid`, qui déclenche tout le reste |
| le jeton d'accès et sa portée | le jeton d'identité, signé, destiné au client |
| le jeton de rafraîchissement | les claims normalisés, `sub`, `email`, `email_verified` |
| le point de terminaison de jeton | le document de découverte et la publication des clés |

- `openid` seul rend un jeton réduit à `iss`, `sub`, `aud`, `exp`, `iat` ; `profile` ajoute l'état civil, `email` l'adresse.
- Le jeton d'identité arrive avec la réponse et se lit à la connexion ; `userinfo` sert à relire un profil plus tard, quand un écran en a besoin.
- Le fournisseur est l'OpenID Provider, votre application la Relying Party, la personne l'End-User.
- Sans couche d'identité, la route maison qui rend un profil n'est qu'une réponse non signée : TLS protège le transport, pas l'origine du message.

---

## Le document de découverte

- `/.well-known/openid-configuration`, à la racine de l'émetteur : un document JSON stable, une vingtaine de clés.

| Clé | Ce qu'elle remplace dans le code |
| --- | --- |
| `authorization_endpoint` | l'adresse de redirection écrite à la main |
| `token_endpoint` | l'adresse d'échange du code contre des jetons |
| `userinfo_endpoint` | la route maison qui rendait un profil |
| `jwks_uri` | la clé publique recopiée dans un fichier de configuration |

- Il se lit au démarrage ou à intervalle long, jamais à chaque requête entrante.
- `issuer` se compare caractère par caractère, barre oblique finale comprise.
- Une comparaison de préfixe accepte une chaîne construite pour la tromper ; la comparaison porte sur la chaîne entière.
- Le document est public et n'importe qui peut en publier un : il est un index, pas une preuve.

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

## Cinq refus mesurés

| Ce qu'on présente | Exception | Message rendu |
| --- | --- | --- |
| l'audience d'une autre API | `InvalidAudienceError` | `Audience doesn't match` |
| un jeton expiré | `ExpiredSignatureError` | `Signature has expired` |
| une autre clé de signature | `InvalidSignatureError` | `Signature verification failed` |
| une liste qui ne contient pas `RS256` | `InvalidAlgorithmError` | `The specified alg value is not allowed` |
| un autre émetteur | `InvalidIssuerError` | `Invalid issuer` |

- La clé se choisit par le `kid` de l'en-tête, jamais par essai successif.
- Un jeton sans `exp` est accepté par défaut : `options={"require": [...]}` le refuse en `MissingRequiredClaimError`.
- `leeway` absorbe la dérive d'horloge entre le fournisseur et vous, une minute au plus.
- Un `kid` inconnu déclenche une relecture du JWKS, une seule fois, puis un refus.

---

## Ce que la validation n'établit pas

| Ce qu'elle établit | Ce qu'elle n'établit pas |
| --- | --- |
| le jeton vient de l'émetteur attendu | que la personne se soit authentifiée à cet instant |
| il est destiné à votre client | que son compte soit encore actif chez le fournisseur |
| il n'a pas été modifié en route | qu'il puisse encore être révoqué |
| il n'est pas périmé | que ses claims de profil soient à jour |

- Un claim absent se traite comme un écran dégradé, jamais comme une valeur de repli.
- Un jeton d'identité peut être chiffré en plus d'être signé : illisible n'est pas invalide, il y a une étape de déchiffrement.
- La validation se fait côté serveur ; un contrôle dans la page renseigne l'affichage et ne protège rien.
- Le jeton identifie, il n'autorise rien : les droits restent dans votre base, décidés par le chapitre 05.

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

## TLS ne protège pas la donnée au repos

| Ce que TLS couvre | Ce qu'il ne couvre pas |
| --- | --- |
| la lecture du trafic sur le réseau | la lecture du fichier de base |
| la modification pendant le transport | la modification en base |
| l'identité du serveur | la lecture d'une sauvegarde ou d'un export |

- Le trajet s'arrête à la porte du serveur : ce que l'application range est en clair.
- Un répartiteur qui termine TLS fait reprendre le trafic en clair à l'intérieur : le périmètre se déplace, il ne disparaît pas.
- La fuite la plus fréquente est dans le code, pas dans la base : une ligne de journal qui recopie le corps de la requête.
- Quatre endroits à regarder : la colonne, les copies et les répliques, les journaux et les messages d'erreur, les exports.
- La sauvegarde est le point faible ordinaire : on garde et on déplace ce qu'on protège le moins.

---

## Clés : générer, stocker, faire tourner

- Une clé se génère sur la machine, se range hors du dépôt, et n'entre dans aucun fichier suivi.
- Faire tourner, c'est accepter l'ancienne et la neuve, puis retirer l'ancienne : dans cet ordre.
- Ce qui a été chiffré avec l'ancienne se déchiffre encore : la rotation se prépare avant, pas après.

---

## Faire tourner une clé sans réécrire

- L'enveloppe range un octet de version avant le nonce : le trousseau traduit ce numéro en clé réelle au déchiffrement.
- Mesure sur trois lignes : `versions en base : [1, 1, 1]`, puis `[2, 2, 2]`, et les valeurs se relisent avant comme après.
- Trois gestes dans l'ordre : la nouvelle version rejoint le trousseau, les lignes se réécrivent au fil des écritures, l'ancienne sort.
- Deux versions suffisent : celle qui chiffre et celle qui déchiffre encore ; au-delà, c'est une clé oubliée.
- Une clé tirée au démarrage est une clé perdue au redéploiement : les valeurs de lundi ne se relisent plus mardi.
- Une clé ne vit ni dans le dépôt, ni dans la base qu'elle protège, ni dans le dossier de la sauvegarde.
- Une clé dérivée d'une phrase de passe passe par `scrypt` ou `Argon2id`, jamais par une fonction rapide.

---

## Hacher n'est pas chiffrer

|  | Hachage | Chiffrement |
| --- | --- | --- |
| Réversible | non | oui, avec la clé |
| Clé | aucune pour vérifier | indispensable |
| Usage | vérifier un mot de passe | restituer un numéro, une adresse |
| Erreur coûteuse | hacher un champ qu'on doit réafficher | chiffrer une colonne de mots de passe |

- Chiffrer une colonne de mots de passe fait dépendre tous les comptes d'une seule clé, et la clé se lit dans le code.
- Hacher avec le bon algorithme mais trop vite : l'appel est correct, la base reste lisible en pratique.
- Chercher dans une colonne chiffrée ne trouve rien : la même valeur chiffrée deux fois donne deux chiffrés différents.
- L'index aveugle est un HMAC de la valeur normalisée, avec une clé distincte : il révèle seulement quels enregistrements se ressemblent.
- Un mot de passe se hache ; le reste se chiffre, avec un mode authentifié et une clé rangée ailleurs.
- Une clé de 32 octets pour AES-256 : la taille de la clé se choisit avec l'algorithme, elle ne s'improvise pas.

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

## Un fichier d'environnement n'est pas un coffre

- Ce qu'il protège : la valeur ne figure ni dans le code ni dans l'historique, à une condition stricte, n'avoir jamais été indexée.
- Ce qu'il ne donne pas : il est en clair sur le disque, rien ne note qui l'a lu, rien n'expire, et le remplacer se fait machine par machine.
- Trois conditions le rendent tenable : non versionné, permissions fermées au propriétaire, aucune autre porte de sortie.
- Un `.env.example` documente des noms : une valeur de configuration avec son défaut, une ligne de secret vide.
- Il doit refuser de démarrer : `Value should have at least 32 items after validation, not 0`, avec `min_length=32` sur le champ.
- Un exemple qui démarre circule, et donne la même clé à toutes les personnes qui clonent.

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

## Ce qu'un coffre apporte

- L'accès nominatif et révocable : le coffre identifie l'appelant, et retirer un droit ferme l'accès sans courir après les copies.
- Le journal d'audit : chaque lecture est notée avec l'identité, le nom du secret et l'horodatage.
- La rotation centralisée : la valeur change une fois, au même endroit, et les consommateurs suivants la reçoivent.
- Le prix : un service à exploiter, une authentification à configurer, et un mode de panne de plus, puisque coffre indisponible veut dire application incapable de démarrer.
- Ce qu'un fichier donne se vérifie en trois lignes : `mode & 0o077`, refusé en `644`, accepté en `600`.
- Ce contrôle ferme la lecture par un autre compte du système, et laisse ouvertes l'audit et la rotation.

---

## Générer, faire tourner, révoquer

- `secrets.token_urlsafe(32)` rend 43 caractères, et chaque appel en rend une valeur différente.
- Une clé choisie par un humain se réemploie ; une clé dérivée du nom de l'application se devine ; une clé envoyée par messagerie se recopie.
- Une clé sans date est une clé que personne n'ose changer : la date se note à côté de la valeur, ou dans le coffre.
- Rotation en deux temps : le nouveau signe et les deux vérifient, puis l'ancienne sort.
- Mesures : `pendant la rotation, jeton signé avec l'ancienne : True`, puis `après retrait de l'ancienne : False`.
- La fin du premier temps se calcule : la durée de vie maximale d'un jeton, soit 30 minutes avec `duree_jeton_minutes` à 30.
- Une rotation qui n'enlève jamais l'ancienne clé n'est pas une rotation ; une clé compromise, elle, se révoque tout de suite.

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

## Le champ qui n'a pas de finalité

| Route | `telephone` au contrat |
| --- | --- |
| `POST /reservations` | oui |
| `GET /reservations/{id}` | non |
| `GET /salles` | non |

- Une route sur six collecte le champ, aucune ne le rend : la valeur entre en base et n'en ressort jamais.
- Il se purge, s'exporte, se corrige, s'efface et fuit avec les autres, sans servir aucune décision.
- L'inventaire se fait sur le contrat OpenAPI, produit par le code ; un regard, lui, finit toujours par trouver toutes les routes justifiées.
- Le retrait demande deux gestes : la colonne quitte le modèle, puis le champ quitte le schéma d'entrée.
- La colonne seule partie, l'envoi rend `200` et le champ disparaît en silence ; avec `extra="forbid"`, il rend `422`, `Extra inputs are not permitted`.
- La finalité s'écrit en une phrase qui nomme un usage : `effectif` sert à vérifier la capacité, `telephone` à rien.

---

## Pseudonymiser n'est pas anonymiser

- Une donnée personnelle se rattache à une personne identifiée ou identifiable, seule ou par recoupement avec d'autres.
- Pseudonymiser remplace l'identifiant direct par un jeton calculé avec une clé : un HMAC, tronqué ici à douze caractères.
- Le nom a disparu, les autres colonnes décrivent des réservations réelles : c'est par elles que le nom revient.
- Mesure sur six lignes : cinq combinaisons `(jour, salle)`, et quatre lignes seules dans leur classe, donc désignées sans ambiguïté.
- Anonymiser se mesure : on groupe les lignes publiables, et aucune classe ne tombe sous un seuil k.
- Deux réponses quand le seuil n'est pas atteint : ne pas publier la table, ou élargir les colonnes jusqu'à ce que chaque classe tienne.
- Une table pseudonymisée reste une donnée personnelle, et sa clé est un secret au sens du chapitre 09.

---

## Une durée, et ce qui la tient

- `supprime_le` masque la ligne : chaque requête doit porter le filtre, et une seule qui l'oublie la rend visible.
- Et la ligne reste dans la base : la donnée n'est pas supprimée, elle est masquée.
- La purge supprime pour de bon, sur une date limite calculée depuis `DUREE_JOURS = 730`.
- Mesure au 10 décembre 2026 : `base avant : 6 lignes`, `lignes purgees : 3`, `base apres : 3 lignes`.
- La fonction rend le compte, et une seconde exécution doit rendre `0` : c'est la preuve que la requête est juste.
- Une purge écrite et jamais appelée ne protège rien : elle se branche sur une tâche planifiée, et son compte part au journal.
- Elle ne supprime que la base : sauvegardes, journaux, exports et répliques gardent la ligne avec un autre délai.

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

## Les droits ont des routes

- Lire ce qu'on détient, le corriger, l'effacer : trois gestes, et trois routes.
- Une route `/moi` ne prend pas d'identifiant : elle lit celle du jeton, par la dépendance du chapitre 05.
- Avec un paramètre `demandeur` dans l'appel, un autre compte efface les lignes de Camille : le paramètre disparaît de la signature.
- La réponse nomme ce qui reste : `efface_en_base: 2`, et `conserve` les sauvegardes et les journaux.
- Un `204` sans rien dire laisse croire que tout a disparu, y compris les copies que la personne ne verra jamais.
- La rectification crée une seconde valeur : l'ancienne survit dans l'historique, le journal ou l'export.
- La trace du geste nomme la date, le geste et le compte, jamais la donnée effacée.

---

## Une fiche de traitement

| Donnée | Finalité | Durée | Ce qui la supprime |
| --- | --- | --- | --- |
| `reservation.demandeur` | rattacher la réservation et fonder le contrôle de propriété | 730 jours après la fin | purge et `DELETE /moi` |
| `reservation.effectif` | comparer la demande à la capacité de la salle | 730 jours après la fin | purge et `DELETE /moi` |
| `salle.nom`, `salle.capacite` | décrire la ressource, non une personne | sans objet | non concernée |
| lignes de journal | instruire un incident | 90 jours | rotation du fichier |

- Six colonnes : la donnée et son emplacement, sa finalité, sa durée, qui peut la lire, à qui elle est transmise, ce qui la supprime.
- Une colonne qu'on ne peut pas remplir depuis le code indique une donnée dont le sort n'est pas décidé.
- Trois contrôles : chaque champ du modèle figure dans la fiche, chaque durée a une requête qui l'applique, chaque mention de chiffrement a un chiffreur et un test.
- Une mention sans code est une croyance, et une croyance ne survit pas à la relecture qui ouvre le fichier.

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

## Le registre de durcissement

- Six colonnes : le numéro de ligne, la faiblesse constatée, le mécanisme retenu, l'endroit du code, la preuve, la limite connue.
- Le numéro de ligne sert à citer depuis la note de synthèse ou depuis un commentaire de test.
- Le mécanisme se nomme quand il y en avait plusieurs : jeton plutôt que session, `404` plutôt que `403`.
- La preuve se recopie telle qu'elle est sortie : un identifiant de test, une commande et sa sortie, une requête et sa réponse, une ligne de journal.
- Une colonne de vérification vide ne vaut pas une demi-preuve : c'est une absence, et elle ne crédite aucune note.
- Une preuve ne contient ni mot de passe, ni jeton, ni secret, ni donnée personnelle.
- Le registre porte aussi le mécanisme d'identité écarté, avec la raison du choix et le cas où l'autre serait meilleur.

---

## Le contrat du rendu

- Cinq gestes depuis un clone neuf : `pip install -r requirements-dev.txt`, `python scripts/generer-cles.py`, `python -m app.db.init`, `uvicorn app.main:app`, `python -m pytest`.
- `preuves/rapport-de-preuves.md` : les trois constats d'avant le travail, le registre, les traces, les tests modifiés avec leur raison.
- `preuves/fiche-protection-donnees.md` : un tableau par colonne du modèle, un second pour les clés et ce que chacune protège.
- `NOTE-DE-SYNTHESE.md` : quatre paragraphes, dont celui qui dit ce qui reste ouvert et pourquoi.
- Une note qui ne nomme aucune limite de son propre rendu ne crédite pas le recul critique.
- L'application refuse de démarrer quand une clé manque, et le message nomme la variable absente.

---

## Le barème, et ce qu'il ne note pas

- Douze items notés sur vingt points, et trois items demandés sans être notés.
- Chaque item nomme le chapitre dont il applique la matière et la pièce observable qui le montre : c'est la pièce qui décide.
- Cinq familles : fonctionnement, contrôles, sécurité, observabilité, recul critique.
- Une pièce non vérifiable ne donne aucun point : une cellule vide n'est pas une demi-preuve, c'est une absence.
- Éliminatoire sans note : un mot de passe en clair en base, un jeton accepté sans vérification de signature, une route de gestion ouverte à un rôle non administrateur, une clé privée versionnée.
- Les trois lignes hors barème n'entrent dans aucun item, et un rendu qui les omet n'y perd rien.

---

<!-- _class: lead -->
<!-- _header: "" -->

# Ce qu'on emporte

- Un identifiant se transforme, ne se relit pas, et son coût se mesure.
- Une session tient l'état côté serveur ; un jeton le porte, signé, avec une expiration et une révocation décidées.
- Une autorisation se prend sur l'objet, dans la requête, et se prouve case par case.
- Une clé vit hors du dépôt et se fait tourner en deux temps ; un secret publié se révoque, il ne se supprime pas.
- Une donnée sans finalité ne se collecte pas, et ce qu'on garde se date puis se purge.
