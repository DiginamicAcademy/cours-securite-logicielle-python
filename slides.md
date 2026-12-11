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
  section img { max-height: 360px; }
  section pre { font-size: 0.9em; }
  section .glossaire { position: absolute; left: 150px; right: 90px; bottom: 31px; font-size: 0.6em; line-height: 1.2; color: #c8c4d0; text-align: center; }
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
header: "Sécurité logicielle avec Python"
footer: "![height:20px](assets/Logo-diginamic-color-blk.png)"
---

<!-- _class: lead -->
<!-- _header: "" -->
<!-- _paginate: false -->

# Sécurité logicielle avec Python

## Authentifier, autoriser, protéger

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
<!-- header: "01 - Authentifier : principes et menaces" -->
<!-- _header: "" -->

# 01 - Authentifier : principes et menaces




---

## I. Trois questions, trois réponses

| Verbe | La question qu'il tranche | Ce qu'il laisse après lui |
| --- | --- | --- |
| Identification | qui prétendez-vous être | un nom, pas encore une preuve |
| Authentification | ce que vous avancez est-il vrai | une identité vérifiée, à cet instant |
| Autorisation | ce que vous avez le droit de faire | une décision, à chaque appel |

L'ordre **ne s'inverse pas** : une autorisation décidée sur un nom non prouvé ne protège rien.

---

## II. Une fois, puis à chaque appel

![Le nom se vérifie une fois, le jeton le remplace, la décision se reprend à chaque appel](assets/deck/m7c01-trois-questions.svg)

- La preuve se vérifie une fois, puis un jeton ou une session la remplace.
- La décision se reprend à chaque appel, sur une ressource qui a pu changer.
- Un `403` sur une preuve absente confond deux refus que le client ne traite pas pareil.
- Une API qui vérifie ses jetons sans en tirer de contrôle reste ouverte.
<div class="glossaire"><strong>API</strong> : Application Programming Interface, l'interface de programmation qu'un programme expose à un autre sous contrat.</div>

---

## III. Quatre confusions, quatre trous

| Confusion | Ce qu'elle laisse passer |
| --- | --- |
| l'identifiant traité comme une preuve | n'importe qui nomme un compte existant et l'endosse |
| la preuve redemandée à chaque geste | un secret qui circule à chaque requête |
| la décision prise dans le contrôle d'authentification | un contrôle qui ne connaît pas la ressource |
| le droit déduit de l'interface | un client modifié qui demande ce qu'il n'a pas le droit de faire |

> Un identifiant n'est pas un secret : il est public par nature, c'est la **preuve** qui reste secrète.

---

## IV. Trois responsabilités dans une fonction, aucune ne tient

```python
@app.delete("/reservations/{reservation_id}")
def annuler(reservation_id: int, corps: dict[str, str]) -> dict[str, str]:
    """Trois responsabilites dans une fonction, et aucune ne tient."""
    if corps.get("cle") != CLE_ADMIN:
        raise Refus(403, "refus", "Refus.")
    demandeur = corps.get("demandeur")
    if RESERVATIONS.get(reservation_id) != demandeur:
        raise Refus(404, "introuvable", "Reservation introuvable.")
    del RESERVATIONS[reservation_id]
    return {"etat": "annulee"}
```

- Une clé unique et partagée ne dit pas qui parle, seulement qu'on la connaît.
- Le `demandeur` vient du corps : l'appelant choisit son identité.

<!--
Faire nommer les trois décisions prises par cette seule fonction : qui parle, à qui appartient la ligne, et ce qu'on supprime.
Demander au groupe ce qu'un appelant apprend en recevant 404 plutôt que 403 : la réponse dit déjà si la réservation existe.
Le piège est la clé partagée lue dans le corps de la requête : elle prouve qu'on la connaît, jamais qui parle.
-->

---

## V. Ce que l'exécution rend

```text
cle absente      : 403 {"code":"refus","message":"Refus."}
cle juste, autrui: 404 {"code":"introuvable","message":"Reservation introuvable."}
cle juste, sien  : 200 {"etat":"annulee"}
```

- Le refus d'une preuve absente rend 403, qui est un code d'autorisation.
- Son nom de code, `refus`, n'existe pas dans le socle : l'identité y porte `acces_refuse`.
- Recopié tel quel, ce nom laisse au journal un code orphelin, que personne ne cherche.
- Le refus de droit rend 404 : le diagnostic devient impossible pour l'exploitant.

---

## VI. Ce que le socle garantit, ce qu'il manque encore

| Le mécanisme en place | Ce qui manque encore |
| --- | --- |
| le mot de passe est empreint, jamais rangé en clair | un seul secret signe et vérifie, et il vit dans le code de départ |
| la connexion ne distingue plus un compte inconnu d'un mot de passe faux | le jeton ne porte ni expiration courte ni identifiant, donc rien ne le révoque |
| les tentatives sont bornées dans une fenêtre glissante | le compteur vit dans la mémoire du processus, et meurt au redémarrage |
| le jeton est vérifié avec un algorithme imposé | `demandeur` reste une chaîne libre, choisie par l'appelant |

Une route ajoutée sans la dépendance est **ouverte**, et rien dans le code ne le signale.

---

## VII. Trois familles de preuves, trois façons de se perdre

| Famille | Ce qu'elle résiste | Comment elle se perd |
| --- | --- | --- |
| connaissance | la perte ou le vol d'un appareil | réutilisation, hameçonnage, fuite d'un autre service |
| possession | le vol d'une base de données | copie, prêt, relais d'un code affiché |
| être | l'oubli et la perte | copie d'une donnée biométrique, impossible à remplacer |

---

## VIII. Un seul facteur par famille

- Un mot de passe et une question secrète sont deux connaissances.
- L'authentification multifacteur (MFA) exige **deux familles**, dans le même mouvement.
- Le coût se paie trois fois : un écran, un recours, un support.
- Il se justifie par le pouvoir accordé, jamais par principe.

---

## IX. Ce qui se relaie, ce qui ne se remplace pas

| Preuve | Ce qu'elle prouve | Ce qu'elle laisse passer |
| --- | --- | --- |
| code TOTP | un appareil en possession | le relais : un site d'imitation le demande et le recopie |
| clé liée au domaine | la même possession, pour l'origine visitée | rien par relais ; WebAuthn, hors périmètre du cours |
| clé d'API | qu'un programme autorisé parle | qui s'en sert, et une copie est indiscernable |
| empreinte | une personne présente | ne se remplace pas, donc ne sort jamais de l'appareil |

Un code TOTP vaut par son usage unique, pas par son secret.

---

## X. L'ordre des vérifications compte

- Le mot de passe se vérifie **avant** le code à usage unique, jamais l'inverse.
- Dans l'autre sens, l'appelant apprend que son code était juste.
- Le refus reste identique quel que soit le facteur qui a échoué.

---

## XI. Quatre attaques dans une trace

| Attaque | Ce qu'elle essaie | Le signal qui la trahit |
| --- | --- | --- |
| Force brute | tous les mots de passe d'un compte | un compte, beaucoup d'échecs, peu d'adresses |
| Bourrage d'identifiants | des couples déjà volés ailleurs | beaucoup de comptes, un ou deux essais chacun |
| Énumération | quels comptes existent | deux réponses différentes pour deux cas voisins |
| Rejeu | une preuve déjà capturée | la même preuve présentée deux fois |

---

## XII. L'axe du compteur se choisit avant l'incident

| Axe de comptage | Ce qu'il arrête | Ce qu'il laisse passer |
| --- | --- | --- |
| le compte | l'acharnement sur un compte précis | la pulvérisation, un essai par compte |
| l'adresse d'origine | une source unique et insistante | la rotation d'adresses |
| le couple compte et adresse | les deux campagnes les plus banales | la pulvérisation distribuée |

Un verrouillage définitif pousse l'attaquant au compte suivant : la fenêtre glissante tient mieux.

---

## XIII. Tout ce qu'on ajoute au verdict est une réponse de trop

- Une route de connexion rend un **verdict binaire**, rien de plus.
- Une inscription qui refuse un courriel pris dit que le compte existe.
- Un délai qui diffère selon le compte dit la même chose.
- Ce qui borne le rejeu se décide à l'émission, pas à la réception.

---

## XIV. Trois emplacements, un seul visible

![La requête porte le jeton, la dépendance décide, la route ne s'exécute qu'après un nom rendu](assets/deck/m7c01-point-de-controle.svg)

- Un intergiciel voit la requête brute, pas la route : il lui faut une liste d'exclusions.
- Un décorateur maison court-circuite l'injection et quitte la documentation générée.
- La dépendance reçoit ce que la route reçoit et se teste comme une fonction.
<div class="glossaire"><strong>injection</strong> : défaut où une valeur fournie par l'appelant devient du code exécuté.</div>

---

## XV. La dépendance, en entier

```python
from fastapi import Depends
from fastapi.security import HTTPAuthorizationCredentials, HTTPBearer

scheme = HTTPBearer(auto_error=False)


def get_current_user(
    identifiants: HTTPAuthorizationCredentials | None = Depends(scheme),
) -> str:
    """Rend le nom du porteur, ou refuse en 401 dans l'enveloppe du socle."""
    if identifiants is None:
        raise Refus(401, "jeton_absent", "Jeton absent.")
    nom = COMPTES.get(identifiants.credentials)
    if nom is None:
        raise Refus(401, "jeton_invalide", "Jeton invalide.")
    return nom
```

- `COMPTES` est un magasin de trois jetons factices ; `Refus` porte l'enveloppe.
- La dépendance rend le nom du porteur, pas l'objet : la table peut changer.

<!--
Dérouler la dépendance dans l'ordre où FastAPI l'exécute : l'en-tête est lu, puis la fonction reçoit le résultat.
Demander au groupe ce que change `auto_error=False` dans le corps de cette fonction, et qui aurait répondu à sa place.
Faire remarquer que le refus est levé depuis la dépendance : le format d'erreur reste celui du socle, hors de la route.
Le piège est de la croire protectrice partout : elle ne s'applique qu'aux routes qui la déclarent.
-->

---

## XVI. `auto_error` décide qui répond

```text
schema par defaut, sans en-tete : 401 {"detail":"Not authenticated"}
jeton absent : 401 {"code":"jeton_absent","message":"Jeton absent."}
jeton inconnu: 401 {"code":"jeton_invalide","message":"Jeton invalide."}
jeton de labo: 200 {"demandeur":"Camille"}
```

- Sans `auto_error=False`, la requête est refusée avant que la dépendance ne s'exécute.
- Le client reçoit alors une seconde enveloppe, en anglais, où il ne trouve pas `code`.

---

## XVII. La route oubliée reste ouverte

- Une dépendance déclarée route par route laisse ouverte toute route ajoutée sans elle.
- Une garde posée au niveau de l'application ferme ce trou, et la route publique vit à côté.
- Une exception applicative levée par cette garde ne passe pas par le gestionnaire : 500.

```text
garde globale, statut reel : 500 'Internal Server Error'
sous-app publique         : 200 {"etat":"ok"}
```

---

## XVIII. Le test qui nomme la route ouverte

```python
from fastapi import FastAPI

ROUTES_PUBLIQUES = {"/sante"}


def routes_sans_controle(application: FastAPI) -> list[str]:
    """Rend les routes qui n'appellent pas get_current_user, hors publiques."""
    ouvertes: list[str] = []
    for route in application.routes:
        chemin = getattr(route, "path", None)
        dependant = getattr(route, "dependant", None)
        if chemin is None or dependant is None or chemin in ROUTES_PUBLIQUES:
            continue
        appels = [dependance.call for dependance in dependant.dependencies]
        if get_current_user not in appels:
            ouvertes.append(chemin)
    return ouvertes
```

Il ne voit que les routes déclarées à FastAPI : un point d'entrée écrit à la main lui échappe.
<div class="glossaire"><strong>FastAPI</strong> : cadre d'API web pour Python, bâti sur Starlette et Pydantic.</div>

<!--
Faire lire la fonction comme un inventaire : les routes de l'application, puis celles qui n'ont pas la dépendance.
Demander au groupe quelle route du projet passerait ce test sans être protégée, et pourquoi le test la raterait.
Le piège est de le prendre pour une preuve d'étanchéité : il ne voit que ce que FastAPI connaît, un point d'entrée monté à la main lui échappe.
-->

---

## XIX. Ce qu'il rend sur une route oubliée

```text
routes ouvertes  : ['/salles']
E  AssertionError: routes sans controle : ['/salles']
```

La liste des routes publiques se relit à chaque revue : trois entrées se vérifient, **trente ne se vérifient plus**.

---

## XX. Journaliser un refus sans écrire le secret

| À écrire | Jamais | Pourquoi |
| --- | --- | --- |
| l'instant, avec son décalage | le mot de passe reçu | le journal est copié, agrégé, exporté |
| l'identifiant présenté, avec une durée | le jeton et l'en-tête `Authorization` | la valeur vaut un accès |
| l'adresse d'origine, même durée | l'empreinte et son sel | elles se cassent hors ligne |
| un code interne court et stable | le corps de la requête entier | il contient les trois précédents |
<div class="glossaire"><strong>sel</strong> : valeur aléatoire ajoutée avant hachage, pour que deux mots de passe identiques diffèrent.</div>

---

## XXI. Une ligne, un objet JSON

![Un même refus sort deux fois : une réponse qui ne distingue rien, une ligne que l'exploitant peut compter](assets/deck/m7c01-journal-refus.svg)

```json
{"instant": "2027-01-22T09:14:07+01:00", "niveau": "avertissement", "evenement": "connexion_refusee", "code": "identifiants_invalides", "identifiant": "camille@exemple.test", "origine": "203.0.113.24", "correlation": "9f2c41"}
```

- Une phrase concaténée ne se compte pas sans une expression régulière fragile.
- L'instant s'écrit en UTC de bout en bout, ou avec son décalage, **jamais les deux**.
- Le contrôle est un test qui sérialise une ligne et vérifie les champs interdits.
<div class="glossaire"><strong>JSON</strong> : JavaScript Object Notation, format texte à six types de valeur que l'API échange.</div>

---

<!-- _class: exercise -->

## XXII. Exercices du chapitre 01

Énoncés et corrigés : [exercices 1 et 2](https://github.com/DiginamicAcademy/cours-securite-logicielle-python/blob/main/01-authentification-principes.md#01-exercices).

- 1\. Un mécanisme par contexte, la preuve et sa famille, le contexte qui justifie un second facteur, et le risque que celui sans humain conserve quel que soit le choix.
- 2\. Six lignes de journal : les deux mots de passe en clair, le jeton recopié, leur réécriture, et ce que les séries d'échecs révèlent.

---

<!-- _class: intercalaire -->
<!-- header: "02 - Stocker et vérifier les mots de passe" -->
<!-- _header: "" -->

# 02 - Stocker et vérifier les mots de passe




---

## I. Une empreinte se vole avec la base

![h:230 La table des comptes copiée sort du serveur : ni le débit borné, ni le journal, ni l'alerte ne la suivent, et il ne reste que le prix d'une tentative](assets/deck/m7c02-fuite.svg)

- La page de connexion n'est **pas le point d'entrée** : la fuite, c'est la table entière.
- Dehors, plus de limitation de débit, plus de journal, plus d'alerte.
- Ce qui protège encore est le prix d'une tentative.

---

## II. Le même programme sur deux fonctions

```text
sha256 : 0.46 microsecondes par calcul
bcrypt cout 12 : 264 ms par verification
rapport : 572715 fois plus lent
```

- Cent mille candidats : moins d'un dixième de seconde, contre plus de sept heures.
- L'écart ne dit pas que `bcrypt` est meilleur : il donne un **prix à chaque essai**.

---

## III. Ce qu'une table volée rend

| Ce qui est stocké | Coût d'une tentative | Ce qu'une table volée rend |
| --- | --- | --- |
| un clair, `Clavecin-42` | rien à calculer | chaque mot de passe, lu directement |
| un `sha256` du mot de passe | 0,46 microseconde | des millions de candidats par seconde |
| un `bcrypt` de coût 12 | 264 millisecondes | quatre candidats par seconde |

Le coût ne remplace pas un mot de passe long et unique : il rend le dictionnaire coûteux.

---

## IV. Les quatre morceaux d'une empreinte

![h:220 Quatre morceaux lus dans la chaîne rangée en base, algorithme, coût, sel et condensat, et soixante caractères au total](assets/svg/empreinte-bcrypt.svg)

- Quatre morceaux : algorithme, coût, sel, condensat, dans une seule chaîne.
- Soixante caractères, quelle que soit la longueur du mot de passe.
- Rien à ranger à côté : la vérification relit le sel et le coût dans la valeur.

---

## V. Deux comptes, même mot de passe

```text
$2b$10$7hElt2EK8RMUNbYm0Dh1IuZHq4MCRRng/8HqEnqdu4KYf5cKGTiNu
$2b$10$zkYVJamroq48SyJzUtKOquRxnHLAF7Lc7oylVOn4L8V9gKg9eMQBi
```

- Le sel n'est **pas un secret** : il voyage dans la chaîne rangée en base.
- Sans lui, une table précalculée casse tous les comptes d'un même mot de passe.

---

## VI. La limite des 72 octets

```text
ValueError: password cannot be longer than 72 bytes, truncate manually if necessary (e.g. my_password[:72])
```

- La version 5.1.0 refuse au-delà de 72 octets au lieu de tronquer en silence.
- Une politique qui accepte des phrases longues choisit Argon2id, ou dit sa troncature.
- La troncature silencieuse est le pire cas : deux mots de passe deviennent équivalents.

---

## VII. Stocker et vérifier

```python
import bcrypt

COUT = 12


def hash_password(clair: str) -> str:
    """Transforme un mot de passe en empreinte, sel et cout compris."""
    return bcrypt.hashpw(clair.encode(), bcrypt.gensalt(rounds=COUT)).decode()


def verify_password(clair: str, empreinte: str | None) -> bool:
    """Compare un mot de passe a une empreinte, sans jamais comparer deux clairs."""
    if not empreinte:
        return False
    return bcrypt.checkpw(clair.encode(), empreinte.encode())
```

- `gensalt` tire un sel neuf à chaque appel : deux comptes, deux empreintes.
- Le clair ne vit que le temps de la requête, et n'est jamais écrit.
- Une empreinte **ne se relit pas** : on recalcule, puis on compare deux transformations.

<!--
Montrer les deux fonctions comme une paire : l'une produit une empreinte avec sel et coût, l'autre rejoue la même opération.
Demander au groupe où se trouve le sel dans la valeur stockée, et pourquoi la vérification n'a pas besoin qu'on le lui passe.
Le piège est de comparer deux chaînes à la main : la comparaison de la bibliothèque ne s'arrête pas au premier octet différent.
-->

---

## VIII. Le coût se règle par la mesure

```python
import timeit

import bcrypt

CLAIR = b"Clavecin-42"

for cout in (10, 12, 14):
    empreinte = bcrypt.hashpw(CLAIR, bcrypt.gensalt(rounds=cout))
    series = timeit.repeat(lambda: bcrypt.checkpw(CLAIR, empreinte), number=5, repeat=3)
    print(f"cout {cout} : {min(series) / 5 * 1000:.0f} ms par verification")
```

- On garde le minimum de trois séries : une machine partagée gonfle certaines mesures.

<!--
Faire exécuter la boucle devant le groupe et lire les trois durées obtenues, plutôt que d'annoncer un chiffre.
Demander ce que coûte le réglage le plus élevé le jour où la table des comptes est pleine, et à quel moment la mesure d'un poste de développement cesse d'être représentative.
Le piège est de retenir le coût le plus haut comme plus sûr : il protège mieux, et il se paie à chaque connexion, pas une fois par compte.
-->

---

## IX. Trois coûts, mesurés ici

| Coût | Durée par vérification |
| --- | --- |
| 10 | 56 ms |
| 12 | 292 ms |
| 14 | 961 ms |

- Chaque incrément double le travail : le coût 16 demanderait près de quatre secondes.
- Le coût se paie à l'écriture comme à la vérification.
- Une rafale de tentatives occupe le processeur, la limitation de débit devient obligatoire.
- À cinquante connexions par minute, le coût 12 tient ; la rafale, non.

---

## X. Deux mesures du même coût

```text
mesure d'ouverture : 264 ms
tableau des coûts  : 292 ms
rapport            : 1,10
```

- Ce ne sont pas deux vérités : deux scripts, sur une machine partagée.
- Le chiffre qui fait référence ensuite est 292 : son script se rejoue.
- Le facteur 4 prévoit un ordre de grandeur, jamais une durée au millième.

---

## XI. Le choix de la bibliothèque

| Bibliothèque | Ce qu'elle expose | Ce qui décide |
| --- | --- | --- |
| `bcrypt` | `hashpw` et `checkpw`, sel et coût compris dans la chaîne | retenu ici, mesuré au chapitre |
| `argon2-cffi` | Argon2id, variante principale de la RFC 9106 | à préférer pour les phrases longues |
| `hashlib` | du hachage général, sans coût réglable | ne convient pas à un stockage de secret |

Le critère n'est pas la popularité mais la forme de l'API : une fonction qui prend l'empreinte entière et rend un booléen.
<div class="glossaire"><strong>hachage</strong> : transformation à sens unique, utilisée pour stocker un secret sans le garder.</div>

---

## XII. L'identifiant inconnu se vérifie aussi

| Route | Compte connu | Compte inconnu |
| --- | --- | --- |
| sans précaution | 234 ms | 0 ms |
| avec parité | 237 ms | 245 ms |

- L'écart est **un oracle** : il dit quelles adresses correspondent à un compte.
- Le remède : une empreinte factice, calculée une fois au chargement du module.

---

## XIII. Un chemin unique, deux empreintes

![h:270 Le compte absent passe par une empreinte factice, le coût est payé dans les deux branches et seul le résultat change](assets/deck/m7c02-verification.svg)

- La route appelle la même fonction dans les deux cas ; seule l'empreinte lue diffère.
- Un refus de même corps et de même durée ne dit plus si le compte existe.

---

## XIV. L'empreinte factice, et le piège des octets

```python
COUT = 12
EMPREINTE_FACTICE = bcrypt.hashpw(
    b"valeur-de-remplissage", bcrypt.gensalt(rounds=COUT)
).decode()
```

- `checkpw` veut des octets, mais `verify_password` annonce une chaîne.
- Laissée en octets, elle lève `AttributeError` dans le cas même qu'elle couvre.

---

## XV. Trois erreurs qui annulent la vérification

| Erreur | Ce qu'elle donne |
| --- | --- |
| `if mot_de_passe == utilisateur.mot_de_passe` | ne marche que parce que le clair est encore en base |
| `if verify_password(...): return utilisateur`, sans refus derrière | un mot de passe faux rend le compte |
| une empreinte nulle passée à `bcrypt` | `ValueError - Invalid salt`, l'erreur remplace le refus |

> Un refus par défaut se lit dans le code : si la branche heureuse rend l'utilisateur et qu'aucune autre ne rend rien, la fonction a un trou.

---

## XVI. Une politique est une liste de refus

| Ce qui tient | Ce que les recommandations ont abandonné | Ce qui tient | Ce que les recommandations ont abandonné |
| --- | --- | --- | --- |
| une longueur minimale, seule contrainte de forme | la composition imposée, majuscule, chiffre et symbole | le refus des valeurs d'une liste de compromis | le refus des caractères spéciaux dans le champ |
| l'acceptation des espaces et des caractères non latins | l'expiration périodique tous les trois mois | le refus d'un mot de passe contenant l'identifiant | l'interdiction de coller le mot de passe |
| une longueur maximale haute, jamais une troncature | la question secrète, second mot de passe plus faible |  |  |

NIST, juillet 2025 : 15 caractères seul, 8 avec un second facteur ; ANSSI, 2021 : le second facteur avant l'allongement.

---

## XVII. La composition produit ce qu'elle interdit

- Une majuscule, un chiffre et un symbole imposés donnent `Clavecin-42`.
- L'expiration suivante donne `Clavecin-43` : deux mots de passe d'une même famille.
- L'expiration périodique multiplie les réinitialisations, chemin d'attaque plus court.

---

## XVIII. Le contrôle, en code

```python
# securite/politique.py
LONGUEUR_MINIMALE = 15
OCTETS_MAXIMAUX = 72  # limite de bcrypt, comptee en octets et non en caracteres
COMPROMIS = {"motdepasse", "123456", "azerty", "qwerty123"}
```

- La longueur maximale se compte **en octets** : en caractères, l'erreur arrive après coup.

---

## La fonction qui rend les refus

```python
# securite/politique.py, suite
def refus(clair: str, identifiant: str) -> list[str]:
    """Rend la liste des refus ; une liste vide vaut acceptation."""
    motifs = []
    if len(clair) < LONGUEUR_MINIMALE:
        motifs.append(f"au moins {LONGUEUR_MINIMALE} caracteres")
    if len(clair.encode()) > OCTETS_MAXIMAUX:
        motifs.append(f"au plus {OCTETS_MAXIMAUX} octets")
    if clair.casefold() in COMPROMIS:
        motifs.append("figure dans la liste des mots de passe compromis")
    if identifiant and identifiant.split("@")[0].casefold() in clair.casefold():
        motifs.append("contient l'identifiant du compte")
    return motifs
```

- La comparaison passe par `casefold`, sans quoi `MotDePasse` traverse la liste.

<!--
Découler les quatre conditions dans l'ordre écrit, et faire dire au groupe ce que rend la fonction pour un mot de passe qui en viole deux.
Insister sur le retour : elle ne lève rien, elle collectionne, et c'est l'appelant qui refuse ; demander où ce refus devient une réponse.
Le piège est la garde `identifiant and` : sans elle, un identifiant vide fait chercher la chaîne vide dans tous les mots de passe.
-->

---

## XIX. Migrer sans déconnecter

| Ce qui est en base | Ce qu'on fait | Ce que cela donne |
| --- | --- | --- |
| le clair | hacher tout de suite | migration totale, sur une fuite déjà survenue |
| un `sha256` nu | rehacher à la connexion | migration étalée sur les connexions réelles |
| un `bcrypt` d'un autre coût | rien | la vérification lit le coût dans l'empreinte |

Le rehachage se fait au seul instant où le clair est disponible : pendant la connexion, après une vérification réussie.

---

## XX. Ce que fait la vérification selon le format

![h:250 Trois formats reconnus et trois suites, bcrypt se vérifie sans réécriture, sha256 se réécrit après un succès, tout le reste est un incident nommé](assets/deck/m7c02-migration.svg)

- Un format inconnu lève `EmpreinteInconnue` au lieu de rendre faux.
- Une empreinte d'un autre coût n'a rien à migrer : la vérification lit le coût dedans.

---

## XXI. Nommer le format stocké

```python
class EmpreinteInconnue(ValueError):
    """Empreinte dont le format n'est reconnu par aucun verificateur."""


def type_empreinte(empreinte: str) -> str:
    """Nomme le format stocke, sans supposer qu'il est a jour."""
    if empreinte.startswith(("$2a$", "$2b$", "$2y$")):
        return "bcrypt"
    if len(empreinte) == 64 and all(c in "0123456789abcdef" for c in empreinte):
        return "sha256"
    return "inconnu"
```

- Le format se lit dans la valeur, **jamais dans une colonne voisine** qui pourrait mentir.

<!--
Présenter cette fonction comme le seul juge du format : elle regarde la valeur, pas le schéma de la table.
Demander au groupe ce que rend une empreinte de soixante-quatre caractères dont un seul n'est pas hexadécimal, et pourquoi l'ordre des tests compte.
Le piège est de faire confiance à une colonne qui nomme l'algorithme : elle survit aux migrations et se désynchronise des valeurs qu'elle décrit.
-->

---

## XXII. Vérifier, puis réécrire

```python
# securite/mots_de_passe.py, suite
import hashlib
import hmac


def verifier_et_migrer(clair: str, empreinte: str) -> tuple[bool, str | None]:
    """Verifie un mot de passe et rend l'empreinte a reecrire, si migration."""
    genre = type_empreinte(empreinte)
    if genre == "bcrypt":
        return verify_password(clair, empreinte), None
    if genre == "sha256":
        calcule = hashlib.sha256(clair.encode()).hexdigest()
        if hmac.compare_digest(calcule, empreinte):
            return True, hash_password(clair)
        return False, None
    raise EmpreinteInconnue(f"format non reconnu : {empreinte[:8]}...")
```

- Trois issues distinctes, donc testables : accepté, accepté avec réécriture, refusé.
- `hmac.compare_digest` ne s'arrête pas au premier octet différent.

<!--
Faire lire la fonction par ses sorties : accepté, accepté avec réécriture, refusé, et le format inconnu qui lève.
Demander au groupe quand la nouvelle empreinte est réellement écrite en base, et ce qui se passe si le commit tombe après le retour.
Le piège est de comparer l'empreinte recalculée avec une égalité ordinaire : la comparaison s'arrête au premier octet différent, et le temps de réponse parle.
-->

---

## XXIII. Deux fautes, dont une irréversible

| Faute | Ce qu'elle coûte |
| --- | --- |
| appliquer `bcrypt` à une empreinte | la chaîne devient `bcrypt(sha256(clair))`, à reproduire pour toujours |
| déclarer la migration finie trop tôt | les comptes qui ne reviennent pas gardent leur ancien format |

Un compteur de lignes encore au format ancien dit où en est la migration ; une impression, non.

---

<!-- _class: exercise -->

## XXIV. Exercices du chapitre 02

Énoncés et corrigés : [exercices 3 à 5](https://github.com/DiginamicAcademy/cours-securite-logicielle-python/blob/main/02-mots-de-passe.md#02-exercices).

- 3\. Deux fonctions bcrypt au coût 12, trois tests, puis la migration des trois comptes.
- 4\. Trois durées aux coûts 10, 12 et 14, le coût 16 par le calcul, le coût à retenir.
- 5\. Trois tests d'écriture, dont un format inconnu qui lève une erreur nommée.

---

<!-- _class: intercalaire -->
<!-- header: "03 - Sessions et cookies" -->
<!-- _header: "" -->

# 03 - Sessions et cookies




---

## I. Une session est un état, pas un fichier

![Trois temps d'une session : ouverture après le mot de passe, relecture et report à chaque requête, suppression de la ligne à la déconnexion](assets/deck/m7c03-cycle-session.svg)

- HTTP ne garde aucune mémoire : l'état est créé à la connexion, côté serveur.
- Le cookie ne porte qu'un identifiant ; la ligne porte l'utilisateur et l'expiration.
- La déconnexion supprime la ligne, pas seulement le cookie du client.
<div class="glossaire"><strong>HTTP</strong> : HyperText Transfer Protocol, protocole de requête et de réponse sans état où une méthode dit l'intention.</div>

---

## II. Deux dates, deux questions

```python
# app/models/session.py
from datetime import datetime

from sqlmodel import Field, SQLModel


class Session(SQLModel, table=True):
    identifiant: str = Field(primary_key=True)
    utilisateur_id: int = Field(foreign_key="utilisateur.id", index=True)
    cree_le: datetime
    expire_le: datetime
```

- `cree_le` : depuis quand la session dure, pour la durée maximale absolue.
- `expire_le` : jusqu'à quand elle vaut, pour l'inactivité.
- La plus courte des deux gagne.
<div class="glossaire"><strong>SQLModel</strong> : bibliothèque qui réunit modèle Pydantic et table SQLAlchemy.</div>

<!--
Montrer que la table ne porte aucun secret : un identifiant opaque, deux dates, un propriétaire.
Demander au groupe laquelle des deux dates gagne quand les deux limites tombent le même jour, et où cette comparaison s'écrit.
Le piège est de stocker ces dates en heure locale : deux serveurs dans deux fuseaux refusent alors des sessions valides.
-->

---

## III. Un dictionnaire de module ne remplace pas une table

- Au redémarrage, toutes les sessions disparaissent d'un coup.
- Avec plusieurs processus, un identifiant créé par l'un est inconnu de l'autre.
- Le symptôme est un 401 une fois sur deux, sans ligne de code en cause.

---

## IV. Ouvrir : un identifiant tiré, jamais choisi

```python
# app/services/sessions.py
import secrets
from datetime import datetime, timedelta, timezone

DUREE_INACTIVITE = timedelta(minutes=30)
DUREE_MAXIMALE = timedelta(hours=12)
```

- Trente minutes décidées par le serveur : le client ne choisit pas la durée.

<!--
Montrer les deux durées ensemble : celle de l'inactivité, et le plafond absolu que le chapitre emploie deux diapositives plus loin.
Demander au groupe pourquoi l'une s'écrit en minutes et l'autre en heures, puis ce que changerait une durée choisie par le client.
Le piège est de croire la durée courte suffisante : sans plafond, une session entretenue par un script ne finit jamais.
-->

---

## La même ouverture, jusqu'à la ligne en base

```python
# app/services/sessions.py, suite
def ouvrir(session: SessionDep, utilisateur_id: int) -> Session:
    """Ouvre une session et rend l'objet qui la désigne."""
    maintenant = datetime.now(timezone.utc)
    ouverte = Session(
        identifiant=secrets.token_urlsafe(32),
        utilisateur_id=utilisateur_id,
        cree_le=maintenant,
        expire_le=maintenant + DUREE_INACTIVITE,
    )
    session.add(ouverte)
    session.commit()
    return ouverte
```

- `secrets.token_urlsafe(32)` rend 43 caractères, pris au générateur du système.

<!--
Suivre l'identifiant du tirage jusqu'à la ligne écrite en base, et faire constater qu'à aucun moment le client ne propose sa valeur.
Demander ce que rend le premier appel suivant si le commit manque : un cookie parfaitement valable, et un 401, parce que la ligne n'existe pas.
Le piège est de remplacer la table par un dictionnaire de module : il survit à la déconnexion et disparaît au redémarrage.
-->

---

## V. Prolonger sans dépasser le plafond

```python
def prolonger(session: SessionDep, ouverte: Session) -> Session:
    """Repousse l'inactivite, sans depasser la duree maximale."""
    maintenant = datetime.now(timezone.utc)
    plafond = ouverte.cree_le + DUREE_MAXIMALE
    ouverte.expire_le = min(maintenant + DUREE_INACTIVITE, plafond)
    session.add(ouverte)
    session.commit()
    return ouverte
```

- À onze heures quarante-cinq de vie, le report tombe à quinze minutes.
- Sans report, l'utilisateur actif est déconnecté en pleine saisie.

<!--
Faire calculer à voix haute la nouvelle date sur une session ouverte depuis onze heures trente : le minimum borne, et le report devient court.
Demander au groupe ce qui se passe quand le plafond est atteint : la session se ferme sans prévenir, et l'écran doit le dire.
Le piège est de repousser la date sans plafond : une session entretenue par un script ne finit jamais, et le cookie vit des mois.
-->

---

## VI. La déconnexion n'est réelle que si la ligne disparaît

- Un client qui garde une copie du cookie retrouve une session vivante.
- Demander au navigateur d'oublier ne détruit rien côté serveur.
- La suppression en base est ce qui rend la déconnexion réelle.

---

## VII. Ce qu'on ne met pas dans le cookie

| Ce que le cookie porterait | Ce que cela coûte |
| --- | --- |
| `utilisateur=3` | la valeur passe à 4, et l'on devient quelqu'un d'autre |
| `role=admin` | le rôle n'est plus vérifié, il est affirmé par le client |
| une charge utile en base64 | base64 est un encodage, pas un chiffrement |
| l'identifiant de session | rien, à une condition : qu'il soit imprévisible |

- Un cookie signé corrige la modification, **pas la lecture**.
- Un rôle rangé dedans reste lisible, et il survit au retrait du compte.

---

## VIII. Un identifiant opaque, et rien d'autre

![Le cookie ne porte qu'un identifiant ; le compte et l'expiration restent dans la table des sessions](assets/deck/m7c03-opaque.svg)

- Un cookie se lit dans le navigateur : rien d'autre qu'un identifiant n'y entre.
- L'identifiant ne contient ni compte, ni date, ni numéro de série.
- Un identifiant lisible transforme une fuite de journal en fuite de comptes.

---

## IX. Quel générateur pour l'identifiant

| Générateur | Ce qu'il donne | Verdict |
| --- | --- | --- |
| `secrets.token_urlsafe(32)` | 43 caractères, au générateur du système | convient |
| `random` | une suite reproductible à partir de sa graine | se calcule |
| un compteur | 1, 2, 3 | s'énumère |
| `uuid4` | une source d'aléa correcte | convient, `secrets` annonce mieux son usage |

---

## X. Ce que le serveur écrit vraiment

```http
session_id=valeur-de-labo; HttpOnly; Max-Age=1800; Path=/; SameSite=strict; Secure
```

```http
session_id=valeur-de-labo; Path=/; SameSite=lax
```

- Les deux sorties viennent du même code, la seconde sans aucun attribut.
- Rien n'est protégé par défaut, sinon `Path` et un `SameSite` que le navigateur poserait.

---

## XI. Trois attributs, trois protections

| Attribut | Ce qu'il ferme | Ce qu'il laisse ouvert |
| --- | --- | --- |
| HttpOnly | la lecture du cookie par un script de la page | le vol du cookie sur le poste |
| Secure | l'envoi du cookie en clair | l'usage du cookie par un autre site |
| SameSite | l'envoi depuis une requête d'un autre site | une faille sur le site qui héberge l'application |

- `HttpOnly` ferme le vol, **pas l'usage** : le script agit encore dans la page.

---

## XII. SameSite : trois valeurs, trois portées

| Valeur | Le cookie est joint | Ce que cela laisse passer |
| --- | --- | --- |
| `Strict` | uniquement depuis le même site | presque rien, au prix d'un premier clic sans session |
| `Lax` | depuis un lien de niveau supérieur, en GET | le cookie accompagne une navigation entrante |
| `None` | partout, à condition que `Secure` soit posé | tout, et c'est voulu pour un site tiers déclaré |

- `Lax` est la valeur par défaut quand l'attribut est omis.

---

## XIII. Le piège du poste de développement

| Adresse appelée | Statut rendu | Le cookie est pourtant conservé |
| --- | --- | --- |
| `https://testserver` | 200 | oui |
| `http://testserver` | 401 | oui |

- Ce n'est pas un défaut du client de test, c'est le comportement demandé.
- Une session qui ne tient pas en local se diagnostique sur le schéma de l'adresse.

---

## XIV. Sans navigateur, il n'y a pas de cookie

- Un script `httpx` n'a pas de `document.cookie` et n'applique pas `SameSite`.
- Il transmet ce qu'on lui dit de transmettre : `Secure` ne décide rien pour lui.
- La question utile n'est pas l'attribut, mais : **onglet ou programme** ?

---

## XV. Fixation : l'identifiant que l'attaquant connaît déjà

![Quatre temps de la fixation, et la correction placée au troisième : supprimer la ligne reçue avant d'en ouvrir une neuve](assets/deck/m7c03-fixation.svg)

- Une session volée suppose de lire un cookie ; la fixation n'en a pas besoin.
- Le défaut n'est pas dans le cookie, il est **dans la route de connexion**.

---

## XVI. La rotation : supprimer avant de créer

```python
# dans la route de connexion, apres verification du mot de passe
if session_id is not None:
    ancienne = session.get(Session, session_id)
    if ancienne is not None:
        session.delete(ancienne)
        session.commit()

ouverte = ouvrir(session, utilisateur.id)
reponse.set_cookie("session_id", ouverte.identifiant, httponly=True, secure=True,
                   samesite="strict", max_age=1800, path="/")
```

- La suppression de l'ancienne ligne compte autant que la création.
- Une rotation qui laisse l'ancien identifiant valable ne corrige rien.

<!--
Faire dérouler le scénario de la fixation : l'attaquant connaît déjà l'identifiant avant que la victime se connecte.
Demander au groupe ce qu'il reste de cette attaque si la suppression de l'ancienne ligne est oubliée.
Le piège est de créer avant de supprimer : entre les deux instructions, deux identifiants sont valables à la fois.
-->

---

## XVII. Deux tests, deux défauts

```python
def test_la_connexion_change_l_identifiant(client):
    avant = client.post("/session").headers["set-cookie"].split(";")[0]
    apres = client.post("/session", headers={"Cookie": avant}).headers["set-cookie"]
    assert apres.split(";")[0] != avant


def test_la_deconnexion_detruit_la_session(client):
    cookie = client.post("/session").headers["set-cookie"].split(";")[0]
    client.post("/deconnexion", headers={"Cookie": cookie})
    assert client.get("/profil", headers={"Cookie": cookie}).status_code == 401
```

- Contre la route d'origine, le premier compare deux valeurs identiques.
- Le second ignore la rotation : une campagne écrite pour l'un laisse passer l'autre.
- Un test de rotation jamais vu rouge passe aussi quand la route ne fait rien.

<!--
Faire écrire au tableau ce que chaque test prouverait s'il passait : le premier compare souvent deux fois la même valeur.
Demander au groupe comment le rendre rouge volontairement, en commentant la suppression de l'ancienne ligne.
Le piège est de croire qu'un test vert protège : un test qui n'a jamais échoué ne prouve rien de la route qu'il visait.
-->

---

## XVIII. CSRF : le navigateur joint le cookie tout seul

- Aucune faille de l'application : le cookie part avec toute requête du site.
- La page hostile n'a pas besoin de lire le cookie, seulement qu'il parte.
- Une balise suffit : la victime n'a rien fait, et l'action est passée.
<div class="glossaire"><strong>CSRF</strong> : Cross-Site Request Forgery, action déclenchée à l'insu de l'utilisateur, portée par ses cookies.</div>

---

## XIX. Ce que SameSite ne couvre pas

- Il compare des sites, **pas des origines** : un sous-domaine reste le même site.
- En `Lax`, une navigation de niveau supérieur passe, donc un `GET` mutant.
- Il dépend du client : un programme, un outil de test ne l'appliquent pas.
- Trois règles : aucun `GET` mutant, contrôle de `Origin`, jeton en session.

---

## XX. La question qui décide : preuve ambiante ou non

![Deux branches : le cookie est ajouté par le navigateur et CSRF concerne ; le jeton Authorization est écrit par le client et il n'y a rien à forger](assets/deck/m7c03-csrf.svg)

- Sans cookie, pas de preuve ambiante, donc pas de requête forgeable.
- Poser `SameSite` sur un cookie qu'aucun client n'envoie ne protège de rien.

---

<!-- _class: exercise -->

## XXI. Exercices du chapitre 03

Énoncés et corrigés : [exercices 6 et 7](https://github.com/DiginamicAcademy/cours-securite-logicielle-python/blob/main/03-sessions-cookies.md#03-exercices).

- 6\. La route qui pose un cookie de trente minutes avec les trois attributs, l'en-tête recopié tel qu'il sort, puis le retrait de `Secure` expliqué.
- 7\. Le défaut de la route telle qu'écrite d'abord, l'identifiant qui change à chaque connexion, la déconnexion qui détruit la session, puis les deux tests dont l'un échoue avant le correctif.

---

<!-- _class: intercalaire -->
<!-- header: "04 - Jetons JWT : émettre, transmettre, valider" -->
<!-- _header: "" -->

# 04 - Jetons JWT : émettre, transmettre, valider




---

## I. Anatomie d'un jeton

![Les trois segments d'un jeton : ce qui se lit sans clé, et ce que seule la signature établit](assets/deck/m7c04-anatomie.svg)

- Trois segments séparés par des points : en-tête, charge, signature.
- Les deux premiers se décodent en base64url, sans aucune clé.
- Le troisième ne se produit qu'avec la clé privée de l'émetteur.

---

## II. Ce que chaque segment prouve

| Segment | Ce qu'il contient | Lisible sans clé | Ce qu'il prouve |
| --- | --- | --- | --- |
| 1 | l'algorithme et le type | oui | rien |
| 2 | les claims | oui | rien |
| 3 | la signature des deux premiers | non | qui a signé, et que rien n'a bougé |

Un octet changé dans les deux premiers segments : `InvalidSignatureError`.

---

## III. Une signature ne cache rien

> Une signature prouve qui a signé. Elle **ne rend rien secret**.

- Une charge réécrite à la main est refusée à la validation.
- Rien de confidentiel dans la charge : un identifiant, une audience, des dates.
- Le jeton pèse 571 caractères, dont 342 de signature.

---

## IV. Les claims qui portent une décision

| Claim | Ce qu'il porte | La décision qui repose dessus | Claim | Ce qu'il porte | La décision qui repose dessus |
| --- | --- | --- | --- | --- | --- |
| `iss` | l'émetteur | refuser un jeton venu d'un autre service | `exp` | l'expiration | borner ce qu'un vol rapporte |
| `sub` | le porteur | retrouver le compte, et lui seul | `iat` | l'émission | refuser un jeton trop ancien, dater un incident |
| `aud` | le destinataire | un jeton émis pour ailleurs ne sert pas ici | `jti` | l'identifiant du jeton | inscrire ce jeton précis sur une liste |

---

## V. Émettre un jeton

```python
from datetime import UTC, datetime, timedelta
from uuid import uuid4

import jwt

ALGO = "RS256"
EMETTEUR = "reservation-labo"
AUDIENCE = "api-reservation"
```

<!--
Faire nommer les trois valeurs déclarées ici et ce qu'elles engagent : l'algorithme, l'émetteur, le destinataire.
Demander au groupe ce qui se perdrait à écrire l'algorithme au seul moment de la signature, et pourquoi ces trois-là vivent en constantes.
Le piège est de recopier `RS256` dans plusieurs modules : le jour où la clé change de famille, un seul des appels suit.
-->

---

## La même émission, jusqu'à la signature

```python
def emettre(sub: str, cle_privee: str) -> str:
    maintenant = datetime.now(UTC)
    return jwt.encode(
        {"iss": EMETTEUR, "sub": sub, "aud": AUDIENCE,
         "iat": maintenant, "exp": maintenant + timedelta(minutes=15),
         "jti": str(uuid4())},
        cle_privee,
        algorithm=ALGO,
    )
```

<!--
Dérouler les six claims et demander, pour chacun, la décision qu'il rend possible : refuser un émetteur, borner un vol, désigner un jeton.
Faire remarquer que la durée de quinze minutes s'écrit ici et non dans la configuration : c'est cette fonction qui la fixe.
Le piège est de ranger une donnée personnelle dans la charge : la signature ne cache rien, quiconque reçoit le jeton la lit.
-->

---

## VI. Ce qui reste dehors

- Un claim que personne ne lit est un commentaire.
- Rien de secret, rien de personnel au-delà d'un identifiant.
- Un rôle recopié dans un jeton est **figé pour toute sa durée**.

---

## VII. Valider en imposant quatre paramètres

```python
from typing import Any

import jwt

ALGO = "RS256"
EMETTEUR = "reservation-labo"
AUDIENCE = "api-reservation"


def valider(jeton: str, cle_publique: str) -> dict[str, Any]:
    return jwt.decode(
        jeton, cle_publique,
        algorithms=[ALGO],
        audience=AUDIENCE,
        issuer=EMETTEUR,
        options={"require": ["exp", "iat", "iss", "sub", "aud"]},
    )
```

- La liste d'algorithmes s'écrit ici, **jamais lue dans l'en-tête reçu**.
- `require` impose les cinq claims : sans lui, un jeton sans `exp` passe.

<!--
Insister sur ce qui est imposé à la validation : l'algorithme, l'audience, l'émetteur, et les claims présents.
Demander au groupe ce que fait le décodage quand la liste d'algorithmes n'est pas fournie : il lit l'algorithme dans l'en-tête reçu.
Le piège est de croire la signature suffisante : un jeton signé par le bon émetteur, mais destiné à un autre service, reste valable sans audience.
-->

---

## VIII. RS256 ou HS256

|  | `RS256` | `HS256` |
| --- | --- | --- |
| Qui signe | la clé privée d'une paire | une clé partagée |
| Qui vérifie | la clé publique, distribuable | la même clé partagée |
| Un vol de la clé de vérification | vérifier, rien de plus | signer, donc émettre |
| Quand le choisir | un émetteur, plusieurs vérificateurs | un seul processus qui émet et vérifie |

- La paire une fois générée, `cles/` entre dans `.gitignore` avant le premier `git add`.
- Une fois le fichier dans l'index, l'ignorer ne le retire plus.

---

## IX. Deux erreurs qui acceptent un jeton fabriqué

![Deux chemins par lesquels un jeton fabriqué sans clé privée passe, et la ligne qui les ferme](assets/deck/m7c04-algo.svg)

- L'algorithme lu dans l'en-tête : le fabricant du jeton choisit sa règle.
- La clé publique tendue à un algorithme à clé partagée rend la signature reproductible.
- `jwt.get_unverified_header` sert au diagnostic, jamais à la décision.
- PyJWT refuse de décoder sans la liste : `algorithms` est obligatoire.

---

## X. L'émetteur ne se vérifie pas de lui-même

| Paramètre retiré | Ce qui se passe |
| --- | --- |
| `audience` | `InvalidAudienceError`, le jeton est refusé |
| `issuer` | le jeton d'`autre-service` est rendu, sans erreur |

- PyJWT exige une audience dès qu'il en voit une.
- Il ne compare l'émetteur que si on le lui nomme.

---

## XI. Durée de vie et rafraîchissement

![Le trajet d'un jeton, avec le rafraîchissement qui se remplace à chaque usage](assets/deck/m7c04-cycle.svg)

- Un accès vit quinze minutes : le frein disponible avant toute révocation.
- Le rafraîchissement porte une autre `aud` : il ne vaut pas comme accès.
- Présenté deux fois, il signale une copie : la famille se révoque.

---

## XII. Révoquer, c'est réintroduire un état

| Moyen | Ce qu'on stocke | Ce que ça coûte |
| --- | --- | --- |
| liste des `jti` révoqués | le `jti` et son `exp` | une lecture, bornée par l'expiration |
| version par compte | un entier dans la ligne du compte | une lecture, un seul compte visé |
| liste des `jti` valides | chaque jeton émis | une écriture à chaque émission |

- La liste des révoqués se purge sur `exp`, sinon elle garde des données personnelles.
- Tenir la liste des jetons valides, c'est refaire une session.

---

## XIII. Où ranger le jeton côté client

| Emplacement | Survit au rechargement | Lisible par un script | Ce qu'une page compromise permet |
| --- | --- | --- | --- |
| variable en mémoire | non | le temps de la page | rien de durable |
| cookie `HttpOnly` | oui | non | agir à la place du porteur (CSRF) |
| stockage local | oui | oui | le relire ailleurs (XSS) |

- Le cookie se règle avec ses trois attributs à la fois.
- Ici, pas de navigateur : le jeton voyage **dans l'en-tête `Authorization`**.
- Pour un script : jamais dans un fichier, jamais dans un journal.
<div class="glossaire"><strong>XSS</strong> : Cross-Site Scripting, injection de script dans une page que verra un autre utilisateur.</div>

---

<!-- _class: exercise -->

## XIV. Exercices du chapitre 04

Énoncés et corrigés : [exercices 8 à 10](https://github.com/DiginamicAcademy/cours-securite-logicielle-python/blob/main/04-jwt.md#04-exercices).

- 8\. Une paire de clés hors du dépôt, puis la validation complétée et mesurée.
- 9\. Trois jetons fabriqués à la main, trois exceptions, trois messages.
- 10\. Le test de l'émetteur écrit avant le correctif, deux campagnes comparées.

---

<!-- _class: intercalaire -->
<!-- header: "05 - Autorisation et contrôle d'accès côté serveur" -->
<!-- _header: "" -->

# 05 - Autorisation et contrôle d'accès côté serveur




---

## I. Un jeton valide ne décide rien

![Le jeton établit l'identité, puis la décision d'accès rend 403 sur un rôle et 404 sur une ligne d'autrui](assets/deck/m7c05-deux-decisions.svg)

- L'authentification rend une identité, l'autorisation rend une décision.
- Une route ajoutée six mois plus tard hérite de la première et oublie la seconde.
- Le trou n'est pas la route mal écrite, c'est **celle qui n'a jamais reçu de contrôle**.

---

## II. Trois niveaux, trois questions

| Niveau | Question posée | Où il vit |
| --- | --- | --- |
| rôle | dans quelle famille de comptes ? | une colonne du compte |
| permission | quelle action m'est ouverte ? | une table compte-action |
| propriétaire | à qui appartient cette ligne ? | une colonne de la ressource |

- Un rôle réunit des permissions ; une permission nomme un geste sur une famille d'objets.
- Le socle stocke un `demandeur` en texte libre ; le propriétaire, c'est le compte connecté.

---

## III. RBAC et ABAC, sans la règle métier

| Contrôle | Ce sur quoi la décision se calcule |
| --- | --- |
| RBAC, contrôle fondé sur les rôles | un nom de rôle porté par le compte, comparé à une liste |
| ABAC, contrôle fondé sur les attributs | les attributs du compte, de la ressource et du contexte |

- Le RBAC suffit tant que la décision ne dépend pas de la ligne demandée.

---

## IV. La règle métier n'appartient à aucun des deux

- Un membre annule sa réservation jusqu'à 24 heures avant le début.
- Propriétaire, heure et existence de la ligne : elle vit dans la route, aucun rôle ne l'exprime.
- Son refus porte un code métier ; un `409` seul ne dit rien à un client.

```python
# app/main.py, route DELETE /reservations/{reservation_id}
debut = datetime.fromisoformat(reservation.debut)
if datetime.now(debut.tzinfo) > debut - timedelta(hours=24):
    raise ErreurAPI(
        409, "annulation_tardive", "Annulation possible 24 heures avant le début."
    )
```

```text
HTTP 409
{"code": "annulation_tardive", "message": "Annulation possible 24 heures avant le début."}
```

<!--
Faire nommer les trois choses que la règle vérifie et qu'aucun rôle n'exprime : le propriétaire, l'heure, l'existence de la ligne.
Demander au groupe pourquoi ce refus porte un code métier et pas un simple 403, et ce que le client fait de l'un et pas de l'autre.
Le piège est le fuseau de la date de début : comparée en heure locale, la même réservation est tardive ici et pas ailleurs.
-->

---

## V. Un seul point de contrôle, dans la signature

![La dépendance est appelée avant la route, et son refus empêche la route de s'exécuter](assets/deck/m7c05-dependance.svg)

- Une décision recopiée dans chaque route est une décision qu'une route oubliera.
- Fermer par défaut : une liste d'autorisation vide doit **refuser, jamais accepter**.

---

## VI. Une dépendance qui refuse par défaut

Dans `app/securite.py`, `Depends`, `Callable` et `Awaitable` étant importés :

```python
def require_role(*noms: str) -> Callable[..., Awaitable[Utilisateur]]:
    """Fabrique une dépendance qui n'ouvre l'accès qu'aux rôles nommés."""

    async def verificateur(
        utilisateur: Utilisateur = Depends(get_current_user),
    ) -> Utilisateur:
        if utilisateur.role not in noms:
            message = (
                "Rôle requis : " + ", ".join(noms)
                if noms
                else "Route non ouverte : aucun rôle autorisé."
            )
            raise ErreurAPI(403, "acces_refuse", message)
        return utilisateur

    return verificateur
```

- `not in`, jamais `in` : sans aucun nom de rôle, la route reste fermée.

```text
# un administrateur, sur require_role() sans argument
HTTP 403
{"code": "acces_refuse", "message": "Route non ouverte : aucun rôle autorisé."}
```

<!--
Faire lire la fabrique à l'envers : elle ne vérifie rien, elle rend une dépendance qui vérifiera.
Demander au groupe ce que protège un appel sans argument, et pourquoi la route reste fermée dans ce cas.
Le piège est d'écrire l'appartenance sans la négation : tout ce qui n'est pas nommé s'ouvre, et la faute ne se voit pas en relecture.
-->

---

## VII. La route déclare ce qu'elle attend

```python
# app/main.py
@app.post("/salles", status_code=201)
def cree_salle(
    corps: SalleCreate,
    utilisateur: Utilisateur = Depends(require_role("administrateur")),
    session: Session = Depends(get_session),
) -> Salle:
    """Crée une salle ; réservée au rôle administrateur."""
```

- Plus aucune comparaison de rôle dans le corps de la route.
- Trois appels la caractérisent, mesurés :

```text
# sans jeton
HTTP 401
{"code": "authentification_requise", "message": "Jeton absent ou invalide."}

# en membre
HTTP 403
{"code": "acces_refuse", "message": "Rôle requis : administrateur"}

# en administrateur
HTTP 201
{"nom": "Atelier 2", "capacite": 8, "id": 2}
```

<!--
Montrer la signature seule : plus une ligne de contrôle dans le corps, la décision vit dans les dépendances.
Faire relire les trois réponses mesurées et demander au groupe laquelle vient de l'absence de jeton, laquelle du rôle.
Le piège est d'attendre un refus d'autorisation pour un appelant sans jeton : le client reçoit 401 et va chercher un rôle qu'il n'a pas.
-->

---

## VIII. Quatre codes, quatre choses apprises

| Code | Situation | Ce qu'il apprend à celui qui essaie |
| --- | --- | --- |
| `401` | aucun jeton, ou jeton expiré | qu'il n'est pas identifié, rien de plus |
| `403` | identifié, rôle insuffisant | son compte est valide, la route existe |
| `404` | absente, ou pas la sienne | rien sur l'existence de la ressource |
| `409` | la règle métier refuse maintenant | l'objet existe, l'action est fermée |

- La ressource d'autrui rend `404` : un `403` en ferait un annuaire.

---

## IX. Filtrer la requête, pas la réponse

![La même liste par deux écritures : l'une garde le total d'avant le retrait, l'autre ne lit que les lignes autorisées](assets/deck/m7c05-filtre.svg)

- Même liste, et la fuite tient dans un entier : le compte des lignes interdites.
- Un filtre posé après lecture se défait à la première pagination.

---

## X. La fuite tient dans le total

```text
# filtre appliqué après lecture
{"total": 3, "items": ["alice@exemple.test", "alice@exemple.test"]}

# filtre appliqué dans la requête
{"total": 2, "items": ["alice@exemple.test", "alice@exemple.test"]}
```

- La donnée sensible n'est pas toujours la ligne : c'est parfois le compte des lignes.

---

## XI. La condition entre dans le `select`

```python
# app/main.py
requete = select(Reservation).where(Reservation.id == reservation_id)
if utilisateur.role != "administrateur":
    requete = requete.where(Reservation.demandeur == utilisateur.email)
reservation = session.exec(requete).first()
if reservation is None:
    raise ErreurAPI(404, "introuvable", "Réservation introuvable.")
```

- Rien n'existe **en mémoire** qui n'ait le droit d'être rendu.
- Deux gestes : la condition passe dans la requête, puis le test qui échoue sans elle.
- Mesuré, sur la réservation d'un autre compte :

```text
# en membre
HTTP 404
{"code": "introuvable", "message": "Réservation introuvable."}

# en administrateur, même identifiant
HTTP 200
{"id": 2, "demandeur": "bob@exemple.test", "salle_id": 1, "effectif": 2}
```

<!--
Comparer les deux réponses pour le même identifiant : absente pour le membre, rendue pour l'administrateur.
Demander au groupe ce qu'un filtre appliqué après la lecture aurait laissé fuir : la ligne existe en mémoire, et un contrôle oublié la rend.
Le piège est de filtrer la réponse et non la requête : les totaux, les compteurs et les journaux disent alors ce que la réponse cache.
-->

---

## XII. Le propriétaire vient du jeton, jamais du corps

```text
alice cree avec demandeur=bob@exemple.test : HTTP 201
  demandeur enregistre : bob@exemple.test
bob lit /reservations/1 : HTTP 200
bob annule /reservations/1 : HTTP 204
```

- `demandeur` est un champ du corps : `ReservationCreate` en hérite.
- Une route qui le recopie laisse chacun choisir son propriétaire.
- Le contrôle au niveau objet n'est pas forcé : la ligne est bien à Bob.
- Aucun filtre ne rattrape une donnée dont l'origine est fausse.

---

## XIII. Le serveur écrit ce qu'il ne reçoit pas

```python
# app/main.py, route POST /reservations
reservation = Reservation.model_validate(donnees)
reservation.demandeur = utilisateur.email
session.add(reservation)
```

- Une ligne, après la validation du corps et avant l'écriture.
- La valeur envoyée est ignorée, pas refusée : le client garde son 201.
- Le champ reste en lecture : c'est sa provenance qui change, pas son existence.

---

## XIV. Ce que le scénario rend après correction

```text
alice cree avec demandeur=bob@exemple.test : HTTP 201
  demandeur enregistre : alice@exemple.test
bob lit /reservations/1 : HTTP 404
bob annule /reservations/1 : HTTP 404
```

- Le 404 est la même réponse que pour une réservation qui n'existe pas.
- Un test qui pose une ligne au nom d'un autre l'écrit en base, pas par la route.

---

## XV. Toute colonne d'appartenance suit la même règle

- Chaque route prise seule est correcte : le défaut ne se lit pas route par route.
- `auteur`, `proprietaire`, `cree_par`, `compte_id` : le même défaut, autre nom.
- Une colonne qui décide d'un droit et figure au schéma d'entrée est une faille.

---

## XVI. La matrice est la spécification

| Route | membre, la sienne | membre, celle d'un autre | administrateur |
| --- | --- | --- | --- |
| `GET /salles` | `200` | `200` | `200` |
| `POST /salles` | `403` | `403` | `201` |
| `GET /reservations/{id}` | `200` | `404` | `200` |
| `DELETE /reservations/{id}` | `204` | `404` | `204` |

- Colonnes = situations, **pas rôles** : sinon la case ment.
- Chaque case porte un code, jamais un oui ou un non.
- Conditions initiales : annulation demandée plus de 24 heures avant le début.
- Le cas tardif n'ajoute pas de case : il change la condition de temps.

---

## XVII. Douze cases, douze tests

Dans `tests/test_matrice.py`, `MEMBRE`, `ADMIN`, `entetes` et `CORPS_SALLE` venant de `conftest` :

```python
@pytest.mark.parametrize(
    ("qui", "attendu"),
    [
        pytest.param(MEMBRE, 403, id="cree-salle-membre"),
        pytest.param(ADMIN, 201, id="cree-salle-administrateur"),
    ],
)
def test_matrice_de_droits(client, qui, attendu):
    reponse = client.post("/salles", headers=entetes(qui), json=CORPS_SALLE)
    assert reponse.status_code == attendu
```

```text
18 passed, 1 warning in 0.22s
```

- L'identifiant du cas reprend le nom de la case : un échec désigne une ligne du tableau.
- Douze cases de matrice, plus six autres cas dans le même projet.
- Une case sans test est une autorisation que personne n'a relue.
- Le nombre de tests doit égaler le nombre de cases : un compte vert seul ne vaut rien.
<div class="glossaire"><strong>pytest</strong> : outil de test Python : il découvre les fichiers test_*.py et exécute leurs fonctions.</div>

<!--
Faire lire le cas paramétré comme une ligne du tableau de la matrice : l'identifiant du cas porte le nom de la case.
Demander au groupe combien de tests devraient exister pour douze cases, et ce qu'un compte vert à onze dit du douzième.
Le piège est de se fier au nombre de tests affiché sans le rapprocher du nombre de cases : deux cas oubliés passent inaperçus.
-->

---

## XVIII. Un bouton masqué n'est pas un contrôle

![Le rôle se lit sur le compte en base, après vérification du jeton ; l'en-tête du client n'entre pas dans la décision](assets/deck/m7c05-role-lu-en-base.svg)

- Masquer un bouton retire une envie, **pas un chemin** : la route reste joignable.
- L'appel direct a le même chemin, le même corps, le même en-tête.
- Un rôle lu dans l'appel est un champ de formulaire, pas un contrôle.
- Le serveur décide, l'interface suggère, la matrice liste les décisions.

---

<!-- _class: exercise -->

## XIX. Exercices du chapitre 05

Énoncés et corrigés : [exercices 11 à 13](https://github.com/DiginamicAcademy/cours-securite-logicielle-python/blob/main/05-autorisation.md#05-exercices).

- 11\. La ligne de dépendance de trois routes, le code rendu à un membre sur la création de salle, et la route qu'un rôle seul ne protège pas.
- 12\. La route réécrite pour qu'un membre n'obtienne jamais la réservation d'un autre, le code rendu, et ce que la forme évite.
- 13\. Le test paramétré des douze cases, le compte que le rapport doit sélectionner, et ce qu'une case sans test laisse à la relecture.

---

## XX. Ce que vous savez de l'authentification

- Trois verbes distincts, un point de contrôle où le refus se décide.
- Un mot de passe se transforme, se compare, ne se relit jamais.
- Une session garde son état côté serveur ; un jeton le porte.
- Une autorisation se prend sur l'objet, dans la requête, case par case.

---

<!-- _class: intercalaire -->
<!-- header: "06 - OAuth2 : déléguer sans partager le mot de passe" -->
<!-- _header: "" -->

# 06 - OAuth2 : déléguer sans partager le mot de passe




---

## I. Un droit limité, sans le mot de passe

- Une application agit sur des données qu'elle n'héberge pas.
- Le droit porte sur un périmètre nommé et une durée limitée.
- Le mot de passe du propriétaire ne lui est jamais confié.
- Un formulaire qui collecte le mot de passe pour le renvoyer défait cela.

---

## II. Quatre rôles, et un seul secret

| Rôle | Ce qu'il possède | Ce qu'il ne voit jamais |
| --- | --- | --- |
| propriétaire de la ressource | le compte et les réservations | le jeton d'accès |
| client | l'application, enregistrée auprès du serveur | le mot de passe |
| serveur d'autorisation | les comptes, le consentement, les jetons | la ressource protégée |
| serveur de ressource | les données et la vérification du jeton | les identifiants du propriétaire |

- Trois objets circulent entre eux : le jeton, la portée, l'identifiant du client.

---

## III. Ce qui circule, et ce qui ne circule pas

![Le propriétaire, le client, le serveur d'autorisation et le serveur de ressource, et les messages échangés deux à deux](assets/deck/m7c06-quatre-roles.svg)

- Le mot de passe va du propriétaire au serveur d'autorisation, **jamais au client**.
- Un code, puis un jeton : c'est tout ce que le client reçoit.

---

## IV. Client public, client confidentiel

| | Client confidentiel | Client public |
| --- | --- | --- |
| ce qu'il garde | un secret que personne d'autre ne lit | rien |
| exemple | un service sur un serveur que l'on administre | mobile, bureau, page web |

- Un secret placé dans un client public est public le jour de la publication.
- Le mot client désigne l'application : un même client sert des milliers de propriétaires.
- Le confidentiel s'authentifie au point de jeton en `Authorization: Basic`.
- Le choix dépend du client, pas du flux : la même route accepte l'un, exige l'autre.

---

## V. Enregistrer un client, c'est déclarer quatre choses

- Un nom, et les adresses de retour autorisées.
- Les portées qu'il peut demander.
- Sa nature, publique ou confidentielle.
- `client_id` **ne prouve rien** : il désigne une déclaration déjà lue.

---

## VI. Le serveur de ressource ne lit plus une session

- Il lit un jeton, et décide seul de l'accepter.
- Un jeton accepté sans vérification rend l'autorisation au client.
- Un identifiant d'utilisateur dans le corps, à côté du jeton : même faute.

---

## VII. Une session se révoque, un jeton non

- Une session se révoque en supprimant une ligne : le serveur la relit.
- Un jeton se vérifie avec une clé, sans personne à interroger.
- Ce qu'il ne dit pas, révocation comprise, s'ajoute ailleurs.
- D'où une durée de vie courte, décidée à l'émission.

---

## VIII. Un code dans l'adresse, le jeton jamais

- Le client renvoie le navigateur vers le serveur d'autorisation.
- Ce qui revient par l'adresse est un code, à usage unique.
- L'échange se joue ensuite en direct, sans navigateur.

---

## IX. Six étapes, deux allers-retours

![h:460](assets/deck/m7c06-sequence-code.svg)

- Un seul des deux allers-retours passe par le navigateur.
- Le code seul ne suffit pas : sans le vérificateur, il n'ouvre rien.

---

## X. L'aller-retour par le navigateur

```text
GET https://as.exemple.invalid/authorize
    ?response_type=code
    &client_id=tableau-de-bord-labo
    &redirect_uri=https%3A%2F%2Fapp.exemple.invalid%2Fcallback
    &scope=salles%3Alire%20reservations%3Aecrire
    &state=etat-factice-0001
    &code_challenge=defi-factice-0001
    &code_challenge_method=S256

HTTP/1.1 302 Found
Location: https://app.exemple.invalid/callback?code=code-factice-0001&state=etat-factice-0001
```

- Les valeurs sont factices : `.invalid` ne résout nulle part.
- Le code est à usage unique, et sa valeur ne dit rien des droits qu'il ouvrira.

<!--
Suivre l'adresse dans l'ordre : le navigateur part, le fournisseur répond par une redirection, le code arrive à l'application.
Demander au groupe ce qui empêche un tiers de rejouer cette adresse, et quel paramètre le lui interdit.
Le piège est de prendre le code pour un jeton : il ne s'échange qu'une fois, contre un jeton, et seulement par le client qui l'a demandé.
-->

---

## XI. L'échange se joue sans navigateur

```text
POST https://as.exemple.invalid/token
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code
&code=code-factice-0001
&redirect_uri=https%3A%2F%2Fapp.exemple.invalid%2Fcallback
&client_id=tableau-de-bord-labo
&code_verifier=reservation-salle-atelier-2027-01-14-aB3xK9mQ2pL7
```

- `invalid_grant` : code inconnu, ou code déjà consommé.
- Un vérificateur ou une adresse de retour qui diffèrent : la même erreur.
- Réessayer sur cette erreur transforme un refus en boucle.
- Un client public n'authentifie rien ici : PKCE tient ce rôle.

<!--
Montrer que cette requête ne vient pas d'un navigateur : le corps est un formulaire, l'échange se fait entre serveurs.
Demander au groupe ce qui distingue un refus de la part du serveur d'une erreur de réseau, et pourquoi la réponse reste muette.
Le piège est de réessayer sur ce refus : le code est consommé, la boucle ne rendra jamais de jeton.
-->

---

## XII. Ce que le serveur rend

```json
{
  "access_token": "jeton-factice-0001",
  "token_type": "Bearer",
  "expires_in": 3600,
  "scope": "salles:lire reservations:ecrire"
}
```

- Une heure de vie : un jeton qui fuit cesse d'être utile vite.
- Le jeton de rafraîchissement survit, se range comme un secret et se révoque.

<!--
Faire nommer chaque champ de la réponse et ce qu'il engage : la durée, la portée, le type.
Demander au groupe ce que la durée annoncée garantit et ce qu'elle ne garantit pas : le serveur peut révoquer avant l'heure.
Le piège est de ranger le jeton d'accès dans un stockage lisible côté client : il vaut un mot de passe pendant toute sa vie.
-->

---

## XIII. Deux paramètres, deux attaques

| Paramètre | Étapes | Ce que son absence rend possible |
| --- | --- | --- |
| `redirect_uri` | 2, 4 et 5 | un code détourné vers un domaine que l'attaquant contrôle |
| `state` | 2 et 4 | une réponse non demandée, rattachée à la session d'un autre |

- L'adresse est comparée à celle enregistrée, caractère par caractère.
- Un chemin ajouté, une barre oblique finale, un sous-domaine de plus : refus.

---

## XIV. PKCE : le défi part, le vérificateur reste

![Le vérificateur reste chez le client, son empreinte part dans l'adresse, et le serveur recalcule l'empreinte à l'échange](assets/deck/m7c06-defi-verificateur.svg)

- Le défi est l'empreinte du vérificateur, et il voyage dans l'adresse.
- Un code intercepté reste inutilisable : il faudrait le vérificateur.

---

## XV. S256, jamais plain

```python
import base64
import hashlib

verificateur = "reservation-salle-atelier-2027-01-14-aB3xK9mQ2pL7"
empreinte = hashlib.sha256(verificateur.encode("ascii")).digest()
print(base64.urlsafe_b64encode(empreinte).rstrip(b"=").decode("ascii"))
# mf_CYAmYinvgcWV5WDrzMQKBHLVJTA7lcioYabUGbLs
```

- `plain` enverrait le vérificateur lui-même : PKCE n'apporterait plus rien.
- En production, il vient de `secrets.token_urlsafe`, pas d'un générateur ordinaire.
- RFC 9700 demande PKCE en `S256` pour tous les clients, publics comme confidentiels.

<!--
Faire recalculer l'empreinte devant le groupe et comparer à la valeur affichée en commentaire.
Demander au groupe ce que la variante non transformée enverrait sur le réseau, et ce qu'il resterait à intercepter.
Le piège est de tirer le vérificateur avec le générateur ordinaire : la valeur se prédit, et le défi ne protège plus rien.
-->

---

## XVI. Un service n'a personne à faire consentir

```text
POST https://as.exemple.invalid/token
Authorization: Basic <identifiant et secret du client, encodés>
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials
&scope=reservations%3Alire
```

- Tâche de nuit, API à API, supervision : le client **parle pour lui-même**.
- Ni adresse de retour, ni état, ni code, ni défi : il ne reste que le secret du client.

<!--
Faire constater tout ce qui manque à cette requête par rapport à la précédente : pas de navigateur, donc pas de retour ni de code.
Demander au groupe qui est le sujet quand un service demande un jeton pour lui-même, et ce que la trace peut nommer.
Le piège est de distribuer le secret du client à une application mobile : il y est lisible, et le client devient public sans le dire.
-->

---

## XVII. Le jeton ne représente personne

```json
{
  "access_token": "jeton-factice-0002",
  "token_type": "Bearer",
  "expires_in": 3600,
  "scope": "reservations:lire"
}
```

- Aucun `sub`, aucun nom : il dit un droit, rien de la personne.
- Pas de jeton de rafraîchissement : le client a déjà de quoi en redemander.
- Le journal ne peut nommer que le client, et cette trace est souvent la seule.

<!--
Faire lire l'absence : pas de sujet, pas de nom, donc aucune personne derrière ce jeton.
Demander au groupe ce qu'une revue peut conclure le lendemain d'un incident, et pourquoi la trace du client devient la pièce principale.
Le piège est d'ajouter un sujet au jeton de service pour le rendre plus complet : on invente alors un porteur qui n'existe pas.
-->

---

## XVIII. Le piège : représenter une personne

- Le journal ne nomme plus que le service, jamais qui a demandé quoi.
- Le contrôle de propriété perd son sujet.
- Une action imputée à quelqu'un passe par le flux par code, même sans navigateur.

---

## XIX. Le secret du client est son identité

- Qui le lit se fait passer pour le service jusqu'au remplacement.
- Il vit dans l'environnement, **jamais dans un fichier versionné**.
- Il se remplace en deux temps, puis sa fuite se révoque immédiatement.

---

## XX. Deux flux qu'on n'écrit plus

| Flux | Ce qu'il faisait | Aujourd'hui |
| --- | --- | --- |
| implicite | le jeton revenait dans le fragment de l'adresse | RFC 9700 : ne plus employer |
| mot de passe | l'application collectait le mot de passe | RFC 9700 : interdit |

- Le premier faisait traverser le jeton par le navigateur et ses journaux.
- Le second défait ce que le protocole existe pour obtenir.
- Un fournisseur qui annonce encore les deux se lit avec cette grille.

---

## XXI. La règle qui reste

![L'arbre de décision : une personne à faire consentir ou non, et les deux flux autorisés](assets/deck/m7c06-deux-flux.svg)

- Sans personne à faire consentir : client credentials.
- Avec une personne : flux par code avec PKCE.

---

## XXII. Une portée nomme ce qu'un jeton autorise

- Une liste de mots séparés par des espaces : `salles:lire reservations:ecrire`.
- Le client la demande, le serveur d'autorisation peut la réduire.
- Le client lit la portée du jeton rendu, **jamais celle qu'il a envoyée**.

---

## XXIII. Chaque route nomme sa portée

| Route | Portée exigée | Route | Portée exigée |
| --- | --- | --- | --- |
| `GET /salles` | `salles:lire` | `POST /reservations` | `reservations:ecrire` |
| `POST /salles` | `salles:ecrire` | `GET /reservations/{id}` | `reservations:lire` |
| `GET /salles/{id}/reservations` | `salles:lire` et `reservations:lire` | `DELETE /reservations/{id}` | `reservations:annuler` |

- Le serveur refuse quand le jeton ne porte pas la portée de la route.

---

## XXIV. Une portée n'est pas un rôle

| | Rôle | Portée |
| --- | --- | --- |
| ce qu'il dit | ce que la personne peut faire ici | ce qu'un tiers peut faire pour elle |
| qui le porte | le compte, dans l'application | le jeton, chez le client |
| ce qui le contrôle | la décision de vos routes | la vérification du jeton |

- Les deux se vérifient, et le refus tombe au premier défaut.

---

## XXV. Une portée large ne protège pas mieux

- Un jeton large circule dans le même en-tête qu'un jeton étroit.
- Le jour où il fuit, l'un annule les réservations d'autrui, l'autre lit un catalogue.
- La portée ne réduit pas la probabilité d'une fuite, elle en réduit le prix.

---

## XXVI. Bearer : quiconque le détient s'en sert

- `Authorization: Bearer <jeton>`, selon RFC 6750 : **aucune preuve de possession**.
- Rien ne distingue le client légitime de celui qui a recopié la valeur.
- Un jeton en porteur se traite comme un mot de passe qui aurait une date de fin.

---

## XXVII. Jamais dans une adresse

- Le journal d'accès du serveur, et celui du mandataire.
- L'historique du navigateur, et l'en-tête `Referer` des ressources voisines.
- Le seul transport acceptable : **l'en-tête**, sur une connexion TLS.

> Un jeton qui a pu passer par une adresse se révoque : il ne se nettoie pas.

---

## XXVIII. Vérifier un jeton, dans l'ordre

![Les quatre contrôles successifs du serveur de ressource, de l'émetteur à la portée exigée](assets/deck/m7c06-verification-jeton.svg)

- L'audience passe avant la portée : un jeton émis pour une autre API est hors sujet.
- Signature ou introspection selon le fournisseur : la décision est la même.

---

## XXIX. Ce qu'un journal doit garder

- Le client, la portée accordée, la route et le code rendu instruisent un incident.
- La valeur du jeton, jamais : un journal se lit, s'exporte et se conserve.
- Il vit plus longtemps que le jeton qu'il recopie.

---

## XXX. Un jeton d'accès ne dit pas qui

- Aucune identité normalisée : rien n'y nomme la personne.
- Il porte un droit : agir sur telle ressource, jusqu'à telle heure.
- Une application qui affiche un prénom à partir d'un jeton d'accès le devine.

---

## XXXI. Se connecter avec, c'est OIDC

- OIDC reprend les mêmes rôles et le même flux par code avec PKCE.
- Il ajoute un `id_token`, JWT signé : `iss`, `sub`, `aud`, `exp`.
- Il publie un document de découverte et un point d'accès `userinfo`.
<div class="glossaire"><strong>JWT</strong> : JSON Web Token, jeton signé qui porte des revendications, vérifiable sans consulter de base.</div>

---

## XXXII. Le compte local reste la référence

- On relie le `sub` reçu à une ligne, **jamais l'adresse électronique**, qui change.
- On garde le `sub`, l'émetteur et les dates ; le profil se redemande.
- Recopier le profil, c'est tenir une seconde base que personne ne met à jour.

---

## XXXIII. Une révocation ne remonte pas

- L'application l'apprend au premier jeton refusé, jamais avant.
- Le compte local reste, avec ses droits et sa politique.
- D'où une décision à prendre : ce que vaut un compte local sans fournisseur.

---

## XXXIV. Trois mécanismes, trois situations

| Mécanisme | Pour quoi | Ce qui le porte |
| --- | --- | --- |
| session | un navigateur servi par l'application | un cookie, un état côté serveur |
| jeton signé | une API sans navigateur | une signature, une expiration |
| délégation OAuth2 et OIDC | un tiers détient déjà l'identité | un `id_token`, un `sub` |

- Choisir la délégation quand la session suffit ajoute une dépendance à chaque connexion.
<div class="glossaire"><strong>OIDC</strong> : OpenID Connect, couche d'identité bâtie sur OAuth 2 qui authentifie un utilisateur.</div>

---

<!-- _class: exercise -->

## XXXV. Exercice du chapitre 06

Énoncé et corrigé : [exercice 14](https://github.com/DiginamicAcademy/cours-securite-logicielle-python/blob/main/06-oauth2.md#06-exercices).

- 14\. Sept paramètres replacés sur la séquence avec l'attaque que chacun empêche, celui qui ne traverse jamais le navigateur, le client sans navigateur, et ce que le jeton obtenu ne prouve pas.

---

<!-- _class: intercalaire -->
<!-- header: "07 - OpenID Connect : lire les notions et un jeu de jetons" -->
<!-- _header: "" -->

# 07 - OpenID Connect : lire les notions et un jeu de jetons




---

## I. Deux questions, deux protocoles

![OAuth 2.0 délègue un droit par le flux par code ; OIDC s'ajoute au même flux pour établir une identité signée](assets/deck/m7c07-couches.svg)

- OAuth 2.0 répond d'un droit : ce client peut faire ceci, et pour combien de temps.
- Il ne dit pas qui est la personne, et ce silence est un choix du protocole.
- La route maison qui rendait un profil n'est pas signée : TLS protège le transport.

---

## II. Ce qu'OIDC ajoute au flux existant

| Ce qu'OAuth 2.0 fournit | Ce qu'OIDC ajoute |
| --- | --- |
| le flux par code, le code intermédiaire | le scope `openid`, qui déclenche tout le reste |
| le jeton d'accès et sa portée | le jeton d'identité, signé, destiné au client |
| le jeton de rafraîchissement | des claims normalisés : `sub`, `email`, `email_verified` |
| les protections `state` et PKCE | un point de terminaison UserInfo, une règle de validation |

Le nombre d'objets à vérifier passe de un à deux, et leurs destinataires diffèrent.

---

## III. Trois rôles nommés par la spécification

| Rôle | Qui c'est |
| --- | --- |
| OpenID Provider | le fournisseur, qui authentifie et qui signe |
| Relying Party | votre application, qui s'appuie sur cette authentification |
| End-User | la personne, dans les textes normatifs |

Un réglage cherché sous client se trouve sous application, et l'inverse est vrai.

---

## IV. Le scope commande le contenu de la réponse

| Portée demandée | Ce qu'elle ajoute au jeton d'identité |
| --- | --- |
| `openid` | le jeton lui-même, réduit à `iss`, `sub`, `aud`, `exp`, `iat` |
| `profile` | les claims d'état civil, dont le nom affichable |
| `email` | `email` et `email_verified` |
| `address` | le claim d'adresse, sous forme structurée |

Un écran qui affiche un bonjour sans nom n'a pas un problème de validation : son scope est incomplet.

---

## V. Le document de découverte

```json
{
  "issuer": "https://fournisseur.exemple.test",
  "authorization_endpoint": "https://fournisseur.exemple.test/authorize",
  "token_endpoint": "https://fournisseur.exemple.test/token",
  "userinfo_endpoint": "https://fournisseur.exemple.test/userinfo",
  "jwks_uri": "https://fournisseur.exemple.test/jwks.json",
  "scopes_supported": ["openid", "profile", "email"],
  "id_token_signing_alg_values_supported": ["RS256"]
}
```

- `/.well-known/openid-configuration`, à la racine de l'émetteur.
- Il se relit au démarrage ou à intervalle long, jamais à chaque requête.

<!--
Faire pointer chaque adresse du document sur l'étape correspondante du parcours : autorisation, jeton, clés.
Demander au groupe ce que la liste des clés apporte qu'une clé recopiée dans la configuration n'apporte pas.
Le piège est de relire ce document à chaque requête : il devient une dépendance de disponibilité, et sa panne ferme l'application.
-->

---

## VI. Ce que chaque clé remplace dans le code

| Clé | Ce qu'elle remplace |
| --- | --- |
| `authorization_endpoint` | l'adresse de redirection écrite à la main |
| `token_endpoint` | l'adresse d'échange du code contre des jetons |
| `userinfo_endpoint` | la route maison qui rendait un profil |
| `jwks_uri` | la clé publique recopiée dans un fichier de configuration |

Lire le document plutôt que le supposer : c'est ce qui survit à un déménagement.

---

## VII. Ce qui trompe dans la comparaison de l'émetteur

| Ce qu'on compare | Ce que cela laisse passer |
| --- | --- |
| la chaîne entière, barre oblique finale comprise | rien, et c'est la seule comparaison correcte |
| un préfixe du domaine attendu | une chaîne où ce domaine n'est que le début d'un autre |
| l'émetteur lu dans le jeton reçu | n'importe quel fournisseur qui se présente |

Le document de découverte est public : il est un index, **pas une preuve**.

---

## VIII. Trois jetons, trois destinataires

![Le jeton d'identité s'adresse au client, le jeton d'accès à l'API, le jeton de rafraîchissement au point de terminaison de jeton](assets/deck/m7c07-trois-jetons.svg)

- Le jeton d'identité dit ce que le fournisseur affirme, et s'adresse au client.
- Le jeton d'accès dit ce que l'API accepte, et se présente au serveur de ressource.
- Le jeton de rafraîchissement est opaque : on l'échange, on ne le lit pas.
- Un rafraîchissement réemployé signale une copie : la famille se révoque.

---

## IX. Le jeton d'identité du jeu

```json
{"alg": "RS256", "typ": "JWT", "kid": "labo-2027-01"}
```

```json
{"iss": "https://fournisseur.exemple.test", "sub": "u-8f3a21",
 "aud": "api-reservation-labo", "exp": 1796891131, "iat": 1796890831,
 "nonce": "n-4c1d9e", "email": "camille.dupont@exemple.test"}
```

- `aud` porte l'identifiant du client, **pas celui de l'API**.
- Une API qui accepterait ce jeton accepterait un titre émis pour un autre.
- Il arrive avec la réponse ; `userinfo` sert à relire un profil plus tard.

---

## X. Qui, et pour qui

| Claim | Valeur du jeu | Ce qu'il établit |
| --- | --- | --- |
| `iss` | `https://fournisseur.exemple.test` | qui a émis le jeton |
| `sub` | `u-8f3a21` | qui est la personne, chez cet émetteur |
| `aud` | `api-reservation-labo` | à qui le jeton est destiné |
| `email` | `camille.dupont@exemple.test` | claim de profil, présent par le scope demandé |

`sub` est opaque : rien ne s'en extrait, et il ne vaut que chez cet émetteur.

---

## XI. Quand, et une seule fois

| Claim | Valeur du jeu | Ce qu'il établit |
| --- | --- | --- |
| `exp` | `1796891131` | instant après lequel il ne vaut plus rien |
| `iat` | `1796890831` | instant d'émission |
| `auth_time` | `1796890819` | quand la personne s'est authentifiée |
| `nonce` | `n-4c1d9e` | valeur envoyée avant la redirection |

`exp` et `iat` comptent en secondes depuis l'époque Unix ; `nonce` ferme le rejeu d'une réponse capturée.

---

## XII. Le jeton d'accès n'est pas une pièce d'identité

```json
{"iss": "https://fournisseur.exemple.test", "sub": "u-8f3a21",
 "aud": "api-reservation", "exp": 1796890891, "iat": 1796890831,
 "scope": "reservations:lire reservations:ecrire"}
```

- Même `sub`, autre `aud` : l'API le valide pour elle, avec sa propre audience.
- Rien à y lire pour composer un écran : ni `email`, ni nom.
- Opaque, il ne se décode pas du tout, et c'est un cas normal.

> Un jeton d'accès n'est pas une pièce d'identité.

---

## XIII. Valider, c'est refuser dans l'ordre

![Quatre refus successifs : la signature par la clé du kid, l'émetteur, l'audience, l'expiration](assets/deck/m7c07-validation.svg)

- On refuse d'abord ce qui est faux, ensuite ce qui vise un autre, enfin ce qui est périmé.
- Décoder **n'est pas valider** : décoder, n'importe qui le fait sans clé.

---

## XIV. L'appel de validation

```python
import jwt

charge = jwt.decode(
    jeton_identite,
    cle_publique,                      # PEM lue dans le JWKS, sélectionnée par kid
    algorithms=["RS256"],
    audience="api-reservation-labo",
    issuer="https://fournisseur.exemple.test",
    options={"require": ["iss", "sub", "aud", "exp", "iat"]},
)
```

- `algorithms` est une liste fermée décidée par l'appelant, jamais par l'en-tête reçu.
- `require` impose les claims sans lesquels la décision n'a pas de sens.

<!--
Montrer que la clé vient de la liste publiée par le fournisseur et se choisit par identifiant : il peut tourner sa clé sans prévenir.
Demander au groupe ce qui se passe si l'en-tête annonce un algorithme que la liste fermée n'accepte pas.
Le piège est de laisser le décodeur choisir l'algorithme dans l'en-tête : un jeton non signé, ou signé avec la clé publique, passe alors.
-->

---

## XV. La clé se choisit par le `kid`

![Un kid publié donne la clé de signature ; un kid inconnu déclenche une seule relecture du JWKS, puis un refus](assets/deck/m7c07-kid.svg)

- Le module `n` et l'exposant `e` du JWKS suffisent à reconstruire la clé publique.
- Essayer les clés l'une après l'autre accepte un jeton dont on ignore le signataire.

---

## XVI. Cinq refus mesurés

| Ce qu'on présente | Exception | Message rendu | Ce qu'on présente | Exception | Message rendu |
| --- | --- | --- | --- | --- | --- |
| l'audience d'une autre API | `InvalidAudienceError` | `Audience doesn't match` | une liste qui ne contient pas `RS256` | `InvalidAlgorithmError` | `The specified alg value is not allowed` |
| un jeton expiré | `ExpiredSignatureError` | `Signature has expired` | un autre émetteur | `InvalidIssuerError` | `Invalid issuer` |
| une autre clé de signature | `InvalidSignatureError` | `Signature verification failed` |  |  |  |

- Un jeton sans `exp` est accepté par défaut, et `require` le refuse alors.
- `leeway` absorbe la dérive d'horloge entre le fournisseur et vous, une minute au plus.

---

## XVII. Ce que la validation n'établit pas

| Ce qu'elle établit | Ce qu'elle n'établit pas |
| --- | --- |
| le jeton vient de l'émetteur attendu | que la personne se soit authentifiée à cet instant |
| il est destiné à votre client | que son compte soit encore actif chez le fournisseur |
| il n'a pas été modifié en route | qu'il puisse encore être révoqué |
| il n'est pas périmé | que ses claims de profil soient à jour |

---

## XVIII. Trois cas que la validation ne couvre pas

- Un claim absent se traite comme un écran dégradé, **jamais comme une valeur de repli**.
- Ce qu'on ne peut pas vérifier sans le fournisseur se dit, il ne se tait pas.
- Chiffré en plus d'être signé, un jeton illisible n'est pas un jeton invalide.
- La validation se fait côté serveur : un contrôle dans la page ne protège rien.

---

## XIX. `sub` comme clé stable

| Ce qu'on prend pour clé | Ce qui tient | Ce qui casse |
| --- | --- | --- |
| `email` | la lecture rapide | un changement d'adresse, une réattribution |
| `sub` seul | la lecture rapide | deux fournisseurs, deux personnes confondues |
| `(fournisseur, sub)` | le cycle de vie complet | rien, à condition de le contraindre en base |

- Les claims ne se recopient pas dans le modèle : on garde la clé, pas la fiche.
- Le jeton identifie, il n'autorise rien : les droits restent dans votre base.

---

<!-- _class: exercise -->

## XX. Exercices du chapitre 07

Énoncés et corrigés : [exercices 15 et 16](https://github.com/DiginamicAcademy/cours-securite-logicielle-python/blob/main/07-oidc.md#07-exercices).

- 15\. Trois objets nommés et destinés, et ce que le jeton d'accès ne porte pas.
- 16\. L'appel de validation, une exception par jeton, la réponse à une expiration.

---

<!-- _class: intercalaire -->
<!-- header: "08 - Chiffrement et protection des données" -->
<!-- _header: "" -->

# 08 - Chiffrement et protection des données




---

## I. Trois propriétés à ne pas confondre

Demander un champ chiffré contient trois besoins, que le même mécanisme ne couvre pas toujours.

| Propriété | La question qu'elle tranche | Ce qui la détruit |
| --- | --- | --- |
| Confidentialité | qui peut lire cette valeur | une lecture par qui n'a pas la clé |
| Intégrité | la valeur reçue est-elle celle écrite | une modification qui ne se voit pas |
| Authenticité | qui a produit cette valeur | une valeur fabriquée par un autre porteur de clé |

---

## II. Nommer le besoin avant de choisir l'outil

| Champ de la fiche | Ce qu'on veut | Ce que ça impose |
| --- | --- | --- |
| le téléphone | qu'une copie de la base ne le livre pas | confidentialité, puis intégrité |
| le fichier de configuration | voir s'il a bougé | intégrité seule |
| la notification d'un partenaire | savoir qui l'a écrite | authenticité seule |

- Une somme de contrôle à côté de la donnée protège d'une corruption, pas d'une réécriture.
- Trois partenaires qui partagent une clé peuvent tous produire un message authentique.

---

## III. Ce que le chiffrement ne couvre pas

- Il protège d'un lecteur sans la clé, **pas d'un lecteur autorisé**.
- L'application déchiffre pour servir : une route bavarde rend le clair.
- Une base chiffrée ne protège rien si la valeur traverse un journal en clair.

---

## IV. Deux familles de clés, un seul critère

![h:220](assets/svg/cle-partagee-cle-paire.svg)

- Une clé partagée suffit quand le partage est clos : le même secret des deux côtés.
- Quatre partenaires qui doivent se lire réclament six clés, et six façons d'en perdre une.
- Une paire de clés sert à deux choses qu'on confond : signer, et convenir d'une clé.
- L'asymétrie est lente : elle transporte la clé, le volume part en symétrique.

---

## V. Signer n'est pas chiffrer

| Usage | Ce qui produit | Ce qui vérifie |
| --- | --- | --- |
| Confidentialité | la clé publique du destinataire | sa clé privée |
| Signature | la clé privée de l'émetteur | sa clé publique |

- Chiffrer avec sa propre clé privée ne protège rien : la clé publique est publique.
- Une signature couvre l'empreinte du message, ce qui rend le moindre octet engageant.

---

## VI. Un mode authentifié, et pourquoi

- Un chiffré qui change sans prévenir laisse l'application servir une valeur fausse.
- Le mode joint au chiffre une étiquette calculée avec la clé, et la recalcule à la lecture.
- Une somme de contrôle se refait sans la clé ; une étiquette, non.

---

## VII. Ce qu'on écrit : le chiffrement

```python
# app/securite/champs.py
import os

from cryptography.hazmat.primitives.ciphers.aead import AESGCM

TAILLE_NONCE = 12


def chiffrer(cle: bytes, clair: str) -> bytes:
    """Rend le nonce suivi du chiffre, en une seule valeur stockable."""
    nonce = os.urandom(TAILLE_NONCE)
    return nonce + AESGCM(cle).encrypt(nonce, clair.encode("utf-8"), None)
```

- Le nonce est tiré à chaque écriture ; la bibliothèque refuse `None`.

<!--
Faire nommer les trois entrées du chiffrement : la clé, le nonce, le clair.
Demander au groupe ce qui se passe si le nonce est réutilisé avec la même clé, et pourquoi la réponse tient en un mot.
Le piège est d'écrire la clé dans le module, ou de la dériver du nom de l'application : elle se lit alors dans le dépôt.
-->

---

## VIII. Ce qu'on écrit : la relecture

```python
# app/securite/champs.py, la suite du même module


def dechiffrer(cle: bytes, enveloppe: bytes) -> str:
    """Rend le clair, ou lève InvalidTag si la clé ou l'enveloppe ont bougé."""
    nonce, chiffre = enveloppe[:TAILLE_NONCE], enveloppe[TAILLE_NONCE:]
    return AESGCM(cle).decrypt(nonce, chiffre, None).decode("utf-8")
```

- L'enveloppe suffit à elle seule : elle porte le nonce et le chiffre, rien d'autre.
- Le modèle stocke `bytes`, jamais le clair : rien ne peut le servir par distraction.

<!--
Faire découper l'enveloppe à voix haute : les premiers octets pour le nonce, le reste pour le chiffré.
Demander au groupe ce que lève la relecture quand un seul octet a bougé, et ce que la route doit en faire.
Le piège est d'avaler l'erreur d'intégrité pour rendre une chaîne vide : une altération du disque passe alors pour une donnée absente.
-->

---

## IX. L'enveloppe rangée en base

![h:120](assets/deck/m7c08-enveloppe.svg)

```
clé           : 32 octets
enveloppe     : 45 octets
nonce         : 3e087fc81f3dfc195a2bccbb
chiffre       : 1cfe2f90c917f74a146f05e4b068a84d7a8d4224b0b4c2f828838a3ab1f0d2c9cc
relecture     : +33 6 12 34 56 78
autre clé     : refus, InvalidTag
octet modifié : refus, InvalidTag
```

- 45 octets pour 17 de donnée, dont 28 pour le nonce et l'étiquette.

<!--
Faire compter les octets avec le groupe : douze de nonce, seize d'étiquette, le reste de chiffré.
Demander à quoi tient l'étiquette et ce qu'elle prouve, puis ce que le chiffrement ne protège pas.
Le piège est de croire le chiffrement suffisant : la clé rangée dans le même dépôt rend l'enveloppe lisible.
-->

---

## X. Le nonce, jamais deux fois sous une clé

![h:280](assets/deck/m7c08-nonce.svg)

- Le nonce n'est pas secret, il se range en clair, mais il ne se répète jamais.
- La répétition **ne lève aucune erreur** : deux clairs deviennent lisibles l'un par l'autre.
- Il se tire par `os.urandom`, jamais par un compteur qui repart de zéro au redémarrage.

---

## XI. Le troisième argument de l'appel

- Des données associées ne sont pas chiffrées, mais entrent dans le calcul de l'étiquette.
- Passer l'identifiant de ligne lie le chiffré à son contexte : le recopier échoue.
- Elles doivent être reconstituables au déchiffrement, sinon le champ devient illisible.

---

## XII. TLS s'arrête à la porte du serveur

| Ce que TLS couvre | Ce qu'il ne couvre pas |
| --- | --- |
| la lecture du trafic sur le réseau | la lecture du fichier de base |
| la modification pendant le transport | la modification en base |
| l'identité du serveur | la lecture d'une sauvegarde ou d'un export |

Un répartiteur qui termine TLS fait reprendre le trafic en clair à l'intérieur : **le périmètre se déplace**.

---

## XIII. Où le clair subsiste

![h:230](assets/deck/m7c08-perimetre-tls.svg)

- La colonne, puis les copies : sauvegardes et répliques produites par le même geste.
- Les journaux et les messages d'erreur recopient souvent ce qu'on ne voulait pas ranger.
- Les exports et les fichiers de travail, ceux qu'un service produit pour un partenaire.

---

## XIV. Une clé se génère, se range, et survit aux redémarrages

- Elle se tire par la bibliothèque, jamais d'un mot de passe ni d'un fichier.
- Elle ne vit ni dans le dépôt, ni dans la base qu'elle protège, ni avec la sauvegarde.
- Tirée au démarrage, elle est perdue au redéploiement.

---

## XV. Le chiffré porte la version de sa clé

```python
# app/securite/champs.py, le trousseau de versions
def chiffrer(trousseau: dict[int, bytes], clair: str) -> bytes:
    """Chiffre avec la version de clé la plus récente du trousseau."""
    version = max(trousseau)
    nonce = os.urandom(TAILLE_NONCE)
    chiffre = AESGCM(trousseau[version]).encrypt(nonce, clair.encode("utf-8"), None)
    return bytes([version]) + nonce + chiffre


def dechiffrer(trousseau: dict[int, bytes], enveloppe: bytes) -> str:
    """Rend le clair en choisissant la clé par la version de l'enveloppe."""
    version = enveloppe[0]
    nonce = enveloppe[1 : 1 + TAILLE_NONCE]
    chiffre = enveloppe[1 + TAILLE_NONCE :]
    return AESGCM(trousseau[version]).decrypt(nonce, chiffre, None).decode("utf-8")
```

- Un octet de version devant le nonce : le trousseau le traduit en clé réelle.
- Ces deux fonctions remplacent celles de la section III, dans le même fichier.
- Garder les deux, c'est la seconde qui écrase, et un `TypeError` aux anciens appels.

<!--
Faire comparer ces deux fonctions avec celles de la section III : mêmes noms, une entrée de plus.
Demander au groupe comment on relit une valeur écrite avec l'ancienne clé, et jusqu'à quand on garde celle-ci.
Le piège est de retirer l'ancienne clé au soir de la rotation : les enveloppes déjà en base deviennent illisibles, sans erreur au déploiement.
-->

---

## XVI. Faire tourner sans réécrire d'un coup

![h:240](assets/deck/m7c08-rotation.svg)

```
versions en base  : [1, 1, 1]
relecture v1      : ['+33 6 12 34 56 78', '+33 6 98 76 54 32', '+33 7 00 11 22 33']
après ajout de v2 : ['+33 6 12 34 56 78', '+33 6 98 76 54 32', '+33 7 00 11 22 33']
versions en base  : [2, 2, 2]
```

- Trois gestes dans l'ordre : la version entre, les lignes se réécrivent, l'ancienne sort.

---

## XVII. Ce qu'une rotation ne répare pas

- Si la clé a fuité, tout ce qu'elle a chiffré est à considérer **comme lu**.
- Deux versions suffisent : celle qui chiffre et celle qui déchiffre encore.
- Une colonne `cle_id` à côté du chiffré permet de compter ce qui reste à migrer.

---

## XVIII. Hacher n'est pas chiffrer

|  | Hachage | Chiffrement |
| --- | --- | --- |
| Réversible | non | oui, avec la clé |
| Clé | aucune pour vérifier | indispensable |
| Usage | vérifier un mot de passe | restituer un numéro, une adresse |
| Erreur coûteuse | hacher un champ qu'on doit réafficher | chiffrer une colonne de mots de passe |

- Hacher avec la bonne fonction mais trop vite : l'appel est correct, la base reste lisible.

> Un mot de passe se hache ; le reste se chiffre, **avec une clé rangée ailleurs**.

---

## XIX. Chercher dans une colonne chiffrée

- Une condition d'égalité ne trouve rien : deux chiffrés de la même valeur diffèrent.
- L'index aveugle est un HMAC de la valeur normalisée, avec une clé distincte.
- Il révèle seulement quels enregistrements se ressemblent.

---

<!-- _class: exercise -->

## XX. Exercices du chapitre 08

Énoncés et corrigés : [exercices 17 et 18](https://github.com/DiginamicAcademy/cours-securite-logicielle-python/blob/main/08-chiffrement-donnees.md#08-exercices).

- 17\. La paire `chiffrer` et `dechiffrer`, la taille de l'enveloppe d'un numéro de 17 caractères décomposée, et le test qui refuse une autre clé.
- 18\. Un octet changé dans les deux chiffrés, ce que chacun rend au déchiffrement, et ce que l'application fait de l'exception.

---

<!-- _class: intercalaire -->
<!-- header: "09 - Secrets, clés et configuration sensible" -->
<!-- _header: "" -->

# 09 - Secrets, clés et configuration sensible




---

## I. Le coût de la fuite décide de la catégorie

| Catégorie | Exemple dans l'API | Qui la lit | Traitement |
| --- | --- | --- | --- |
| Configuration | `duree_jeton_minutes`, adresse de la base | le développeur, en clair | un fichier par environnement, versionné en exemple |
| Donnée sensible | nom du demandeur, effectif | le service, pour répondre | base, minimisation, chiffrement au repos |
| Secret | clé de signature, clé de chiffrement | personne | hors du dépôt, permissions, rotation |

Si publier la valeur oblige à changer autre chose qu'un fichier, **c'est un secret**.

---

## II. Un type qui retire la valeur des traces

```python
from pydantic import SecretStr
from pydantic_settings import BaseSettings, SettingsConfigDict


class Reglages(BaseSettings):
    """Réglages de l'application, construits une fois au démarrage."""

    model_config = SettingsConfigDict(env_file=".env", extra="forbid")

    base_url: str = "sqlite:///reservations.db"
    cle_signature: SecretStr
    cle_signature_precedente: SecretStr | None = None
    duree_jeton_minutes: int = 30
```

Extrait contigu de l'impression de l'objet, obtenu tel quel :

```text
cle_signature=SecretStr('**********') cle_signature_precedente=None
```

- La valeur reste en clair en mémoire, `get_secret_value()` la rend à qui la demande.
- Ce qui est garanti : aucun `print`, aucun `repr`, aucun message de validation ne la sort.

<!--
Montrer l'impression réelle de l'objet, puis faire chercher où la valeur reste accessible.
Demander au groupe ce que ce type empêche exactement, et ce qu'il n'empêche pas : la valeur circule en clair en mémoire.
Le piège est de le croire protecteur partout : la lecture explicite remet le secret dans une chaîne ordinaire, et cette chaîne se journalise.
-->

---

## III. Un fichier d'environnement protège d'un dépôt, pas d'un poste

| Ce qu'il protège | Ce qu'il ne donne pas |
| --- | --- |
| la valeur, hors du code et de l'historique | un contenu en clair sur le disque |
| le dépôt publié, cloné et relu sans la clé | une trace de qui l'a lu, ni quand |
| à une condition stricte : jamais indexé | une expiration, un remplacement centralisé |

Trois conditions le rendent tenable : non versionné, permissions fermées, aucune autre porte de sortie.

---

## IV. `.env.example` documente des noms, et rien d'autre

```ini
# .env.example, valeurs à produire sur la machine
BASE_URL=sqlite:///reservations.db
DUREE_JETON_MINUTES=30
# au moins 32 caractères, produite par secrets.token_urlsafe(32)
CLE_SIGNATURE=
CLE_CHIFFREMENT=
```

- Une valeur de configuration s'écrit avec son défaut : elle est publique.
- Une ligne de secret reste vide, ou porte une valeur manifestement inutilisable.

<!--
Faire lire le fichier comme une documentation : des noms, des défauts publics, et des lignes vides.
Demander au groupe ce que coûte un secret écrit dans ce fichier une fois poussé, même retiré au commit suivant.
Le piège est de remplir une ligne pour que le projet démarre : la valeur devient le secret de tout le monde, et personne ne la change.
-->

---

## V. Un exemple qui démarre est un exemple qui circule

Copier l'exemple tel quel et lancer rend, sur le banc du chapitre :

```text
1 validation error for ReglagesStricts
cle_signature
  Value should have at least 32 items after validation, not 0
```

- Le banc a deux classes : `Reglages`, et `ReglagesStricts` qui impose 32 caractères.
- Les autres mesures de ce chapitre restent sur `Reglages`.
- **Le refus est la fonctionnalité** : le message nomme le champ, type `too_short`.
- La première action d'un nouveau venu est de produire sa clé, pas d'en recevoir une.

---

## VI. Quatre sources, un seul ordre

![Du plus faible au plus fort : le défaut de la classe, le fichier .env, la variable du processus, l'argument du constructeur](assets/deck/m7c09-priorite-sources.svg)

- La variable du processus l'emporte sur le fichier : même image, autre valeur.
- Un coffre se branche comme une source de plus, et rend la valeur au démarrage.
- Chargé une fois au démarrage, l'objet est injecté dans les routes.
- Mesure du banc : `.env` à 30, variable à 15, `durée retenue : 15`.

---

## VII. Ce qui manque arrête le démarrage

Sans clé, ni dans le fichier ni dans l'environnement, la construction rend, avant le port d'écoute :

```text
1 validation error for Reglages
cle_signature
  Field required [type=missing, input_value={}, input_type=dict]
```

- Une configuration incomplète est un arrêt, **pas un avertissement**.
- Un `try` qui retombe sur une clé par défaut signe avec une valeur écrite dans le code.

---

## VIII. Une faute de frappe se refuse, elle ne s'ignore pas

Avec `DUREE_JETON_MINUTE` au lieu de `DUREE_JETON_MINUTES`, et `extra="forbid"` :

```text
1 validation error for Reglages
duree_jeton_minute
  Extra inputs are not permitted [type=extra_forbidden, input_value='45', input_type=str]
```

- Sans l'option, l'application démarre avec 30 quand l'exploitant croit avoir réglé 45.
- Un réglage ignoré sans bruit est plus dangereux qu'un réglage refusé.

---

## IX. Ce qu'un coffre apporte

| Ce qu'il apporte | Le défaut du fichier qu'il corrige |
| --- | --- |
| accès nominatif et révocable | couper un droit suffit, au lieu de courir après les copies |
| journal d'audit | une lecture ne laisse aucune trace, ni qui, ni quand |
| rotation centralisée | un remplacement par machine, celle qu'on oublie |

Aucune de ces trois choses ne tient dans un fichier.

---

## X. Le prix, et le niveau du laboratoire

- Un service à exploiter, une authentification, un mode de panne de plus.
- Coffre indisponible veut dire application incapable de démarrer.
- Il se justifie par plusieurs environnements, plusieurs consommateurs ou un audit.
- Pas pour un laboratoire sur une seule machine.

---

## XI. Ce qu'un fichier donne se vérifie en trois lignes

```python
from pathlib import Path


def verifier_permissions(chemin: Path) -> None:
    """Refuse un fichier de secret lisible par le groupe ou par les autres."""
    mode = chemin.stat().st_mode
    if mode & 0o077:
        raise PermissionError(f"{chemin} est lisible au-delà du propriétaire")
```

```text
mode 644 : refusé, cle-de-labo.txt est lisible au-delà du propriétaire
mode 600 : accepté
```

- Il ferme la lecture par un autre compte, et laisse l'audit et la rotation ouverts.

<!--
Faire exécuter les deux modes et commenter le refus, puis l'acceptation.
Demander au groupe ce que le masque testé couvre exactement, et pourquoi il s'écrit en octal.
Le piège est de croire ce contrôle suffisant sur un montage de système de fichiers venu d'ailleurs : les droits y sont simulés, et la vérification ment.
-->

---

## XII. Générer une clé, et la dater

```python
import secrets


def nouvelle_cle() -> str:
    """Rend une valeur de clé de laboratoire, jamais versionnée."""
    return secrets.token_urlsafe(32)
```

- `token_urlsafe(32)` rend 43 caractères, et chaque appel en rend une valeur différente.
- `random` convient à un tirage, pas à une clé.
- Une clé dérivée du nom de l'application se devine ; une clé transmise se recopie.
- Une clé sans date est une clé que personne n'ose changer.

<!--
Faire tirer deux clés devant le groupe et comparer les valeurs : rien de commun, même longueur.
Demander au groupe où dater la clé, et ce qui doit se passer le jour où on la remplace.
Le piège est de générer la clé au démarrage de l'application qui signe : chaque redémarrage invalide tout ce qui vit.
-->

---

## XIII. Une rotation en deux temps

![Le nouveau signe, l'ancien vérifie encore, puis sort quand plus aucun jeton qu'il a signé ne peut vivre](assets/deck/m7c09-rotation-deux-temps.svg)

- Premier temps : le nouveau signe, la vérification accepte les deux clés.
- Second temps : l'ancienne sort, **quand aucun jeton signé avec elle ne peut être vivant**.
- La fin se calcule : la durée de vie maximale d'un jeton, 30 minutes ici.
- Remplacer d'un seul geste déconnecte tous les clients au même instant.

---

## XIV. Ce que la vérification lit, pendant et après

```python
import hashlib
import hmac

from conf import Reglages


def signer(charge: str, cle: str) -> str:
    """Rend la signature du contenu avec la clé fournie."""
    return hmac.new(cle.encode(), charge.encode(), hashlib.sha256).hexdigest()


def verifier(charge: str, signature: str, reglages: Reglages) -> bool:
    """Accepte la clé courante, puis l'ancienne si elle est encore servie."""
    cles = [reglages.cle_signature.get_secret_value()]
    if reglages.cle_signature_precedente is not None:
        cles.append(reglages.cle_signature_precedente.get_secret_value())
    return any(hmac.compare_digest(signer(charge, cle), signature) for cle in cles)
```

| État | Jeton signé avec l'ancienne |
| --- | --- |
| pendant la rotation | accepté, `True` |
| après retrait de l'ancienne | refusé, `False` |

La signature ne lit que la clé courante : tout jeton émis pendant la rotation porte la neuve.

<!--
Faire lire la liste des clés : la courante d'abord, l'ancienne en second recours, et rien d'autre.
Demander au groupe combien de temps garder l'ancienne, et ce qui fixe cette durée : la vie du plus long jeton en circulation.
Le piège est de garder l'ancienne indéfiniment pour éviter les déconnexions : une clé qui fuit reste alors utilisable sans limite.
-->

---

## XV. Ce qui rate une rotation

- Garder l'ancienne indéfiniment : la clé fuitée fonctionne encore.
- Faire tourner une clé compromise : la tolérance suppose l'autre intacte.
- Une clé compromise se révoque tout de suite, au prix d'une coupure.

Le temps de confort est exactement ce qu'une fuite interdit.

---

## XVI. Une clé versionnée est compromise dès le premier push

![La valeur survit dans l'objet du commit, chaque clone, chaque fork et le cache d'intégration ; réécrire l'histoire ne les atteint pas](assets/deck/m7c09-fuite-git.svg)

- Ce qui rend la fuite grave n'est pas la publication, **c'est la copie**.
- Un dépôt public est parcouru par des robots : une clé poussée est présumée lue.
- Retirer le fichier le retire de l'arborescence ; `git log --all -- .env` l'énumère encore.

---

## XVII. L'ordre qui marche est celui de la gravité

| Temps | Geste |
| --- | --- |
| 1 | révoquer et produire une nouvelle valeur, sans attendre le nettoyage |
| 2 | regarder ce que la valeur ouvrait, dans les journaux du service |
| 3 | nettoyer l'histoire une fois la valeur morte, avec les autres |
| 4 | empêcher la récidive : `.gitignore`, contrôle local, détection en intégration |

> Un secret poussé une fois est un secret **à remplacer**.

---

## XVIII. Ce que la détection automatique laisse passer

- Un contrôle reconnaît la forme d'une clé connue, pas un mot de passe écrit à la main.
- Il attrape le cas facile et laisse passer l'autre.
- Première ligne : le `.gitignore`. Seconde : ne jamais indexer un fichier d'environnement.

---

<!-- _class: exercise -->

## XIX. Exercices du chapitre 09

Énoncés et corrigés : [exercices 19 et 20](https://github.com/DiginamicAcademy/cours-securite-logicielle-python/blob/main/09-secrets.md#09-exercices).

- 19\. Quatre variables rangées en trois catégories, un `.env.example` qui documente sans démarrer, les deux gestes contre le retour du fichier, et ce que son retrait ne répare pas.
- 20\. Une clé de remplacement produite hors du dépôt, la vérification qui accepte l'ancienne et la neuve, la condition de fin de rotation, et le cas d'une clé qui a fuité.

---

<!-- _class: intercalaire -->
<!-- header: "10 - Minimisation, conservation et droits des personnes" -->
<!-- _header: "" -->

# 10 - Minimisation, conservation et droits des personnes




---

## I. Le cycle de vie d'une donnée

![Collecte, usage, conservation et purge d'un champ, et les quatre copies qui survivent à la purge](assets/deck/m7c10-cycle-de-vie.svg)

- Quatre moments, et une règle pour chacun : finalité, usage, durée, purge.
- Un champ sans finalité se retire du modèle, pas seulement du formulaire.
- La purge **n'atteint que la base** : sauvegardes, journaux et exports gardent la ligne.

---

## II. Une route collecte, aucune ne rend

| Route | `telephone` au contrat | Route | `telephone` au contrat |
| --- | --- | --- | --- |
| `GET /salles` | non | `POST /reservations` | oui |
| `POST /salles` | non | `GET /reservations/{id}` | non |
| `GET /salles/{id}/reservations` | non | `DELETE /reservations/{id}` | non |

- Une route sur six le collecte, et aucune ne le rend.
- La valeur entre en base et n'en ressort jamais.
- Le champ avait été ajouté pour un rappel qu'aucune route n'envoie.

---

## III. Le retrait demande deux gestes

![Le trajet d'un champ retiré, et les deux réponses possibles d'un client qui l'envoie encore](assets/deck/m7c10-retrait-champ.svg)

- La colonne quitte le modèle, puis le champ quitte le schéma d'entrée.
- Colonne seule partie : `200`, le champ absent du corps, aucune erreur.
- Les deux gestes, avec `extra="forbid"` : `422`, `Extra inputs are not permitted`.

---

## IV. Une finalité, et un champ qui n'en a pas

| Champ | Finalité |
| --- | --- |
| `effectif` | vérifier la capacité de la salle |
| `demandeur` | fonder le contrôle de propriété du chapitre 05 |
| `telephone` | aucune route ne le lit pour une décision |

- Un champ sans finalité n'a pas d'intention, seulement une habitude.
- L'inventaire se lit sur le contrat OpenAPI, que le code produit.
- Un regard sur six routes finit toujours par les trouver justifiées.

---

## V. Pseudonymiser remplace l'identifiant direct

```python
import hashlib
import hmac

CLE = b"cle-de-labo-factice"  # valeur de demonstration, jamais une cle reelle


def pseudonyme(valeur: str) -> str:
    """Jeton stable pour une valeur, calculable seulement avec CLE."""
    return hmac.new(CLE, valeur.encode(), hashlib.sha256).hexdigest()[:12]
```

- Un jeton calculé avec une clé, tronqué ici à douze caractères.
- Le nom disparaît ; les autres colonnes décrivent des réservations réelles.
- Une table pseudonymisée **reste une donnée personnelle**.
- La clé de pseudonymisation est un secret, au sens du chapitre 09.

<!--
Faire calculer deux fois le même pseudonyme, puis changer la clé et recommencer.
Demander au groupe ce qui rend le jeton réversible pour l'organisation et non pour un tiers, et pourquoi la clé vit hors de la base.
Le piège est de tronquer trop court : douze caractères tiennent sur un volume réel, six rendent les collisions probables.
-->

---

## VI. L'anonymat se mesure, il ne se déclare pas

![Six réservations pseudonymisées groupées en classes, dont quatre de taille un](assets/deck/m7c10-classes-equivalence.svg)

- Une classe regroupe les lignes qui partagent les mêmes valeurs.
- Ici : cinq classes pour six lignes, dont quatre de taille un.
- Quatre réservations sont désignées sans ambiguïté ; le planning suffit.
- Deux réponses : ne pas publier, ou élargir les colonnes jusqu'au seuil k.

---

## VII. Suppression logique : la donnée reste

- Une colonne `supprime_le` marque la ligne, et chaque lecture la filtre.
- Une seule requête qui oublie le filtre rend la ligne visible.
- La ligne reste dans la base : la donnée est masquée, **pas supprimée**.

---

## VIII. La purge supprime pour de bon

```python
# app/services/conservation.py, avec Session, delete et Reservation importes
from datetime import datetime, timedelta

DUREE_JOURS = 730  # deux ans apres la fin d'une reservation


def purger(session: Session, maintenant: datetime) -> int:
    """Supprime les reservations terminees avant la limite, et rend le compte."""
    limite = maintenant - timedelta(days=DUREE_JOURS)
    resultat = session.exec(delete(Reservation).where(Reservation.fin < limite))
    session.commit()
    return resultat.rowcount
```

- La durée vit dans une constante, la limite se calcule à partir d'elle.
- La fonction rend le compte : sans compte, une purge ne se distingue pas d'une panne.

<!--
Faire lire la constante de durée et la façon dont la limite en découle : un seul endroit à changer.
Demander au groupe ce que la purge ne supprime pas, et où vivent les copies qui survivent.
Le piège est de compter les lignes supprimées sans les journaliser : le jour du contrôle, la preuve manque.
-->

---

## IX. La preuve est un compte, et un second passage à zéro

```text
date limite    : 2024-12-10T00:00:00+00:00
base avant     : 6 lignes
lignes purgees : 3
base apres     : 3 lignes
```

- Une seconde exécution doit rendre `0` : la condition porte sur `fin`.
- Deux fois `3` signalerait une erreur de requête, pas une base qui se remplit.
- Le compte part au journal : c'est lui qui prouve que le mécanisme tourne.
- Une purge écrite et jamais appelée ne protège rien : elle se planifie.

---

## X. Ce que la purge ne supprime pas

| Copie | Ce qui remet la ligne en vie | Quand elle expire |
| --- | --- | --- |
| sauvegardes | une restauration | à leur propre expiration |
| journaux | une recherche dans la trace | souvent après la base |
| exports | rien, ils sont déjà sortis | hors de votre infrastructure |
| répliques et caches | une lecture | un autre délai |

> ⚠️ Une sauvegarde n'est pas une archive. Sept ans de sauvegardes quotidiennes font sept ans de conservation.

---

## XI. Ce qui n'entre jamais dans un journal

| Entre | N'entre jamais | Pourquoi |
| --- | --- | --- |
| le code de refus, l'horodatage, la route | le mot de passe, le jeton | il part vers des systèmes moins protégés |
| l'identifiant du compte | la valeur saisie | une valeur recopiée devient un secret publié |
| un identifiant de requête | le contenu du corps | un journal se conserve, s'agrège et s'exporte |

- Le journal est lu par l'exploitant, qui n'a pas besoin de la donnée.
- Il est copié dans un agrégateur et conservé plus longtemps que la base.

---

## XII. Un filtre masque les motifs reconnaissables

```python
import logging
import re

MOTIFS = (
    (re.compile(r"[\w.+-]+@[\w-]+\.[\w.]+"), "<email>"),
    (re.compile(r"\+?\d[\d .-]{8,}\d"), "<telephone>"),
)
```

<!--
Faire lire les deux expressions comme deux filets : ce qu'ils attrapent, et ce qu'ils laissent passer.
Demander au groupe de proposer un numéro qui traverserait le second motif, puis de le corriger sans élargir au hasard.
Le piège est de tenir ce masque pour une anonymisation : il couvre les formes connues, et chaque nouvelle forme demande une mise à jour.
-->

---

## Le filtre qui réécrit l'enregistrement

```python
class Masque(logging.Filter):
    """Remplace les identifiants directs par une etiquette neutre."""

    def filter(self, record: logging.LogRecord) -> bool:
        texte = record.getMessage()
        for motif, remplacement in MOTIFS:
            texte = motif.sub(remplacement, texte)
        record.msg, record.args = texte, ()
        return True
```

- Vider `record.args` n'est pas décoratif : un journal paresseux formate plus tard.

<!--
Faire suivre un enregistrement de bout en bout : le message brut, la substitution, puis ce qui part réellement dans le fichier.
Demander au groupe ce qui resterait lisible si seul `record.msg` était réécrit, le formatage attendant `record.args`.
Le piège est de brancher ce filtre sur un seul gestionnaire : les autres sorties, console comprise, gardent la donnée directe.
-->

---

## XIII. La sortie, et la limite du procédé

```text
--- sans filtre ---
INFO reservation creee par camille.durand@exemple.test, rappel au +33 6 12 34 56 78
--- avec filtre ---
INFO reservation creee par <email>, rappel au <telephone>
INFO reservation 42 annulee par Camille
```

- Le prénom `Camille` reste lisible ; seul, ce n'est pas un identifiant direct.
- Un filtre reconnaît des motifs, il **ne remplace pas une règle d'écriture**.
- Le journal d'accès du serveur écrit le chemin demandé, hors de votre code.

---

## XIV. Le geste, et sa forme naïve

```python
# app/main.py, avec app, Session, Depends, delete, Reservation et get_session importes
@app.delete("/moi")
def effacer_moi(demandeur: str, session: Session = Depends(get_session)) -> dict:
    resultat = session.exec(delete(Reservation).where(Reservation.demandeur == demandeur))
    session.commit()
    return {
        "efface_en_base": resultat.rowcount,
        "conserve": ["sauvegardes jusqu'a leur expiration", "journaux sans identite"],
    }
```

- La réponse nomme le compte effacé et les copies qui survivent.
- Rien n'empêche un autre compte de fournir `demandeur` : **il vient du client**.

<!--
Faire jouer la route avec le nom d'un autre compte dans la requête, et constater ce qui disparaît.
Demander au groupe d'où doit venir le demandeur, et ce que la dépendance d'authentification fournit déjà.
Le piège est de répondre effacé sans dire ce qui survit : les sauvegardes, les journaux, et la copie qui rendra la demande contestable.
-->

---

## XV. La trace qui démontre la faute

```text
GET /moi/donnees     : 200 {'demandeur': 'Camille', 'reservations': [{'id': 1, ...}, {'id': 2, ...}]}
DELETE /moi          : 200 {'efface_en_base': 2, 'conserve': ['sauvegardes jusqu'a leur expiration', 'journaux sans identite']}
GET apres effacement : 200 {'demandeur': 'Camille', 'reservations': []}
GET autre personne   : 200 {'demandeur': 'Sacha', 'reservations': [{'id': 3, ...}]}
```

- `efface_en_base: 2` nomme le compte des lignes parties, et `conserve` le reste.
- Une route qui s'appelle `/moi` ne prend pas d'identifiant : elle lit le jeton.

---

## XVI. Ce que `DELETE /moi` atteint, et ce qu'il laisse

![Le jeton du porteur décide de l'effacement, la base perd les lignes et les copies survivent](assets/deck/m7c10-effacement.svg)

- Le paramètre disparaît de la signature, avec la question de qui le fournit.
- Un `204` sans rien dire laisse croire que tout a disparu, sauvegardes comprises.

---

## XVII. Rectifier crée une seconde valeur

- Corriger en place est le cas simple ; l'ancienne survit ailleurs.
- Un historique, un journal ou un export la gardent.
- Une correction n'efface pas l'ancienne, elle en crée une seconde.
- La trace du geste nomme la date, le geste et le compte, jamais la donnée.

---

## XVIII. Une fiche de traitement

| Donnée | Finalité | Durée | Ce qui la supprime |
| --- | --- | --- | --- |
| `demandeur` | rattacher la réservation et fonder le contrôle de propriété | 730 jours après la fin | purge et `DELETE /moi` |
| `effectif` | comparer la demande à la capacité de la salle | 730 jours après la fin | purge et `DELETE /moi` |
| `debut`, `fin` | détecter un chevauchement et libérer la salle | 730 jours après la fin | purge et `DELETE /moi` |
| lignes de journal | instruire un incident | 90 jours | rotation du fichier |

- Six colonnes, et chacune se remplit depuis le code.
- Une colonne qu'on ne peut pas remplir indique un sort non décidé.
- Une salle n'est pas une personne : la ressource sort du champ de la fiche.

---

## XIX. Trois contrôles, et la fiche devient vérifiable

| Le contrôle | Ce qu'il relie au code |
| --- | --- |
| chaque champ du modèle | une ligne de la fiche, et réciproquement |
| chaque durée de la fiche | une requête qui l'applique, et son compte |
| chaque mention de masquage | un filtre et un test qui échoue sans lui |

- Une mention sans code **est une croyance**, et la relecture qui ouvre le fichier la défait.

---

<!-- _class: exercise -->

## XX. Exercices du chapitre 10

Énoncés et corrigés : [exercices 21 et 22](https://github.com/DiginamicAcademy/cours-securite-logicielle-python/blob/main/10-protection-donnees.md#10-exercices).

- 21\. Le champ `telephone` retiré du modèle et du schéma, la purge avec son compte, et ce qu'elle ne supprime pas.
- 22\. Deux lignes de journal nettoyées par un filtre, le test de non-régression, la fiche en quatre colonnes.

---

## XXI. Ce que vous savez de la protection des données

- Ce qu'on garde a une finalité, et une date.
- Une durée s'applique par une purge, pas par une intention.
- Ce qui sort du modèle revient par les journaux et les exports.
- Les droits se servent par des routes, avec ce qu'elles n'effacent pas.

---

<!-- _class: exercise -->
<!-- header: "Module 7 - Sécurité logicielle avec Python" -->

## XXII. Le TP-05, un registre de durcissement

- Point de départ : le socle précédent, six routes, deux points de contrat qui bougent.
- Deux routes de droits s'ajoutent : lire, corriger, effacer.
- Six chantiers, du mot de passe à la non-régression.
- Livrable : le dépôt, un registre, une fiche, une note de synthèse.
- Énoncé : [TP-05, durcir une application Python](https://github.com/DiginamicAcademy/cours-securite-logicielle-python/blob/main/11-TP-05-durcissement.md)

---

## XXIII. Le registre de durcissement

| Colonne | Ce qu'elle porte | Colonne | Ce qu'elle porte |
| --- | --- | --- | --- |
| le numéro | celui qui se cite depuis la note ou un test | l'endroit | un fichier et une fonction, jamais un dossier |
| la faiblesse | ce qui était possible et ne le sera plus | la preuve | une sortie recopiée telle quelle |
| le mécanisme | son nom, quand il y en avait plusieurs | la limite | ce que le mécanisme ne couvre pas |

- Une colonne de vérification vide ne vaut pas une demi-preuve : c'est une absence.
- Une preuve ne contient ni mot de passe, ni jeton, ni donnée personnelle.
- Le registre porte la ligne du mécanisme d'identité écarté, et sa raison.

---

## XXIV. Le contrat du rendu

```bash
pip install -r requirements-dev.txt
python scripts/generer-cles.py
python -m app.db.init
uvicorn app.main:app
python -m pytest
```

- Les cinq gestes passent depuis la racine d'un clone neuf, **dans cet ordre**.
- Sans sa clé, l'application refuse de démarrer et nomme la variable absente.
- `preuves/` : le rapport, les traces, la fiche de protection des données.
- `NOTE-DE-SYNTHESE.md` : quatre paragraphes, dont celui qui nomme ce qui reste ouvert.

---

## XXV. Le barème : douze items, cinq familles

| Famille | Items | Points | Famille | Items | Points |
| --- | --- | --- | --- | --- | --- |
| Fonctionnement | 1 et 2 | 4 | Observabilité | 8 et 9 | 2 |
| Contrôles | 3 et 4 | 4 | Recul critique | 10 à 12 | 4 |
| Sécurité | 5 à 7 | 6 |  |  |  |

- Chaque item nomme le chapitre dont il applique la matière.
- C'est la pièce observable qui décide, **pas la déclaration de l'auteur**.

---

## XXVI. Éliminatoire, et hors barème

| Défaut éliminatoire | Ce qu'il dit |
| --- | --- |
| un mot de passe en clair en base | l'empreinte n'est pas appliquée |
| un jeton accepté sans vérification de signature | la validation est absente |
| une route de gestion ouverte à un rôle non administrateur | le contrôle d'accès est absent |
| une clé privée versionnée | le secret est publié |

- Le rendu est renvoyé une fois, **sans consommer la seconde passe**.
- Les lignes 13 à 15 sont demandées et ne sont pas notées, ni pénalisées.

---

<!-- _class: lead -->
<!-- _header: "" -->

# Ce qu'on emporte

- Un identifiant se transforme, ne se relit pas, et son coût se mesure.
- Une session tient l'état côté serveur ; un jeton le porte, signé, avec une expiration et une révocation décidées.
- Une autorisation se prend sur l'objet, dans la requête, et se prouve case par case.
- Une clé vit hors du dépôt et se fait tourner en deux temps ; un secret publié se révoque, il ne se supprime pas.
- Une donnée sans finalité ne se collecte pas, et ce qu'on garde se date puis se purge.
