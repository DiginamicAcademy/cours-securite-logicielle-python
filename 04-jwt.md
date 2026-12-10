[← Chapitre précédent](03-sessions-cookies.md) · [Sommaire](Readme.md) · [Chapitre suivant →](05-autorisation.md)

# 04 - Jetons JWT : émettre, transmettre, valider

## Objectifs

Une session tenait son état côté serveur : le cookie ne portait qu'un identifiant opaque, et chaque
requête le relisait en base. Le jeton JWT (JSON Web Token) renverse la charge : c'est la requête qui
porte l'identité, et le serveur la vérifie sans rien garder. Reste à savoir ce qu'une signature
prouve exactement, et ce qu'elle laisse à découvert.

À l'issue de ce chapitre, vous serez capable de :

- décrire les trois segments d'un jeton et distinguer signature et chiffrement ;
- choisir les claims qui portent une décision, et laisser les autres dehors ;
- valider un jeton en imposant l'algorithme, la clé, l'audience et l'émetteur ;
- provoquer trois refus : signature invalide, jeton expiré, mauvaise audience ;
- expliquer la durée de vie, le renouvellement et la révocation d'un jeton sans état.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

Les sorties citées dans ce chapitre ont été obtenues avec Python 3.13 et PyJWT 2.15.1, sur une paire
de clés RSA (Rivest, Shamir, Adleman) de 2048 bits. Les messages d'erreur appartiennent à la
bibliothèque et changent avec elle ; les noms d'exception, eux, sont stables.

## Sommaire

