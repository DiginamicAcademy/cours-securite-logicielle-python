[← Chapitre précédent](01-authentification-principes.md) · [Sommaire](Readme.md) · [Chapitre suivant →](03-sessions-cookies.md)

# 02 - Stocker et vérifier les mots de passe

## Objectifs

Le chapitre précédent a posé les trois verbes de l'authentification et le point unique où le
refus se décide. Il laisse la question du secret lui-même. Une application reçoit un mot de
passe une fois, en clair, pendant une requête, et ce qu'elle en garde ensuite ne doit plus
permettre de le lire : vérifier consiste à comparer deux transformations, jamais deux clairs.

À l'issue de ce chapitre, vous serez capable de :

- expliquer pourquoi une fonction de hachage rapide est un mauvais stockage de mot de passe ;
- régler un coût de hachage et mesurer son effet sur une vérification ;
- stocker et vérifier un mot de passe avec une bibliothèque éprouvée, sans manipuler le clair
  au-delà de la requête ;
- écrire une politique qui refuse les mots de passe compromis sans imposer de rotation ;
- migrer un stockage historique sans invalider les comptes.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

Les sorties citées ont été obtenues avec Python 3.13.5 et bcrypt 5.1.0, sur une machine
partagée : les durées dépendent du processeur et de sa charge, les messages de la version de
la bibliothèque. Tous les mots de passe écrits ici sont des valeurs inventées.

## Sommaire

