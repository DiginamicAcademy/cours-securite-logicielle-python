[← Chapitre précédent](02-mots-de-passe.md) · [Sommaire](Readme.md) · [Chapitre suivant →](04-jwt.md)

# 03 - Sessions et cookies

## Objectifs

Le chapitre précédent a rendu le mot de passe vérifiable sans jamais le conserver en clair.
Cette vérification tranche une question, celle de l'identité du demandeur, puis elle
s'efface : le protocole HTTP (HyperText Transfer Protocol) ne garde aucune mémoire de la
requête précédente. Une application qui répond à un utilisateur identifié doit donc porter
elle-même cet état, et le seul endroit où un navigateur accepte qu'on le lui rende est un
cookie.

À l'issue de ce chapitre, vous serez capable de :

- décrire le cycle de vie d'une session, de la création à la déconnexion ;
- stocker un identifiant opaque côté serveur et rien d'autre dans le cookie ;
- poser les attributs `Secure`, `HttpOnly` et `SameSite` et dire ce que chacun empêche ;
- reconnaître une fixation de session et la défaire par rotation ;
- décider si CSRF concerne une API, et avec quel moyen.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

> ℹ️ Versions des sorties citées. Les en-têtes et les résumés de campagne reproduits ici ont
> été obtenus sous Python 3.13.5, FastAPI 0.166.0, Starlette 1.10.0 et Pydantic 2.14.4. Un
> ordre d'attributs, un message d'erreur ou un libellé d'avertissement peut changer d'une
> version à l'autre : c'est le comportement qui fait règle, pas la chaîne exacte.

## Sommaire