- [I. Structure et ce que la signature garantit](#04-i-structure-et-ce-que-la-signature-garantit)
- [II. Les claims qui portent une décision](#04-ii-les-claims-qui-portent-une-décision)
- [III. Valider en imposant l'algorithme et les clés](#04-iii-valider-en-imposant-lalgorithme-et-les-clés)
- [IV. Durée de vie, renouvellement, révocation](#04-iv-durée-de-vie-renouvellement-révocation)
- [V. Où stocker le jeton côté client](#04-v-où-stocker-le-jeton-côté-client)
- [Exercices](#04-exercices)

<a id="04-i-structure-et-ce-que-la-signature-garantit"></a>

## I. Structure et ce que la signature garantit

Une session vivait dans une table : la requête portait un identifiant, le serveur retrouvait le
reste. Un jeton déplace ce contenu dans la requête elle-même, et le remet sous les yeux de qui le
reçoit. La première question n'est donc pas comment le signer, mais ce qu'un lecteur en tire sans
aucune clé.

### A. Trois segments, un encodage, pas un chiffrement

Un jeton est une chaîne de trois segments séparés par des points. Chacun est un objet JSON
(JavaScript Object Notation) encodé en base64url, la variante de base64 qui remplace les deux
caractères réservés dans une adresse. L'encodage se défait sans clé, avec la seule fonction
`base64.urlsafe_b64decode`, complétée du remplissage que le segment a perdu.

Le jeton émis plus loin dans ce chapitre se lit ainsi, tel qu'obtenu :

```text
segment 1 (en-tête)  : {"alg":"RS256","typ":"JWT"}
segment 2 (charge)   : {"iss":"reservation-labo","sub":"u-001","aud":"api-reservation","iat":1796891029,"exp":1796891929,"jti":"b52719a8-e922-4866-a1bc-7adc1c64f494"}
segment 3 (signature): 342 caractères
```

| Segment | Ce qu'il contient | Lisible sans clé | Ce qu'il prouve |
| --- | --- | --- | --- |
| 1 | l'algorithme et le type | oui | rien |
| 2 | les claims | oui | rien |
| 3 | la signature des deux premiers | non | qui a signé, et que rien n'a bougé |

![Les trois segments d'un jeton, ce que chacun contient et ce qu'il prouve. Ce qui change : les deux premiers se lisent sans aucune clé, donc rien de ce qui y figure ne peut être tenu pour secret.](assets/svg/anatomie-jwt.svg)

Ce que la signature garantit tient en une phrase : les deux premiers segments sont exactement ceux
que le détenteur de la clé privée a signés. Une charge utile réécrite à la main, l'en-tête et la
signature d'origine conservés, est refusée à la validation, et le message obtenu est
`InvalidSignatureError -> Signature verification failed`.

Ce qu'elle ne garantit pas est plus long. Elle ne cache rien : celui qui porte un jeton en lit
toujours le contenu. Elle ne dit pas qui le tient, seulement à qui il a été émis, et elle ne dit pas
que les claims sont à jour, sinon par les dates qu'il porte.

Le jeton obtenu mesure 571 caractères pour une paire de 2048 bits, dont 342 de signature : un objet
à transporter à chaque requête, jamais à recopier dans une adresse ni dans un journal.

> ⚠️ Signé n'est pas chiffré. Un jeton dont la signature est parfaite étale sa charge utile à
> quiconque le reçoit. Ce qui entre dans la charge utile doit donc rester sans valeur pour un
> lecteur : un identifiant de compte, une audience, des dates, et rien qui demande à être
> protégé.

<a id="04-ii-les-claims-qui-portent-une-décision"></a>

## II. Les claims qui portent une décision

Un claim n'existe que si un code le lit. La question n'est donc pas ce qu'un jeton peut contenir,
mais quelles décisions reposent sur chacun : un claim que personne ne vérifie est un commentaire, et
il traversera toutes les évolutions de l'application sans que rien ne signale qu'il ne sert à rien.

### A. iss, sub, aud, exp, iat, jti

L'émission écrit six claims, et chacun répond à une question que la validation posera.

```python
# app/security/jetons.py
from datetime import UTC, datetime, timedelta
from typing import Any
from uuid import uuid4

import jwt

ALGO = "RS256"
EMETTEUR = "reservation-labo"
AUDIENCE = "api-reservation"
DUREE_ACCES = timedelta(minutes=15)


def emettre(sub: str, cle_privee: str) -> str:
    """Émet un jeton d'accès d'un quart d'heure pour un utilisateur."""
    maintenant = datetime.now(UTC)
    return jwt.encode(
        {
            "iss": EMETTEUR,
            "sub": sub,
            "aud": AUDIENCE,
            "iat": maintenant,
            "exp": maintenant + DUREE_ACCES,
            "jti": str(uuid4()),
        },
        cle_privee,
        algorithm=ALGO,
    )
```

| Claim | Nom | La décision qui repose dessus | Sans lui |
| --- | --- | --- | --- |
| `iss` | issuer, l'émetteur | refuser un jeton venu d'un autre service | n'importe quel émetteur passe |
| `sub` | subject, le porteur | retrouver le compte local, et lui seul | le jeton ne désigne personne |
| `aud` | audience, le destinataire | empêcher qu'un jeton émis pour ailleurs serve ici | le jeton vaut partout |
| `exp` | expiration | borner la durée pendant laquelle un vol sert | le jeton vaut indéfiniment |
| `iat` | issued at, l'émission | refuser un jeton trop ancien, dater un incident | aucune borne, aucun diagnostic |
| `jti` | JWT ID, l'identifiant du jeton | inscrire ce jeton précis sur une liste de révocation | aucune prise pour révoquer |

Les quatre premiers portent une décision, les deux derniers la rendent possible. Un claim présent
n'est pas un claim vérifié, et la nuance se mesure : un jeton émis sans `exp` est rendu avec ses
claims, alors que le même jeton, la liste `options={"require": ["exp", ...]}` posée, rend
`MissingRequiredClaimError -> Token is missing the "exp" claim`.

Ce qui reste dehors tient en trois lignes : rien de secret, rien de personnel au-delà d'un
identifiant, rien qui doive rester à jour. Un rôle recopié dans un jeton est figé pour toute sa
durée, et une rétrogradation décidée entre-temps n'aura pas eu lieu tant qu'il vaut.

<a id="04-iii-valider-en-imposant-lalgorithme-et-les-clés"></a>

## III. Valider en imposant l'algorithme et les clés

Le jeton arrive du client, donc du côté qu'on ne contrôle pas. La validation est le seul endroit du
code où cette chaîne reçue devient une décision, et le seul où elle doit refuser avant de lire.

### A. Liste fermée d'algorithmes, clé par usage

PyJWT refuse de décoder sans qu'on nomme les algorithmes acceptés, et le message obtenu le dit :

```text
DecodeError -> It is required that you pass in a value for the "algorithms" argument when calling decode().
```

La liste s'écrit donc une fois dans le code, sous forme de constante ; déduite du jeton reçu, elle
laisserait le client choisir la règle qui le vérifie.

|  | `RS256` | `HS256` |
| --- | --- | --- |
| Qui signe | la clé privée d'une paire | une clé partagée |
| Qui vérifie | la clé publique, distribuable | la même clé partagée |
| Ce qu'un vol de la clé de vérification permet | vérifier, rien de plus | signer, donc émettre |
| Quand le choisir | un émetteur, plusieurs vérificateurs | un seul processus qui émet et vérifie |

L'application de réservation prend `RS256` : la route de connexion détient la clé privée, le reste
du code ne détient que la clé publique. Une clé publique volée ne permet pas de fabriquer un jeton,
ce qui n'est pas vrai d'une clé partagée. La paire se génère en local, une fois, et son dossier
entre dans `.gitignore` avant le premier `git add`, pas après : une fois le fichier dans l'index,
l'ignorer ne le retire plus.

### B. L'algorithme déclaré et la clé confondue

Deux erreurs classiques se ressemblent par ce qu'elles laissent passer : un jeton qui n'aurait
jamais dû être accepté, fabriqué par quelqu'un qui ne détient aucune clé privée.

1. L'algorithme déduit du jeton. L'en-tête est écrit par qui fabrique le jeton, donc par une
   donnée non fiable. Une validation qui lit `alg` dans l'en-tête et l'ajoute à sa liste accepte
   l'algorithme que le fabricant a choisi, et la règle de vérification suit le jeton au lieu de
   le contraindre.
2. La clé confondue. Un vérificateur qui tend sa clé publique à un algorithme à clé partagée, ou
   l'inverse, accepte une signature que peut produire quiconque détient cette clé publique. Les
   deux familles de clés ne se remplacent pas, et rien dans la bibliothèque ne les distingue à
   la place du développeur.

Les deux se ferment par la même ligne, écrite une fois pour toutes dans le module :

```python
ALGO = "RS256"  # la constante du module, jamais une valeur lue dans le jeton

entete = jwt.get_unverified_header(jeton)  # diagnostic, jamais une décision
charges = jwt.decode(jeton, CLE_PUBLIQUE, algorithms=[ALGO])
```

Il reste trois impositions à ajouter, et elles ne se comportent pas toutes de la même façon. La
mesure tranche : sans `audience`, un jeton qui porte un claim `aud` est refusé
(`InvalidAudienceError -> Invalid audience`) ; sans `issuer`, le même jeton émis par
`autre-service` est rendu avec ses claims et sans erreur. PyJWT exige une audience dès
qu'il en voit une, et ne compare l'émetteur que si on le lui nomme.

> ⚠️ L'émetteur ne se vérifie pas de lui-même. Un jeton signé par la bonne clé et qui se déclare
> émis ailleurs passe la validation tant que `issuer` n'est pas imposé. Le contrôle qui n'est pas
> écrit n'existe pas, et l'audience plus stricte que lui ne le remplace pas.

<a id="04-iv-durée-de-vie-renouvellement-révocation"></a>

## IV. Durée de vie, renouvellement, révocation

Un jeton sans état échappe au serveur : rien en base ne le retient, donc rien ne permet de le
reprendre. Ce qui reste réglable est la durée pendant laquelle il vaut, et l'endroit où l'on accepte
de réintroduire un état pour l'interrompre.

### A. Un accès court, un rafraîchissement à part

Un jeton d'accès vit peu : quinze minutes dans l'application de réservation. La durée n'est pas un
confort, c'est le seul frein disponible sur un jeton volé tant qu'aucune révocation n'existe, et
elle se choisit en fonction de ce qu'un vol permettrait pendant ce temps.

Le rafraîchissement est un second jeton, distinct par sa durée et par son audience. Il porte une
autre valeur d'`aud` et ne passe donc pas la validation du jeton d'accès, quand bien même il serait
signé par la même clé. Il vit plus longtemps, parce qu'il ne sert qu'à en obtenir un neuf, et il se
range ailleurs, dans un cookie que le script du client ne lit pas.

Chaque usage le remplace : l'ancien est marqué consommé, le nouveau est émis. Un rafraîchissement
présenté deux fois signale une copie, et la réponse raisonnable est de révoquer la famille entière,
puisque celui qui détient la copie en obtiendra d'autres.

### B. Révoquer par liste, par version ou par jti

Révoquer, pour un jeton sans état, veut toujours dire réintroduire un état. Trois endroits sont
possibles, et le choix porte sur le coût de lecture, pas sur l'élégance.

| Moyen | Ce qu'on stocke | Ce que ça coûte | Ce que ça ne fait pas |
| --- | --- | --- | --- |
| liste des `jti` révoqués | le `jti` et son `exp` | une lecture par requête, bornée par la durée de vie | rien au-delà de l'expiration, et la liste grossit |
| version par compte | un entier dans la ligne du compte, recopié en claim | une lecture par requête | ne vise qu'un compte, jamais un jeton précis |
| liste des `jti` valides | chaque jeton émis | une écriture à chaque émission | c'est une session, sous un autre nom |

La liste des `jti` révoqués se purge sur `exp` : passé l'expiration, le jeton est refusé de toute
façon et la ligne ne protège plus rien. Sans cette purge, la table devient le journal de tout ce qui
a été déconnecté, et elle se met à conserver des données personnelles sans raison.

La version par compte est la moins coûteuse à écrire : un entier dans la ligne du compte, recopié en
claim à l'émission, comparé à chaque validation. L'incrémenter invalide d'un coup tous les jetons
d'un compte, ce qui suffit pour une déconnexion et pour un changement de mot de passe.

![Le trajet d'un jeton, de l'émission à la révocation, avec le rafraîchissement qui remplace à chaque usage. Ce qui change : la révocation d'un jeton sans état passe toujours par un état réintroduit, et le choix porte sur son coût de lecture.](assets/svg/cycle-de-vie-jeton.svg)

<a id="04-v-où-stocker-le-jeton-côté-client"></a>

## V. Où stocker le jeton côté client

Le jeton est un porteur : qui le détient l'est. L'endroit où le client le range décide de ce qu'un
script hostile pourra en faire, et il n'existe pas de bon choix dans l'absolu, seulement des choix
dont on connaît le coût.

### A. Mémoire, cookie, stockage local

| Emplacement | Survit à un rechargement | Lisible par un script de la page | Envoyé automatiquement | Ce qu'une page compromise permet |
| --- | --- | --- | --- | --- |
| variable en mémoire | non | le temps de la page | non | rien de durable, le jeton meurt avec l'onglet |
| cookie `HttpOnly` | oui | non | oui | agir à la place du porteur, donc CSRF (Cross-Site Request Forgery) |
| stockage local | oui | oui | non | lire le jeton et le rejouer ailleurs, par XSS (Cross-Site Scripting) |

Le stockage local est le plus commode et le plus exposé : il survit à la fermeture, et toute
injection de script dans la page le lit. Le cookie `HttpOnly` retire ce risque et en crée un autre,
parce qu'il part avec chaque requête vers son domaine : c'est `SameSite` qui borne ce que le
navigateur accepte d'envoyer depuis un autre site, et c'est pourquoi un cookie d'authentification se
règle avec ses trois attributs à la fois.

L'application de réservation n'a pas de client navigateur : le jeton voyage dans l'en-tête
`Authorization`, et la question du rangement appartient au frontal qui viendra. Pour un
script, elle se réduit à deux règles : ne pas écrire le jeton dans un fichier, et ne jamais le
recopier dans un journal, qui se lit plus longtemps que la session qu'il décrit.

> ⚠️ Le stockage local n'est pas un coffre. Un jeton y reste après la fermeture de l'onglet, et
> une seule injection de script dans la page suffit à le lire. C'est le premier endroit qu'un
> attaquant regarde, avant même le cookie.

<a id="04-exercices"></a>

## Exercices

### Exercice 8 - Valider un jeton en imposant quatre paramètres

Un collègue a écrit la validation en s'arrêtant à l'algorithme : il nomme la liste, il nomme la clé,
et rien d'autre.

```python
def valider(jeton: str, cle_publique: str) -> dict[str, Any]:
    """Valide un jeton reçu et rend sa charge utile, ou lève une erreur PyJWT."""
    return jwt.decode(jeton, cle_publique, algorithms=[ALGO])
```

La paire de clés de labo se génère une fois, hors du dépôt, en deux commandes.

```bash
mkdir -p cles
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out cles/jwt_privee.pem
openssl rsa -pubout -in cles/jwt_privee.pem -out cles/jwt_publique.pem
```

1. générez la paire, puis vérifiez que le dossier des clés est ignoré par Git avant de signer
   quoi que ce soit ;
2. émettez un jeton pour `u-001` avec la fonction `emettre` de la section II, validez-le avec la
   fonction du collègue, et rendez la liste des claims reçus ainsi que la longueur du jeton ;
3. ajoutez à la validation l'audience, l'émetteur et la présence des cinq claims requis, et
   rendez la fonction complète ;
4. retirez l'audience et mesurez ; remettez-la, retirez l'émetteur, et mesurez à nouveau avec un
   jeton émis pour `autre-service`. Expliquez l'écart entre les deux mesures.

<details>
<summary>Corrigé - Exercice 8</summary>

**1. La paire de clés.** Les deux commandes écrivent `cles/jwt_privee.pem` et
`cles/jwt_publique.pem`, et la ligne `cles/` posée dans `.gitignore` avant le premier
`git add` suffit à tenir la clé privée hors du dépôt. L'ignorer après avoir généré
laisserait le fichier dans l'index, donc chez tous ceux qui ont déjà cloné.

**2. L'émission et la validation.**

```python
from pathlib import Path

PRIVEE = Path("cles/jwt_privee.pem").read_text()
PUBLIQUE = Path("cles/jwt_publique.pem").read_text()

jeton = emettre("u-001", PRIVEE)
print("longueur du jeton :", len(jeton), "caractères")
print("claims reçus      :", sorted(valider(jeton, PUBLIQUE)))
```

Le rendu obtenu :

```text
longueur du jeton : 571 caractères
claims reçus      : ['aud', 'exp', 'iat', 'iss', 'jti', 'sub']
```

**3. La validation complète**, à la suite de la fonction de la section II, avec les trois constantes
du module.

```python
def valider(jeton: str, cle_publique: str) -> dict[str, Any]:
    """Valide un jeton reçu et rend sa charge utile, ou lève une erreur PyJWT."""
    return jwt.decode(
        jeton,
        cle_publique,
        algorithms=[ALGO],
        audience=AUDIENCE,
        issuer=EMETTEUR,
        options={"require": ["exp", "iat", "iss", "sub", "aud"]},
    )
```

La signature de la fonction ne change pas, et c'est le point : une validation qui ignore l'audience
et l'émetteur a la même forme qu'une validation qui les impose, et rien dans l'appelant ne signale
ce qui manque.

**4. Les deux mesures.** Audience retirée :

```text
InvalidAudienceError -> Invalid audience
```

Émetteur retiré, jeton émis par `autre-service`, rendu tel qu'obtenu :

```text
{'iss': 'autre-service', 'sub': 'u-001', 'aud': 'api-reservation', 'iat': 1796891029, 'exp': 1796891929}
```

L'écart tient à la forme du claim. Un `aud` se reconnaît à sa présence, et PyJWT refuse un jeton qui
en porte un dès lors qu'il ne sait pas à qui le jeton s'adresse : l'absence de paramètre devient une
erreur. Un `iss` ne se vérifie qu'en le comparant à une valeur connue, et sans cette valeur il n'y a
rien à comparer, donc rien à refuser. Le premier contrôle est acquis par défaut, le second doit être
écrit.

</details>

### Exercice 9 - Trois refus, trois noms

La fonction `emettre` de la section II ne produit que des jetons valides. Le même `jwt.encode`
accepte une charge utile écrite à la main, ce qui permet de fabriquer les cas limites à partir de la
clé privée de labo.

Produisez trois jetons : un signé par une autre paire de clés, un dont l'expiration est passée d'une
minute, un émis pour une autre audience. Pour chacun, validez-le, relevez le nom de l'exception et
son message, puis dites ce que l'application répond à son client.

<details>
<summary>Corrigé - Exercice 9</summary>

Les trois jetons se construisent avec la même charge utile, dont on ne change qu'un élément. La
seconde paire se génère par la même commande, enregistrée dans `cles/autre_privee.pem`.

```python
from datetime import UTC, datetime, timedelta
from pathlib import Path
from typing import Any

import jwt

from app.security.jetons import ALGO, AUDIENCE, EMETTEUR, valider

PRIVEE = Path("cles/jwt_privee.pem").read_text()
PUBLIQUE = Path("cles/jwt_publique.pem").read_text()
maintenant = datetime.now(UTC)

AUTRE_PRIVEE = Path("cles/autre_privee.pem").read_text()


def charges(audience: str = AUDIENCE, secondes: int = 900) -> dict[str, Any]:
    """Charge utile d'un jeton d'accès, avec une durée et une audience réglables."""
    return {
        "iss": EMETTEUR, "sub": "u-001", "aud": audience,
        "iat": maintenant, "exp": maintenant + timedelta(seconds=secondes),
    }


cas = {
    "signé par une autre clé": jwt.encode(charges(), AUTRE_PRIVEE, algorithm=ALGO),
    "expiré depuis une minute": jwt.encode(charges(secondes=-60), PRIVEE, algorithm=ALGO),
    "émis pour une autre API": jwt.encode(
        charges(audience="api-facturation"), PRIVEE, algorithm=ALGO
    ),
}

for libelle, jeton in cas.items():
    try:
        valider(jeton, PUBLIQUE)
    except jwt.PyJWTError as erreur:
        print(f"{libelle:26} -> {type(erreur).__name__} : {erreur}")
```

Le relevé obtenu :

```text
signé par une autre clé    -> InvalidSignatureError : Signature verification failed
expiré depuis une minute   -> ExpiredSignatureError : Signature has expired
émis pour une autre API    -> InvalidAudienceError : Audience doesn't match
```

Les trois exceptions descendent de `jwt.PyJWTError`, ce qui permet de les traiter en un seul
`except` sans perdre le nom de chacune. L'application répond `401` pour les trois, avec l'enveloppe
`{code, message}` du socle et le même message : les distinguer dirait à qui essaie si sa signature
était bonne. Le détail part au journal, avec le nom de l'exception.

</details>

### Exercice 10 - Le test qui échoue avant le correctif

Un service voisin a copié ce module et retiré un paramètre de la validation. Voici son `valider`, sa
suite de tests ne contient aucun test d'émetteur, et la fonction passe toutes les campagnes.

```python
def valider(jeton: str, cle_publique: str) -> dict[str, Any]:
    """Valide un jeton reçu et rend sa charge utile, ou lève une erreur PyJWT."""
    return jwt.decode(
        jeton,
        cle_publique,
        algorithms=[ALGO],
        audience=AUDIENCE,
        options={"require": ["exp", "iat", "iss", "sub", "aud"]},
    )
```

1. écrivez le test qui prouve le défaut : un jeton signé par la clé de labo, dont le claim `iss`
   vaut `autre-service`, doit être refusé ;
2. lancez la campagne et relevez la ligne exacte de l'échec ;
3. ajoutez le paramètre manquant, relancez, et rendez le résumé des deux campagnes ;
4. le jeton de votre test porte aussi une audience fausse : le test mesurerait-il les deux
   défauts ? Mesurez, puis concluez sur ce qu'un jeton de test doit contenir.

<details>
<summary>Corrigé - Exercice 10</summary>

**1. Le test, écrit avant le correctif.**

```python
# tests/test_jetons.py
from datetime import UTC, datetime, timedelta
from pathlib import Path

import jwt
import pytest

from app.security.jetons import AUDIENCE, valider

PRIVEE = Path("cles/jwt_privee.pem").read_text()
PUBLIQUE = Path("cles/jwt_publique.pem").read_text()


def test_jeton_emis_par_un_autre_emetteur_refuse() -> None:
    """Un jeton signé par la bonne clé mais émis ailleurs est refusé."""
    maintenant = datetime.now(UTC)
    jeton = jwt.encode(
        {
            "iss": "autre-service",
            "sub": "u-001",
            "aud": AUDIENCE,
            "iat": maintenant,
            "exp": maintenant + timedelta(minutes=15),
        },
        PRIVEE,
        algorithm="RS256",
    )
    with pytest.raises(jwt.InvalidIssuerError):
        valider(jeton, PUBLIQUE)
```

La clé privée se lit depuis `cles/` et ne se recopie jamais dans le test : un dépôt de tests qui
embarque une clé embarque le droit de signer pendant toute la vie du dépôt.

**2. La campagne avant le correctif.**

```text
E       Failed: DID NOT RAISE InvalidIssuerError
FAILED tests/test_jetons.py::test_jeton_emis_par_un_autre_emetteur_refuse
1 failed
```

Le message nomme la cause sans détour : la validation n'a rien levé, donc elle a accepté un jeton
qu'un autre service a émis. Le défaut est prouvé avant d'être corrigé, seul ordre qui garantisse que
le test mesure quelque chose.

**3. Le correctif et la campagne après.** Le paramètre `issuer=EMETTEUR` ajouté à l'appel de la
section III, la même campagne rend `1 passed`.

**4. Deux défauts dans un jeton.** Même mesure, le jeton portant `autre-service` en émetteur et
`api-facturation` en audience :

```text
InvalidIssuerError : Invalid issuer
```

Une seule exception sort, et c'est la première vérification qui tranche : sur ce jeton, l'émetteur
est contrôlé avant l'audience. Deux défauts dans un même jeton ne prouvent donc qu'un défaut, celui
que la bibliothèque regarde en premier, et le jour où il est corrigé le test passe au vert alors que
le second est toujours là.

</details>

---

[← Chapitre précédent](03-sessions-cookies.md) · [Sommaire](Readme.md) · [Chapitre suivant →](05-autorisation.md)