- [I. Pourquoi un hachage rapide ne convient pas](#02-i-pourquoi-un-hachage-rapide-ne-convient-pas)
- [II. Sel, coût et choix de la bibliothèque](#02-ii-sel-coût-et-choix-de-la-bibliothèque)
- [III. Vérifier sans jamais comparer en clair](#02-iii-vérifier-sans-jamais-comparer-en-clair)
- [IV. Une politique qui refuse les compromis connus](#02-iv-une-politique-qui-refuse-les-compromis-connus)
- [V. Migrer un stockage existant](#02-v-migrer-un-stockage-existant)
- [Exercices](#02-exercices)

<a id="02-i-pourquoi-un-hachage-rapide-ne-convient-pas"></a>

## I. Pourquoi un hachage rapide ne convient pas

Une empreinte ne se vole pas par la page de connexion : elle se vole avec la base entière, puis
se travaille ailleurs, sur la machine de celui qui l'a prise. Là, plus de limitation de débit,
plus de journal, plus d'alerte. La seule chose qui protège encore est le prix d'une tentative.

### A. La vitesse est un atout pour celui qui attaque

Le même programme de mesure, appliqué à un calcul de `sha256` et à une vérification `bcrypt` de
coût 12, rend ceci sur la machine de ce chapitre.

```text
sha256 : 0.46 microsecondes par calcul
bcrypt cout 12 : 264 ms par verification
rapport : 572715 fois plus lent
```

L'écart ne dit pas que `bcrypt` est meilleur dans l'abstrait : il dit que la machine qui essaie
deux millions de candidats par seconde sur le premier en essaie quatre sur le second. Cent
mille candidats, sur une seule unité de calcul, passent en moins d'un dixième de seconde dans
le premier cas et demandent plus de sept heures dans le second.

| Ce qui est stocké | Coût d'une tentative, mesuré ici | Ce qu'une table volée rend |
| --- | --- | --- |
| `Clavecin-42` en clair | rien à calculer | chaque mot de passe, lu directement |
| un `sha256` du mot de passe | 0,46 microseconde | des millions de candidats par seconde |
| un `bcrypt` de coût 12 | 264 millisecondes | quatre candidats par seconde |

Une fonction rapide ne rend donc pas le mot de passe difficile à deviner : elle rend le
dictionnaire facile à essayer. Le coût ne remplace pas un mot de passe long et unique ; il rend
le choix du mot de passe décisif, en donnant au rejeu automatique un prix à payer.

> ⚠️ Haché ne veut pas dire protégé. La question à poser à un stockage n'est pas "est-ce
> haché" mais "combien coûte une tentative" : un `sha256` répond à la première, pas à la
> seconde.

<a id="02-ii-sel-coût-et-choix-de-la-bibliothèque"></a>

## II. Sel, coût et choix de la bibliothèque

Un stockage de mot de passe se décrit par trois choix : un algorithme, un sel, un coût. Deux
sont écrits dans la valeur rangée en base, le troisième se décide par la mesure.

### A. Le sel est déjà dans l'empreinte

Une empreinte `bcrypt` est une chaîne de soixante caractères qui se lit par morceaux. Celle-ci a
été produite pour `Clavecin-42`, au coût 12.

```text
$2b$12$Q82l.A19JvIxMk6PlahycOtJUNssyjoy.wBgC5fbGxR5vNRWSDgJS
```

| Fragment | Longueur | Rôle |
| --- | --- | --- |
| `$2b$` | 4 | variante de l'algorithme, et version du format |
| `12` | 2 | coût, lu comme un exposant de deux |
| `Q82l.A19JvIxMk6PlahycO` | 22 | sel, tiré au hasard à chaque écriture |
| `tJUNssyjoy.wBgC5fbGxR5vNRWSDgJS` | 31 | condensat du mot de passe salé |

![Les quatre morceaux d'une empreinte bcrypt, lus dans la chaîne elle-même. Ce qui change à la lecture : le coût se lit dans la valeur rangée, et le sel n'a pas à être stocké à côté.](assets/svg/empreinte-bcrypt.svg)

Le sel a une seule fonction : faire que deux comptes protégés par le même mot de passe ne
portent pas la même empreinte. Sans lui, une table précalculée associe une empreinte à un mot
de passe une fois pour toutes, et un seul calcul casse tous les comptes qui partagent une
valeur. Avec lui, le calcul doit être refait par compte.

```text
$2b$10$7hElt2EK8RMUNbYm0Dh1IuZHq4MCRRng/8HqEnqdu4KYf5cKGTiNu
$2b$10$zkYVJamroq48SyJzUtKOquRxnHLAF7Lc7oylVOn4L8V9gKg9eMQBi
```

Le sel n'est pas un secret : il voyage dans la chaîne rangée en base, et le ranger dans une
colonne voisine ne serait donc pas une faute en soi. Ce qui compte est que chaque ligne ait le
sien et que la vérification retrouve le bon. Le format `bcrypt` le transporte avec le condensat,
ce qui supprime la seule erreur possible, deux valeurs qui se désynchronisent.

Une limite se découvre avant de choisir : `bcrypt` s'arrête à 72 octets, et la version 5.1.0
refuse au-delà par une erreur plutôt que de tronquer en silence.

```text
ValueError: password cannot be longer than 72 bytes, truncate manually if necessary (e.g. my_password[:72])
```

Une politique qui accepte des phrases de passe longues choisit donc un algorithme qui les
accepte en entier, comme Argon2id décrit par la RFC 9106 (Request for Comments, le format des
documents de normalisation d'Internet), ou décide une troncature et l'écrit dans le message. La
troncature silencieuse est le pire des cas : deux mots de passe deviennent équivalents.

### B. Régler le coût par la mesure

Le coût est un exposant de deux : chaque incrément double le travail, donc la durée d'une
vérification. Le choisir au hasard revient à choisir au hasard le temps de chaque connexion. Le
script suivant rend la décision mesurable en quelques secondes.

```python
import timeit

import bcrypt

CLAIR = b"Clavecin-42"

for cout in (10, 12, 14):
    empreinte = bcrypt.hashpw(CLAIR, bcrypt.gensalt(rounds=cout))
    series = timeit.repeat(lambda: bcrypt.checkpw(CLAIR, empreinte), number=5, repeat=3)
    print(f"cout {cout} : {min(series) / 5 * 1000:.0f} ms par verification")
```

```text
cout 10 : 56 ms par verification
cout 12 : 292 ms par verification
cout 14 : 961 ms par verification
```

Le 264 millisecondes de la section I.A ne contredit pas ce 292 : ce sont deux mesures de la même
grandeur, prises par deux scripts différents, et l'écart de dix pour cent est celui qu'on obtient
en rejouant une mesure de coût sur une machine partagée. C'est le chiffre de ce paragraphe qui
fait référence dans la suite du chapitre, parce que le script qui le produit est celui qu'on peut
relire ici même et rejouer chez soi.

Trois remarques rendent ces chiffres utilisables. On garde le minimum de plusieurs séries, car
une machine partagée gonfle certaines mesures par ses autres processus. La durée qui compte est
celle de la machine qui sert. Enfin le coût se paie deux fois, à l'écriture comme à la
vérification, et devient donc le prix d'une requête d'authentification : à 961 millisecondes,
une rafale de tentatives occupe le processeur sans rien deviner, ce qui rend la limitation de
débit obligatoire plutôt que conseillée.

Le repère tenable est une vérification de quelques centaines de millisecondes en production, ce
qui place ici le coût 12, valeur par défaut de la bibliothèque. Ce n'est pas une loi : c'est une
mesure à refaire quand la machine change.

Reste le troisième choix, la bibliothèque : `bcrypt`, mesuré ici, ou `argon2-cffi`, qui expose
Argon2id, la variante que la RFC 9106 désigne comme principale. Le critère qui tranche n'est pas
la popularité mais la forme de l'API, qui doit exposer une fonction de vérification prenant
l'empreinte entière et rendant un booléen, sans que l'application recompose jamais un sel.
`hashlib` ne convient pas : c'est une boîte à outils de hachage général, sans coût réglable.

<a id="02-iii-vérifier-sans-jamais-comparer-en-clair"></a>

## III. Vérifier sans jamais comparer en clair

Vérifier tient en trois gestes : retrouver l'empreinte du compte, appeler la fonction de
vérification de la bibliothèque, refuser par défaut. Les erreurs qui rendent la vérification
inutile ne sont pas dans la cryptographie, elles sont dans les gestes qui l'entourent.

### A. Le cas de l'identifiant inconnu

Une route écrite sans précaution répond très vite quand l'adresse est inconnue, puisqu'elle
s'arrête avant tout calcul. La mesure est sans appel, sur deux fonctions voisines.

```text
sans parite : connu 234 ms, inconnu 0 ms
avec parite : connu 237 ms, inconnu 245 ms
```

L'écart de la première ligne est un oracle : il apprend à qui essaie quelles adresses
correspondent à un compte, ce qui est l'énumération dont le chapitre précédent décrit le
signal. Le remède est une empreinte factice, calculée une fois au chargement du module, contre
laquelle on vérifie quand le compte n'existe pas : le coût est alors payé dans tous les cas.

```python
# securite/mots_de_passe.py
import bcrypt

COUT = 12
EMPREINTE_FACTICE = bcrypt.hashpw(
    b"valeur-de-remplissage", bcrypt.gensalt(rounds=COUT)
).decode()


def hash_password(clair: str) -> str:
    """Transforme un mot de passe en empreinte, sel et cout compris."""
    return bcrypt.hashpw(clair.encode(), bcrypt.gensalt(rounds=COUT)).decode()


def verify_password(clair: str, empreinte: str | None) -> bool:
    """Compare un mot de passe a une empreinte, sans jamais comparer deux clairs."""
    if not empreinte:
        return False
    return bcrypt.checkpw(clair.encode(), empreinte.encode())
```

L'empreinte factice se décode à la création pour une raison précise : `checkpw` veut des octets,
mais `verify_password` annonce une chaîne et l'encode lui-même. Laissée en octets, elle lève
`AttributeError: 'bytes' object has no attribute 'encode'`, c'est-à-dire que le remède plante
exactement dans le cas qu'il doit couvrir.

Deux erreurs suffisent ensuite à rendre la vérification inutile, et aucune ne se voit à la
lecture d'un code qui fonctionne. La première compare le mot de passe reçu à la valeur stockée,
sous la forme `if mot_de_passe == utilisateur.mot_de_passe` : elle ne marche que parce que le
clair est en base, c'est-à-dire parce que le défaut qu'on corrige est toujours là. La seconde
oublie la branche de refus : `if verify_password(...): return utilisateur`, sans `return None`
derrière, et un mot de passe faux rend tout de même l'utilisateur.

Un troisième piège tient à la valeur vide : une colonne nulle ne doit jamais faire lever la
bibliothèque, qui rend ici `ValueError - Invalid salt`, car l'erreur serveur remplacerait un
refus et rendrait le temps de réponse bavard. Le garde de `verify_password` traite ce cas.

Reste à décider, dans la route, ce qu'on vérifie quand la ligne existe mais que l'empreinte
manque : la réponse correcte est l'empreinte factice, comme pour un compte absent, avec une
ligne de journal qui signale l'anomalie.

> 💡 Un refus par défaut se lit dans le code. Si la branche heureuse rend l'utilisateur et
> qu'aucune autre ne rend rien, la fonction n'a pas de refus : elle a un chemin nominal et un
> trou.

<a id="02-iv-une-politique-qui-refuse-les-compromis-connus"></a>

## IV. Une politique qui refuse les compromis connus

Une politique de mot de passe est une liste de refus, et chaque refus coûte une ligne de code
comme une phrase à afficher. Ce qui la rend bonne n'est pas sa sévérité : c'est de refuser ce
qui est réellement devinable, sans pousser à noter le mot de passe sur un papier.

### A. Longueur, liste de compromis, pas de composition

Les recommandations ont changé de camp, et le chapitre doit le dire plutôt que répéter une règle
de 2005. Le référentiel du NIST (National Institute of Standards and Technology), dans sa
révision de juillet 2025, demande au moins 15 caractères pour un mot de passe employé seul et 8
lorsqu'un autre facteur l'accompagne, l'acceptation d'au moins 64 caractères, espaces et
caractères non latins compris, et le refus des valeurs d'une liste de mots de passe compromis.
L'ANSSI (Agence nationale de la sécurité des systèmes d'information), dans son guide du
8 octobre 2021, ne fixe pas de seuil unique : elle demande d'adapter la robustesse au contexte
et place l'authentification multifacteur avant l'allongement du mot de passe.

| Ce qui tient | Ce que les recommandations ont abandonné |
| --- | --- |
| une longueur minimale, seule contrainte de forme | la composition imposée, majuscule, chiffre et symbole |
| l'acceptation des espaces et des caractères non latins | l'expiration périodique tous les trois mois |
| une longueur maximale haute, jamais une troncature | la question secrète, second mot de passe plus faible |
| le refus des valeurs d'une liste de compromis | le refus des caractères spéciaux dans le champ |
| le refus d'un mot de passe contenant l'identifiant | l'interdiction de coller le mot de passe |

La composition obligatoire produit ce qu'elle interdit : devant une majuscule, un chiffre et un
symbole imposés, l'utilisateur écrit `Clavecin-42`, puis `Clavecin-43` à l'expiration suivante.
La politique a fabriqué deux mots de passe qui ne diffèrent que d'un caractère, et qui connaît
le premier connaît la famille. L'expiration périodique fait en outre perdre des mots de passe,
donc multiplie les réinitialisations, qui sont un chemin d'attaque plus court que le
dictionnaire.

```python
# securite/politique.py
LONGUEUR_MINIMALE = 15
OCTETS_MAXIMAUX = 72  # limite de bcrypt, comptee en octets et non en caracteres
COMPROMIS = {"motdepasse", "123456", "azerty", "qwerty123"}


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

Deux détails valent plus que le reste. La longueur maximale se compte en octets et non en
caractères : soixante-douze caractères accentués dépassent soixante-douze octets, et l'erreur ne
surviendrait qu'à l'écriture de l'empreinte, donc après l'acceptation. Et la comparaison passe
par `casefold`, sans quoi une liste comparée telle quelle laisse passer `MotDePasse`.

La liste du laboratoire est écrite dans le module, ce qui montre le mécanisme sans suffire en
production : là, la vérification interroge un service qui répond sur un préfixe d'empreinte,
sans que le mot de passe ni son empreinte complète quittent le serveur.

<a id="02-v-migrer-un-stockage-existant"></a>

## V. Migrer un stockage existant

Une application réelle arrive rarement avec une base vide : elle arrive avec des empreintes
écrites par un autre code, parfois par un code qui rangeait le clair. Changer de mécanisme ne
doit pas déconnecter les comptes qui ne reviennent pas le jour de la migration.

### A. Le rehachage à la volée

Le point de départ du parcours est un anti-modèle construit pour le laboratoire, sans aucune
donnée réelle : une table `utilisateur` à trois lignes, dont deux portent le mot de passe en
clair. Un stockage en clair n'est pas une dette technique, c'est une fuite déjà consommée : qui
a lu la base a lu les mots de passe, et aucun correctif ne le lui retirera.

| Ce qui est en base | Ce qu'on peut faire | Ce que cela donne |
| --- | --- | --- |
| le clair | hacher tout de suite, en une passe | migration totale, sur une fuite déjà survenue |
| un `sha256` nu | rehacher à la connexion | migration étalée sur les connexions réelles |
| un `bcrypt` d'un autre coût | ne rien faire | la vérification lit le coût dans l'empreinte |

La troisième ligne surprend souvent : le coût est écrit dans l'empreinte, donc une empreinte
ancienne continue de se vérifier après qu'on a relevé le coût du module. Rien à migrer, ce qui
est l'intérêt du format. Pour les deux autres, le rehachage se fait au seul instant où le clair
est disponible : pendant la connexion, juste après une vérification réussie.

```python
# securite/mots_de_passe.py, suite
import hashlib
import hmac


class EmpreinteInconnue(ValueError):
    """Empreinte dont le format n'est reconnu par aucun verificateur."""


def type_empreinte(empreinte: str) -> str:
    """Nomme le format stocke, sans supposer qu'il est a jour."""
    if empreinte.startswith(("$2a$", "$2b$", "$2y$")):
        return "bcrypt"
    if len(empreinte) == 64 and all(c in "0123456789abcdef" for c in empreinte):
        return "sha256"
    return "inconnu"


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

La fonction rend trois issues distinctes, et c'est ce qui la rend testable : accepté sans
réécriture, accepté avec une empreinte neuve, refusé. Un format qu'aucun vérificateur ne
reconnaît lève une erreur nommée plutôt que de rendre faux, car une valeur incompréhensible en
base est un incident, et la confondre avec un mauvais mot de passe ferait chercher au mauvais
endroit. La comparaison du condensat passe par `hmac.compare_digest`, qui ne s'arrête pas au
premier octet différent ; sur soixante-quatre caractères le signal est mince, l'habitude coûte
une ligne.

Deux fautes restent fréquentes, et l'une des deux est irréversible. La première applique
`bcrypt` à une empreinte au lieu du mot de passe : la chaîne devient `bcrypt(sha256(clair))`, la
vérification doit alors reproduire deux transformations pour toujours. La seconde déclare la
migration finie trop tôt : les comptes qui ne se connectent jamais gardent leur ancienne
empreinte, ce qu'un compteur de lignes encore au format ancien rend visible.

<a id="02-exercices"></a>

## Exercices

### Exercice 3 - Remplacer un stockage en clair

Une base de laboratoire porte trois comptes. Les deux premiers ont été écrits avant la mise en
place d'un stockage correct, le troisième respecte déjà le format du chapitre. Aucune de ces
valeurs n'est réelle.

```text
| id | email                    | mot_de_passe                                                 |
| 1  | camille@exemple.test     | Clavecin-42                                                  |
| 2  | dominique@exemple.test   | Clavecin-42                                                  |
| 3  | alix@exemple.test        | $2b$12$Q82l.A19JvIxMk6PlahycOtJUNssyjoy.wBgC5fbGxR5vNRWSDgJS |
```

1. écrivez `hash_password` et `verify_password` avec `bcrypt` au coût 12, et vérifiez que la
   troisième ligne est bien acceptée par votre fonction de vérification ;
2. écrivez le test qui accepte le bon mot de passe, puis celui qui refuse un voisin qui n'en
   diffère que par un caractère ;
3. écrivez le test qui prouve que l'empreinte ne contient pas le clair et qu'elle annonce son
   coût ;
4. réécrivez la table en une passe de migration, puis expliquez pourquoi les lignes 1 et 2 ne
   portent pas la même empreinte après l'opération.

<details>
<summary>Corrigé - Exercice 3</summary>

**1. Les deux fonctions.** Elles sont celles de la section III, et la troisième ligne rend
`True` sans qu'aucun paramètre s'ajoute : le format `bcrypt` transporte son sel et son coût.

**2 et 3. Les trois tests.**

```python
# tests/test_mots_de_passe.py
from securite.mots_de_passe import hash_password, verify_password

CLAIR = "Clavecin-42"


def test_bon_mot_de_passe_accepte():
    empreinte = hash_password(CLAIR)
    assert verify_password(CLAIR, empreinte) is True


def test_mauvais_mot_de_passe_refuse():
    empreinte = hash_password(CLAIR)
    assert verify_password("Clavecin-43", empreinte) is False


def test_empreinte_ne_contient_pas_le_clair():
    empreinte = hash_password(CLAIR)
    assert CLAIR not in empreinte
    assert empreinte.startswith("$2b$12$")
    assert len(empreinte) == 60
```

Le voisin d'un caractère est le cas qui compte : c'est celui qu'obtient un attaquant en essayant
les variantes d'un mot de passe déjà connu.

**4. La migration, et les deux empreintes.** La passe hache chaque clair une fois, puis n'écrit
plus que des empreintes. Les lignes 1 et 2 portent le même mot de passe et pourtant deux
empreintes différentes, parce que `gensalt` tire un sel neuf à chaque appel : c'est ce qui
empêche une liste précalculée de casser les deux comptes d'un seul calcul.

Le banc de ce chapitre, tests des exercices 3 et 5 confondus, rend la ligne suivante.

```text
$ python -m pytest -q
......                                                                   [100%]
6 passed in 1.98s
```

</details>

### Exercice 4 - Mesurer l'effet du coût

Le script de la section II.B est rejoué sur trois coûts, 10, 12 et 14.

1. relevez les trois durées obtenues sur votre machine, et donnez le rapport entre le coût 12
   et le coût 10 ;
2. dites quelle durée vous obtiendriez au coût 16, par le calcul et sans exécuter ;
3. concluez en une phrase chiffrée sur le coût à retenir pour une application qui reçoit
   cinquante connexions par minute ;
4. expliquez pourquoi le script garde le minimum de trois séries plutôt que la moyenne.

<details>
<summary>Corrigé - Exercice 4</summary>

**1. Les trois durées, et le rapport.** Mesurées sur la machine de ce chapitre.

```text
cout 10 : 56 ms par verification
cout 12 : 292 ms par verification
cout 14 : 961 ms par verification
```

Le rapport entre 12 et 10 vaut environ 5,2 ici, pour un facteur théorique de 4 : deux incréments
de coût multiplient le nombre d'itérations par quatre exactement, pas la durée au millième. Entre
12 et 14, le même rapport vaut 3,3, de l'autre côté du 4. Ces écarts ne sont pas un processus
parasite, que le minimum de trois séries écarte déjà : ils viennent de la machine elle-même, où
deux séries du même coût ne durent pas exactement pareil d'un passage à l'autre. Le facteur 4
sert donc à prévoir un ordre de grandeur, jamais une durée à la milliseconde.

**2. Le coût 16.** Le coût est un exposant de deux, donc passer de 14 à 16 multiplie encore par
quatre : 961 fois 4, soit près de quatre secondes par vérification.

**3. La phrase à retenir.** À cinquante connexions par minute, un coût de 292 millisecondes
consomme un quart de seconde de processeur par utilisateur, ce qui reste dans la capacité d'une
unité de calcul ; un coût de 14 la saturerait sur une rafale de tentatives, et c'est cette
saturation qui fait de la limitation de débit une nécessité.

**4. Le minimum plutôt que la moyenne.** La machine est partagée, et d'autres processus gonflent
certaines séries sans qu'aucune ligne du script n'ait changé. Le minimum écarte ces séries ; une
moyenne les incorpore et fait dépendre la valeur publiée de la charge du moment.

</details>

### Exercice 5 - Le test qui refuse une empreinte ancienne

Le module porte la fonction `verifier_et_migrer` de la section V et son type de retour
`tuple[bool, str | None]`.

1. écrivez le test qui prouve qu'une empreinte `sha256` n'est jamais considérée comme à jour ;
2. écrivez le test qui prouve qu'un mauvais mot de passe sur une empreinte ancienne ne
   déclenche aucune réécriture ;
3. écrivez le test qui prouve qu'une valeur d'un format inconnu lève une erreur nommée, et non
   un refus ordinaire ;
4. dites ce que ces trois tests protègent, qu'un test de simple vérification ne protégerait pas.

<details>
<summary>Corrigé - Exercice 5</summary>

**1 et 2. L'empreinte ancienne, et le refus sans réécriture.**

```python
import hashlib

from securite.mots_de_passe import type_empreinte, verifier_et_migrer, verify_password

CLAIR = "Clavecin-42"


def test_empreinte_sha256_pas_consideree_comme_a_jour():
    ancienne = hashlib.sha256(CLAIR.encode()).hexdigest()
    assert type_empreinte(ancienne) == "sha256"
    accepte, nouvelle = verifier_et_migrer(CLAIR, ancienne)
    assert accepte is True
    assert nouvelle is not None
    assert nouvelle.startswith("$2b$12$")
    assert verify_password(CLAIR, nouvelle) is True


def test_mauvais_mot_de_passe_sur_empreinte_ancienne_ne_migre_pas():
    ancienne = hashlib.sha256(CLAIR.encode()).hexdigest()
    accepte, nouvelle = verifier_et_migrer("Clavecin-43", ancienne)
    assert accepte is False
    assert nouvelle is None
```

La dernière assertion du premier test est celle qui manque le plus souvent : elle vérifie que
l'empreinte réécrite est utilisable, et non seulement qu'elle a la bonne tête. La seconde du
second protège d'une fonction qui rendrait toujours une empreinte neuve et écraserait le mot de
passe d'un compte à chaque tentative ratée.

**3. Le format inconnu.**

```python
import pytest

from securite.mots_de_passe import EmpreinteInconnue


def test_format_inconnu_leve_une_erreur_nommee():
    with pytest.raises(EmpreinteInconnue):
        verifier_et_migrer(CLAIR, "mot-de-passe-en-clair")
```

**4. Ce que ces tests protègent.** Un test de vérification dit qu'un bon mot de passe passe et
qu'un mauvais échoue ; il ne dit rien du devenir de la valeur stockée. Ces trois tests portent
sur l'écriture : le format ancien est reconnu comme tel, la réécriture n'a lieu que sur une
connexion réussie, et une valeur que personne ne sait lire provoque un incident nommé au lieu de
se faire passer pour un mot de passe faux. C'est la partie de la migration qui abîme les comptes,
et la seule que la relecture ne voit pas.

</details>

---

[← Chapitre précédent](01-authentification-principes.md) · [Sommaire](Readme.md) · [Chapitre suivant →](03-sessions-cookies.md)