- [I. Le cycle de vie d'une session](#03-i-le-cycle-de-vie-d-une-session)
- [II. Un identifiant opaque, un état côté serveur](#03-ii-un-identifiant-opaque-un-état-côté-serveur)
- [III. Les trois attributs qui protègent](#03-iii-les-trois-attributs-qui-protègent)
- [IV. Fixation de session et rotation](#03-iv-fixation-de-session-et-rotation)
- [V. CSRF, et ce que SameSite ne couvre pas](#03-v-csrf-et-ce-que-samesite-ne-couvre-pas)
- [Exercices](#03-exercices)

<a id="03-i-le-cycle-de-vie-d-une-session"></a>

## I. Le cycle de vie d'une session

Une session est un état que le serveur garde entre deux requêtes, et un identifiant qui
désigne cet état. Le mot ne nomme ni un fichier, ni un algorithme : il nomme le fait qu'une
information survit à la requête qui l'a créée. Le cookie ne porte que l'identifiant, et c'est
délibérément qu'il ne porte rien d'autre.

### A. Création, expiration, déconnexion

Trois moments décident du comportement d'une session, et chacun se lit dans le code à un
endroit précis.

| Moment | Ce que le serveur fait | Ce que le client possède ensuite |
| --- | --- | --- |
| Connexion | vérifie le mot de passe, ouvre une ligne de session, rend un identifiant | un cookie qui porte cet identifiant |
| Requête suivante | retrouve la ligne, vérifie qu'elle n'est pas expirée, la rend à la route | le même cookie |
| Déconnexion | supprime la ligne, demande au client d'oublier le cookie | un cookie vidé, sans valeur |

![Le cycle d'une session dans l'ordre, avec la rotation au moment de la connexion et la suppression de la ligne à la déconnexion. Ce qui change : le cookie ne porte qu'un identifiant, et la déconnexion n'est réelle que si la ligne disparaît.](assets/svg/sequence-session.svg)

L'état vit côté serveur, dans une table. Une session rangée dans un dictionnaire Python au
niveau du module fonctionne jusqu'au prochain redémarrage : toutes les sessions disparaissent
d'un coup, et les utilisateurs sont déconnectés sans qu'aucune ligne de code ne l'ait annoncé.
Le même défaut se voit avec plusieurs processus : un identifiant créé par l'un est inconnu de
l'autre, et la requête suivante tombe sur un 401 une fois sur deux.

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

`cree_le` et `expire_le` sont deux colonnes distinctes, et non une seule, parce qu'elles
répondent à deux questions différentes : depuis quand dure la session, et jusqu'à quand elle
vaut. La première sert à appliquer une durée maximale absolue, la seconde à faire tomber une
session inactive. Une application sérieuse tient les deux, et la plus courte gagne.
`SessionDep` désigne la dépendance qui rend la session de base, celle sur laquelle les
requêtes s'écrivent : `Annotated[Session, Depends(get_session)]`.

```python
# app/services/sessions.py
import secrets
from datetime import datetime, timedelta, timezone

DUREE_INACTIVITE = timedelta(minutes=30)
DUREE_MAXIMALE = timedelta(hours=12)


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

L'expiration se repousse à chaque lecture réussie, sans dépasser la durée maximale.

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

Sur un bac à sable qui applique cette règle, une session récente gagne bien trente minutes à
chaque lecture ; arrivée à onze heures quarante-cinq de vie, elle n'en gagne plus que quinze,
et l'utilisateur devra se reconnecter au plafond. Sans report du tout, l'utilisateur actif se
retrouve déconnecté en pleine saisie après trente minutes, ce qui est le premier motif
d'ouverture d'un ticket sur un intranet.

La déconnexion, elle, doit détruire la ligne et pas seulement le cookie. Un client qui garde
une copie du cookie après la déconnexion retrouve une session vivante si le serveur s'est
contenté de demander au navigateur de l'oublier. La suppression en base est ce qui rend la
déconnexion réelle.

<a id="03-ii-un-identifiant-opaque-un-état-côté-serveur"></a>

## II. Un identifiant opaque, un état côté serveur

Entre le moment où le serveur écrit le cookie et celui où il le relit, ce cookie appartient
au client. Il peut le lire, le modifier, le recopier, le transmettre. Toute donnée qui y est
placée doit donc être considérée comme publique et comme modifiable, quelle que soit la
précaution prise à l'écriture.

### A. Ce qu'on ne met pas dans le cookie

Les tentations sont toujours les mêmes, et elles se reconnaissent à ce qu'elles évitent une
requête à la base.

| Ce que le cookie porterait | Ce que cela coûte |
| --- | --- |
| `utilisateur=3` | la valeur passe à 4, et l'on devient quelqu'un d'autre |
| `role=admin` | le rôle n'est plus vérifié côté serveur, il est affirmé par le client |
| une charge utile en base64 | base64 est un encodage, pas un chiffrement : elle se décode en une ligne |
| l'identifiant de session | rien, à une condition : qu'il soit imprévisible |

Un cookie signé corrige la modification, pas la lecture : la signature garantit qu'un tiers
n'a pas changé la valeur, elle ne la cache pas. Un rôle rangé dans un cookie signé reste
donc lisible par le porteur, et surtout il vieillit : le retirer à un compte ne change rien
tant que son cookie court encore. La règle tient en une phrase, et elle n'admet pas
d'exception : le cookie ne porte qu'un identifiant, tout le reste est relu en base à chaque
requête.

Reste à choisir l'identifiant. Il doit être impossible à deviner, sans quoi il s'énumère.

```python
import secrets

identifiant = secrets.token_urlsafe(32)
```

Obtenu à l'exécution, `secrets.token_urlsafe(32)` rend une chaîne de 43 caractères, tirée du
générateur du système. Le module `random` ne convient pas : il produit une suite
reproductible à partir de sa graine, et un identifiant de session prévisible est un
identifiant qui se calcule. Un compteur non plus, puisqu'il suffit alors d'essayer 1, 2, 3.
`uuid4` convient par sa source d'aléa, `secrets` reste préférable parce qu'il annonce son
usage.

L'identifiant est opaque : il ne contient ni le compte, ni la date, ni un numéro de série.
Cette absence de sens est une propriété, pas un manque. Un identifiant qui se lit à l'oeil
invite à en déduire les autres, et il transforme une fuite de journal en fuite de comptes.

<a id="03-iii-les-trois-attributs-qui-protègent"></a>

## III. Les trois attributs qui protègent

Le cookie se pose par une ligne d'en-tête, et cette ligne porte des mots qui décident de son
comportement. Trois d'entre eux ferment chacun une attaque précise ; aucun n'est actif sans
qu'on l'écrive.

### A. Secure et HttpOnly

Obtenu sur une route FastAPI qui pose un cookie avec ses trois attributs :

```http
session_id=valeur-de-labo; HttpOnly; Max-Age=1800; Path=/; SameSite=strict; Secure
```

La valeur est remplacée par une valeur de labo ; les attributs, leur ordre et leur casse sont
ceux de la sortie réelle. Le même appel sans aucun attribut rend, toujours à l'exécution :

```http
session_id=valeur-de-labo; Path=/; SameSite=lax
```

Autrement dit, rien n'est protégé par défaut : ni `Secure`, ni `HttpOnly`. Ce qui est écrit
dans le cookie est lisible depuis la page et transite en clair si le site répond en http.

`Secure` interdit au navigateur d'envoyer le cookie sur une connexion non chiffrée. Il ferme
l'écoute passive sur le réseau, celle d'un wifi public ou d'un proxy d'entreprise. Il ne
protège pas d'un poste déjà compromis, puisque le navigateur enverra le cookie normalement.

`HttpOnly` retire le cookie de `document.cookie`. Un script injecté dans la page ne peut donc
plus lire l'identifiant et le transmettre ailleurs. Il peut encore agir dans la page, avec la
session de la victime : `HttpOnly` ferme le vol, pas l'usage.

> ⚠️ Piège du poste de développement. Un cookie `Secure` n'est jamais renvoyé en http, et le
> client de test interroge par défaut `http://testserver`. Mesuré sur le même code : la route
> rend 401 sur `http://testserver` et 200 sur `https://testserver`, alors que le cookie est
> bien présent dans les deux cas. Ce n'est pas un défaut du client de test, c'est le
> comportement demandé. Une session qui ne tient pas en local se diagnostique avant tout sur
> le schéma de l'adresse.

### B. SameSite, et le cas d'une API sans navigateur

`SameSite` décide si le navigateur joint le cookie à une requête qui ne vient pas du site
lui-même.

| Valeur | Le cookie est joint | Ce que cela laisse passer |
| --- | --- | --- |
| `Strict` | uniquement depuis le même site | presque rien, au prix d'un premier clic sans session |
| `Lax` | depuis un lien de niveau supérieur, en GET | le cookie accompagne une navigation entrante |
| `None` | partout, à condition que `Secure` soit posé | tout, et c'est voulu pour un site tiers déclaré |

`Lax` est la valeur par défaut des navigateurs récents et celle qu'émet le cadre applicatif
quand l'attribut est omis, comme le montre l'en-tête obtenu plus haut. `Strict` convient à une
session qui n'a aucune raison de servir une page publique ; `Lax` convient à un site dont les
liens entrants doivent ouvrir une page connectée ; `None` ne se justifie que si un autre site
doit réellement joindre la requête, et il rouvre alors ce que les deux autres ferment.

Les trois attributs ne servent pourtant à rien dans un cas précis : quand le client n'est pas
un navigateur. Un script qui appelle l'API avec `httpx` ou le client de test n'a pas de
`document.cookie`, n'applique pas `SameSite` et ne décide rien de `Secure` ; il transmet ce
qu'on lui dit de transmettre. La question utile n'est donc pas de régler trois attributs,
mais de savoir si le client est un onglet ou un programme, parce que c'est cette réponse qui
choisit le transport.

<a id="03-iv-fixation-de-session-et-rotation"></a>

## IV. Fixation de session et rotation

Une session volée suppose d'avoir lu un cookie. Une fixation de session ne demande pas ce
détail : elle donne à la victime l'identifiant que l'attaquant connaît déjà, et attend
qu'elle se connecte.

L'enchaînement tient en quatre temps.

1. L'attaquant obtient un identifiant que le serveur accepte, sans être authentifié : il visite
   le site, ou il écrit un cookie depuis un sous-domaine voisin, ou un script injecté le pose.
2. La victime reçoit cet identifiant, par le cookie ainsi planté ou par un lien qui le porte.
3. La victime se connecte. Le serveur vérifie le mot de passe, reconnaît le compte, puis
   conserve l'identifiant déjà présenté au lieu d'en créer un autre.
4. L'attaquant présente le même identifiant : il est dans une session authentifiée, sans avoir
   jamais connu le mot de passe.

Le défaut n'est donc pas dans le cookie, il est dans une ligne de la route de connexion : le
serveur accepte un identifiant choisi par le client comme celui qu'il utilisera ensuite. La
correction est mécanique, et elle vaut aussi à chaque changement de privilège et à chaque
changement de mot de passe.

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

La suppression de l'ancienne ligne compte autant que la création de la nouvelle. Une rotation
qui laisse l'ancien identifiant valable ne corrige rien : l'attaquant garde son entrée, il en
a seulement une seconde à côté.

Sur deux appels successifs à la route de connexion, obtenu à l'exécution, les deux en-têtes
`Set-Cookie` portent deux identifiants différents. La version qui réutilise l'identifiant reçu
échoue, elle, sur le test qui vérifie cette différence : le rapport affiche la même valeur des
deux côtés de la comparaison. Un test de rotation qu'on n'a jamais vu rouge ne prouve pas
grand-chose, parce qu'il passe aussi quand la route ne fait rien.

La déconnexion obéit à la même logique de destruction. Supprimer la ligne suffit, et c'est
même l'essentiel : un cookie recopié avant la déconnexion ne désigne plus rien. La demande
d'effacement envoyée au client n'est qu'une politesse envers le navigateur, un identifiant
orphelin ne donne aucun accès.

<a id="03-v-csrf-et-ce-que-samesite-ne-couvre-pas"></a>

## V. CSRF, et ce que SameSite ne couvre pas

Une attaque CSRF (*Cross-Site Request Forgery*, ou requête forgée depuis un autre site)
n'exploite aucune faille de l'application : elle exploite le fait que le navigateur joint
automatiquement les cookies du site à toute requête qui lui est adressée, quelle que soit la
page d'où vient la requête. Une page hostile n'a donc pas besoin de lire le cookie ; elle a
besoin que le navigateur de la victime l'envoie à sa place.

Le cas typique tient en une balise : une page quelconque déclenche une requête vers une route
qui annule une réservation ou change une adresse. La victime, connectée, n'a rien fait, et
l'action est passée.

`SameSite` répond à une partie du problème, et il faut savoir où s'arrête sa portée.

- Il compare des sites, pas des origines. Un sous-domaine, ou une autre application du même
  domaine, est du même site : le cookie part, et la protection ne joue pas.
- Il laisse passer une navigation de niveau supérieur en `Lax` : une route qui change l'état
  sur un GET reste donc atteignable par un simple lien.
- Il dépend du client. Un client ancien, un programme, un outil de test ne l'appliquent pas.

Trois règles couvrent le reste, et la première est la plus utile parce qu'elle ne dépend
d'aucun attribut : aucune route ne change l'état sur un GET. Une réservation s'annule par un
DELETE, pas par un lien qu'on visite. Vient ensuite la vérification de l'en-tête `Origin` sur
les requêtes qui modifient, puis, si le client est un navigateur, un jeton anti-CSRF rangé
dans la session et recopié dans le corps de la requête.

Reste la question qui décide de tout le reste, et elle se pose avant d'écrire une ligne : la
requête porte-t-elle une preuve d'identité que le navigateur ajoute tout seul ?

| Preuve d'identité | Ajoutée automatiquement | CSRF concerne |
| --- | --- | --- |
| cookie de session | oui, par le navigateur | oui, et les moyens ci-dessus s'appliquent |
| jeton dans un en-tête `Authorization` | non, c'est le code client qui l'écrit | non : rien à forger, aucune preuve ambiante |

C'est la réponse attendue pour une API appelée par des scripts. Sans cookie, il n'y a pas de
preuve ambiante, donc pas de requête forgeable : la page hostile ne peut pas deviner le jeton
et ne peut pas l'ajouter à une requête qu'elle déclenche. Poser un attribut `SameSite` sur un
cookie qu'aucun client n'envoie ne protège de rien, et ajouter un jeton anti-CSRF à une API en
porteur ajoute une pièce que personne n'attaque.

<a id="03-exercices"></a>

## Exercices

### Exercice 6 - Poser les trois attributs et lire l'en-tête

Une route de connexion ouvre une session et doit rendre son identifiant dans un cookie. Elle
n'est pas encore écrite : le contrat est celui d'une route `POST /session` qui reçoit un
identifiant de compte déjà vérifié et rend `{"etat": "ouvert"}`.

1. écrivez l'appel qui pose le cookie, avec une clé `session_id`, une durée de trente minutes,
   et les trois attributs ;
2. exécutez la route et recopiez l'en-tête `Set-Cookie` tel qu'il sort ;
3. dites en une phrase, par attribut, ce qu'il empêche ;
4. retirez `secure=True`, relevez ce qui change dans l'en-tête, puis expliquez ce que le même
   retrait change en pratique quand l'application est servie en http local.

<details>
<summary>Corrigé - Exercice 6</summary>

**1. L'appel.** La réponse est injectée dans la route, et c'est elle qui porte l'en-tête.

```python
from fastapi import Response


@app.post("/session")
def ouvrir_session(response: Response, utilisateur_id: int = 1) -> dict[str, str]:
    ouverte = ouvrir(session, utilisateur_id)
    response.set_cookie(
        key="session_id",
        value=ouverte.identifiant,
        max_age=1800,
        path="/",
        secure=True,
        httponly=True,
        samesite="strict",
    )
    return {"etat": "ouvert"}
```

**2. L'en-tête obtenu.** Obtenu à l'exécution, la valeur de l'identifiant étant remplacée ici
par une valeur de labo :

```http
session_id=valeur-de-labo; HttpOnly; Max-Age=1800; Path=/; SameSite=strict; Secure
```

L'ordre des attributs n'est pas celui des arguments, et cela n'a pas d'importance : c'est un
ensemble de couples nom et valeur, que le client lit sans tenir compte de la position.

**3. Ce que chaque attribut empêche.**

- `Secure` : l'envoi du cookie sur une connexion non chiffrée, donc son écoute sur le réseau.
- `HttpOnly` : la lecture du cookie par un script de la page, donc son export vers un autre
  serveur.
- `SameSite=strict` : la jointure du cookie à une requête venue d'un autre site, donc la
  requête forgée décrite en section V.

**4. Le retrait de `secure`.** L'en-tête perd le mot `Secure`, tout le reste est inchangé. En
pratique, la différence n'est pas cosmétique : le cookie repart alors sur une adresse http.
Mesuré sur le même code avec un cookie `Secure`, l'appel au profil rend 401 sur
`http://testserver` et 200 sur `https://testserver`, le cookie étant pourtant conservé par le
client dans les deux cas. En local, en http, un cookie `Secure` n'est donc jamais renvoyé, et
une session qui ne tient pas se diagnostique d'abord par le schéma de l'adresse.

Une consigne facultative, à traiter après le reste : appelez la route sans aucun attribut et
comparez. L'en-tête rendu est alors `session_id=valeur-de-labo; Path=/; SameSite=lax`, sans
`HttpOnly` ni `Secure`. Le cadre applicatif n'active donc rien par défaut, à part le chemin et
une valeur `SameSite` que le navigateur aurait choisie de toute façon.

</details>

### Exercice 7 - Rotation à la connexion, destruction à la déconnexion

Voici la route de connexion telle qu'elle a été écrite d'abord. Elle tient compte d'un cookie
déjà présent, parce que l'auteur a voulu éviter de créer une session inutile. Le dictionnaire
`SESSIONS` est celui que la section I a déjà écarté : il est laissé tel quel pour ne pas mêler
deux défauts, et la correction attendue porte sur l'identifiant, pas sur le stockage.

```python
@app.post("/session")
def ouvrir_session(
    response: Response,
    session_id: str | None = Cookie(default=None),
    utilisateur_id: int = 1,
) -> dict[str, str]:
    identifiant = session_id or secrets.token_urlsafe(32)
    SESSIONS[identifiant] = Session(
        identifiant=identifiant,
        utilisateur_id=utilisateur_id,
        cree_le=maintenant(),
        expire_le=maintenant() + DUREE,
    )
    response.set_cookie("session_id", identifiant, httponly=True, secure=True,
                        samesite="strict", max_age=1800, path="/")
    return {"etat": "ouvert"}
```

1. nommez le défaut et l'attaque qu'il rend possible, en une phrase chacun ;
2. corrigez la route pour que l'identifiant change à chaque connexion ;
3. écrivez la déconnexion, en disant ce qu'elle doit détruire pour être réelle ;
4. écrivez les deux tests qui prouvent la rotation et la destruction, puis dites lequel des
   deux échoue avant le correctif et ce que le rapport affiche alors.

<details>
<summary>Corrigé - Exercice 7</summary>

**1. Le défaut et l'attaque.** Le défaut est que le serveur adopte un identifiant fourni par
le client. L'attaque correspondante est la fixation de session : l'attaquant fait présenter à
la victime un identifiant qu'il connaît, la victime se connecte, et l'identifiant reste le
même, donc l'attaquant entre dans la session authentifiée.

**2. La rotation.** L'ancienne ligne est supprimée avant que la nouvelle ne soit créée, et le
second point est celui qu'on oublie. Le dictionnaire `SESSIONS` cède la place à la table de la
section I, seul stockage du chapitre : cette substitution ne fait pas partie de la correction
demandée.

```python
@app.post("/session")
def ouvrir_session(
    response: Response,
    session: SessionDep,
    session_id: str | None = Cookie(default=None),
    utilisateur_id: int = 1,
) -> dict[str, str]:
    if session_id is not None:
        ancienne = session.get(Session, session_id)
        if ancienne is not None:
            session.delete(ancienne)
            session.commit()
    ouverte = ouvrir(session, utilisateur_id)
    response.set_cookie("session_id", ouverte.identifiant, httponly=True, secure=True,
                        samesite="strict", max_age=1800, path="/")
    return {"etat": "ouvert"}
```

**3. La déconnexion.** Elle supprime la ligne, puis vide le cookie. La suppression en base est
ce qui rend la déconnexion réelle : un client qui a recopié le cookie avant n'a plus alors
qu'un identifiant qui ne désigne rien.

```python
@app.post("/deconnexion")
def fermer_session(
    response: Response,
    session: SessionDep,
    session_id: str | None = Cookie(default=None),
) -> dict[str, str]:
    if session_id is not None:
        ancienne = session.get(Session, session_id)
        if ancienne is not None:
            session.delete(ancienne)
            session.commit()
    response.delete_cookie("session_id", path="/")
    return {"etat": "ferme"}
```

**4. Les deux tests.** Le premier compare l'identifiant avant et après une connexion faite en
présentant le cookie précédent ; le second appelle le profil après la déconnexion.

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

Chacun tombe sur son propre défaut, et seulement sur celui-là. Joué contre la route d'origine,
le premier rend, obtenu à l'exécution, une comparaison dont les deux côtés sont identiques :

```text
E       AssertionError: assert 'session_id=valeur-de-labo' != 'session_id=valeur-de-labo'
```

La valeur de l'identifiant est remplacée ici par une valeur de labo ; ce que le rapport montre,
et qui est le fait à retenir, c'est que les deux côtés de la comparaison sont identiques.

Le second ne dit rien de ce défaut, et la raison vaut d'être comprise : il ne dépend pas de la
rotation. Éprouvé contre une variante qui fait bien tourner l'identifiant mais se contente de
vider le cookie à la déconnexion, il rend `assert 200 == 401`, la session étant restée vivante
en base. Les deux tests sont donc complémentaires, et une campagne écrite pour l'un laisse
passer l'autre.

Ce que le second suppose mérite d'être dit, parce que c'est ce qui le rend valable : il renvoie
le cookie à la main, dans l'en-tête, au lieu de laisser le client de test le présenter seul. Un
test qui s'appuie sur le magasin du client après une déconnexion ne mesure que l'oubli côté
client, jamais la destruction côté serveur, puisque le client vient précisément de recevoir
l'ordre d'oublier. Rejouée sur SQLite avec le modèle de la section I, la campagne rend
`3 passed`.

</details>

---

[← Chapitre précédent](02-mots-de-passe.md) · [Sommaire](Readme.md) · [Chapitre suivant →](04-jwt.md)
