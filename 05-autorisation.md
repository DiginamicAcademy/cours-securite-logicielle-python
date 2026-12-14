[← Chapitre précédent](04-jwt.md) · [Sommaire](Readme.md) · [Chapitre suivant →](08-chiffrement-donnees.md)

# 05 - Autorisation et contrôle d'accès côté serveur

## Objectifs

Le jeton du chapitre précédent dit qui appelle. Il ne dit rien de ce que l'appelant a le
droit de faire, et c'est cette seconde décision qui décide de ce qu'une application protège
vraiment. Une interface de programmation applicative (API) qui vérifie tous ses jetons et n'en
tire aucun contrôle d'accès reste ouverte, avec une trace d'authentification en plus.

À l'issue de ce chapitre, vous serez capable de :

- distinguer rôle, permission et propriétaire, et reconnaître une règle métier qu'aucun rôle n'exprime ;
- écrire une dépendance FastAPI qui refuse par défaut ;
- fermer un accès au niveau objet en filtrant la requête, pas la réponse ;
- produire une matrice de droits qui sert de spécification ;
- couvrir la matrice par des tests, une assertion par case.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

Les sorties citées dans ce chapitre ont été obtenues avec Python 3.13.5, FastAPI 0.166.0,
SQLModel 0.0.50 et pytest 9.2.0. Le libellé des rapports dépend de ces versions.

## Sommaire

- [I. Rôle, permission, propriétaire](#05-i-rôle-permission-propriétaire)
- [II. Une dépendance qui refuse par défaut](#05-ii-une-dépendance-qui-refuse-par-défaut)
- [III. Le contrôle au niveau objet](#05-iii-le-contrôle-au-niveau-objet)
- [IV. La matrice de droits comme spécification](#05-iv-la-matrice-de-droits-comme-spécification)
- [V. Ce que le client ne décide jamais](#05-v-ce-que-le-client-ne-décide-jamais)
- [Exercices](#05-exercices)

<a id="05-i-rôle-permission-propriétaire"></a>

## I. Rôle, permission, propriétaire

Une requête authentifiée n'est pas une requête autorisée. Le premier contrôle rend une
identité, le second rend une décision, et les deux ne se déduisent pas l'un de l'autre. Une
route ajoutée six mois plus tard hérite du premier sans qu'on pense au second : c'est la
route qui n'a jamais reçu de contrôle d'accès, pas celle qu'on a mal écrit.

Trois niveaux décident, et il faut savoir lequel répond à quelle question.

| Niveau | Question posée | Ce qu'il porte | Où il vit |
| --- | --- | --- | --- |
| Rôle | dans quelle famille de comptes suis-je ? | un nom stable, `membre` ou `administrateur` | une colonne du compte |
| Permission | quelle action m'est ouverte ? | une action nommée, `salle:creer`, `reservation:annuler` | une table de liaison compte-action |
| Propriétaire | à qui appartient cette ligne ? | l'identifiant du compte qui l'a créée | une colonne de la ressource |

L'API de réservation du parcours connaît le premier niveau et croit connaître le troisième : son
compte porte un rôle, et le socle a bien une colonne `demandeur` sur la réservation. Mais cette
colonne est remplie par le corps de la requête, donc par le client. Le propriétaire d'une
réservation est son demandeur, l'identifiant de connexion du compte qui l'a créée, et c'est le
serveur qui doit écrire cette valeur, pas la recevoir. C'est l'objet du § III.B.

Les comptes cités dans ce chapitre sont factices, sous le domaine `exemple.test`, et le banc lit
le jeton en clair pour rester court : aucun service réel ne fonctionne ainsi.

### A. RBAC et ABAC, et la règle qui n'est ni l'un ni l'autre

Deux sigles gouvernent le sujet. RBAC, Role-Based Access Control, contrôle d'accès fondé sur
les rôles : chaque compte reçoit un rôle, chaque route déclare les rôles qu'elle accepte, et
la décision est une comparaison d'ensembles. ABAC, Attribute-Based Access Control, contrôle
d'accès fondé sur les attributs : la décision se calcule sur les attributs du compte, de la
ressource et du contexte, par exemple le service du demandeur ou le nombre de places
restantes.

Aucun des deux ne couvre la règle qui se perd le plus vite en production, parce qu'elle
mélange leurs vocabulaires sans appartenir à aucun : la règle métier. Sur le socle, un membre
annule sa réservation jusqu'à 24 heures avant le début. Elle mêle le propriétaire, l'heure et
l'existence de la ligne. Un rôle ne l'exprime pas, un attribut seul non plus : elle vit dans la
route, au même endroit que les deux autres conditions, et son refus sort sous le code de statut
HyperText Transfer Protocol (HTTP) 409.

```python
# app/main.py, route DELETE /reservations/{reservation_id}
debut = datetime.fromisoformat(reservation.debut)
if datetime.now(debut.tzinfo) > debut - timedelta(hours=24):
    raise ErreurAPI(
        409, "annulation_tardive", "Annulation possible 24 heures avant le début."
    )
```

Sur une réservation qui commence deux heures plus tard, l'appel rendu est le suivant, obtenu
sur le banc de ce chapitre :

```text
HTTP 409
{"code": "annulation_tardive", "message": "Annulation possible 24 heures avant le début."}
```

Le nom du refus est une décision de conception. `annulation_tardive` se cherche dans une ligne
de journal et se cite dans une matrice ; un code 409 seul ne dit rien à personne. Toute règle de
ce genre mérite son code métier, dans l'enveloppe unique d'erreur du socle : `code` et `message`.

<a id="05-ii-une-dépendance-qui-refuse-par-défaut"></a>

## II. Une dépendance qui refuse par défaut

Une décision recopiée dans chaque route est une décision qu'une route finira par oublier. Le
point de contrôle doit donc être unique, et il doit fermer quand on ne lui dit rien. FastAPI
offre ce point sous forme de dépendance : une fonction déclarée dans la signature de la route,
que le cadre appelle avant elle et dont le refus empêche la route de s'exécuter.

### A. 401, 403, 404 : le code qui ne dit pas tout

Le code de statut n'est pas une formalité : c'est une information rendue à quelqu'un qui
essaie. Chacun apprend quelque chose de différent.

| Code | Situation | Ce qu'il apprend à celui qui essaie |
| --- | --- | --- |
| 401 | aucun jeton, jeton invalide ou expiré | il n'est pas identifié, et rien de plus |
| 403 | identifié, rôle insuffisant | son compte est valide et la route existe |
| 404 | la ressource n'existe pas, ou n'est pas la sienne | rien sur l'existence de la ressource |
| 409 | la règle métier refuse l'action maintenant | l'objet existe, l'action est fermée à cet instant |

Le 403 et le 404 se choisissent, et le choix n'est pas cosmétique. Rendre 403 sur la
réservation d'un autre confirme que cette réservation existe, avec son identifiant, à qui
énumère les nombres. Rendre 404 sur les deux cas ne confirme rien.

> ⚠️ Ressource d'autrui : un 404, pas un 403. Le 403 dit que la ligne existe, et transforme un
> refus correct en annuaire.

Voici la fabrique de dépendance, réduite à ce qu'elle doit faire. Elle prend les noms de rôles
acceptés et rend une dépendance qui laisse passer un compte dont le rôle est dans la liste.

```python
# app/securite.py
def require_role(*noms: str) -> Callable[..., Awaitable[Utilisateur]]:
    """Fabrique une dépendance qui n'ouvre l'accès qu'aux rôles nommés.

    Sans aucun nom de rôle, elle refuse tout le monde : une route protégée par
    require_role() sans argument reste fermée jusqu'à ce qu'on l'ouvre.
    """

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

La condition s'écrit `not in` et non `in`. C'est ce qui rend la fabrique sûre par défaut : une
liste de rôles vide n'autorise personne, donc une route protégée par `require_role()` sans
argument ne s'ouvre pas par accident, elle reste fermée. Sur le banc, un administrateur qui
appelle une route gardée par `require_role()` sans argument obtient, mesuré :

```text
HTTP 403
{"code": "acces_refuse", "message": "Route non ouverte : aucun rôle autorisé."}
```

> 💡 Fermer par défaut. Une liste d'autorisation vide doit refuser, jamais accepter : c'est la
> différence entre une route qu'on a oublié d'ouvrir et une route qu'on a oublié de fermer.

La route se contente alors de déclarer ce qu'elle attend, et ne contient plus aucune
comparaison de rôle.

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

Trois appels mesurés sur cette seule route suffisent à la caractériser : sans jeton, un 401 ;
en membre, un 403 ; en administrateur, un 201.

```text
HTTP 401
{"code": "authentification_requise", "message": "Jeton absent ou invalide."}

HTTP 403
{"code": "acces_refuse", "message": "Rôle requis : administrateur"}

HTTP 201
{"nom": "Atelier 2", "capacite": 8, "id": 2}
```

<a id="05-iii-le-contrôle-au-niveau-objet"></a>

## III. Le contrôle au niveau objet

Le rôle décide dans une famille d'objets : un membre peut lire des réservations, un
administrateur peut créer des salles. Il ne décide pas de l'objet précis qu'on demande, et
c'est là que les fuites se logent, parce qu'un contrôle au niveau objet qui se trompe ne
ressemble pas à un trou : il ressemble à une réponse normale.

### A. Filtrer la requête, pas la réponse

Deux écritures rendent le même objet pour son propriétaire, et diffèrent pour tous les autres.
La première lit tout, puis retire de la liste les lignes des autres. Sur une route qui rend un
compte et une liste, le compte garde le total d'avant le retrait.

```python
# la forme fautive : on lit tout, puis on retire
toutes = list(
    session.exec(select(Reservation).where(Reservation.salle_id == salle_id)).all()
)
visibles = [ligne for ligne in toutes if ligne.demandeur == utilisateur.email]
return {"total": len(toutes), "items": [ligne.demandeur for ligne in visibles]}
```

Un membre appelle `GET /salles/1/reservations` sur une salle où il a deux réservations et où un
autre compte en a posé une. Il ne voit que ses deux lignes, et le total annonce trois. Les deux
réponses suivantes ont été obtenues sur le banc, avec les mêmes données :

```text
# filtre appliqué après lecture
{"total": 3, "items": ["alice@exemple.test", "alice@exemple.test"]}

# filtre appliqué dans la requête
{"total": 2, "items": ["alice@exemple.test", "alice@exemple.test"]}
```

Les deux listes sont identiques et la première fuite tient dans un entier. C'est le propre du
contrôle au niveau objet : la donnée sensible n'est pas toujours la ligne, c'est parfois le
compte des lignes qu'on n'a pas le droit de voir.

La forme correcte met la restriction dans la requête, de sorte que rien n'existe en mémoire
qui n'ait le droit d'être rendu.

```python
# app/main.py, forme correcte
requete = select(Reservation).where(Reservation.id == reservation_id)
if utilisateur.role != "administrateur":
    requete = requete.where(Reservation.demandeur == utilisateur.email)
reservation = session.exec(requete).first()
if reservation is None:
    raise ErreurAPI(404, "introuvable", "Réservation introuvable.")
```

La branche d'erreur est alors la seule branche possible pour une ligne qui n'est pas la sienne,
et elle rend le même corps que pour une ligne inexistante. Mesuré, sur la réservation d'un
autre compte : un membre obtient un 404, un administrateur un 200 avec la ligne.

```text
# en membre, sur la réservation de bob@exemple.test
HTTP 404
{"code": "introuvable", "message": "Réservation introuvable."}

# en administrateur, même identifiant
HTTP 200
{"id": 2, "demandeur": "bob@exemple.test", "salle_id": 1, "effectif": 2}
```

Deux conséquences pratiques. La première est qu'un filtre posé après lecture se défait à la
première refonte : celui qui ajoute une pagination compte avant de filtrer, et le total revient.
La seconde est qu'un identifiant inconnu et un identifiant interdit doivent produire la même
réponse, sans quoi l'écart entre les deux refait l'annuaire que le 404 évitait.

### B. Le propriétaire vient du jeton, jamais du corps

Le filtre de la section précédente ne vaut rien si la colonne qu'il interroge est écrite par le
client. Le socle déclare `demandeur: str = Field(min_length=1, max_length=80)` dans
`ReservationBase`, donc `ReservationCreate` en hérite et `POST /reservations` accepte cette
valeur dans le corps. Une route qui la recopie telle quelle laisse chacun choisir son
propriétaire.

Le scénario tient en deux personnes. Alice, membre, crée une réservation en y mettant le
courriel de Bob ; Bob lit ensuite, puis annule, une ligne qu'il n'a jamais posée. Mesuré sur le
banc de ce chapitre :

```text
alice cree avec demandeur=bob@exemple.test : HTTP 201
  demandeur enregistre : bob@exemple.test
bob lit /reservations/1 : HTTP 200
bob annule /reservations/1 : HTTP 204
```

Le contrôle au niveau objet n'est même pas forcé : la ligne appartient réellement à Bob, parce
que le serveur l'a écrite ainsi. Aucun filtre ne rattrape une donnée dont l'origine est fausse,
et c'est pour cela que ce défaut se lit mal : chaque route prise seule est correcte.

La correction tient en une ligne, placée après la validation du corps et avant l'écriture.

```python
# app/main.py, route POST /reservations
reservation = Reservation.model_validate(donnees)
reservation.demandeur = utilisateur.email
session.add(reservation)
```

Le même scénario rejoué, sur la même base de départ :

```text
alice cree avec demandeur=bob@exemple.test : HTTP 201
  demandeur enregistre : alice@exemple.test
bob lit /reservations/1 : HTTP 404 {"code": "introuvable", "message": "Réservation introuvable."}
bob annule /reservations/1 : HTTP 404
```

Trois remarques. La valeur envoyée n'est pas refusée, elle est ignorée : un client qui envoie
encore `demandeur` obtient un 201 et lit la sienne, ce qui vaut mieux qu'un 422 qui casserait
les clients existants pour une valeur dont le serveur n'a pas besoin. Le champ reste en lecture,
puisque la réponse le rend : c'est sa provenance qui change, pas son existence. Enfin un test qui
doit poser une ligne au nom d'un autre compte l'écrit en base, jamais par la route, qui ne sait
plus produire que le propriétaire du jeton.

Le principe se généralise à toute colonne d'appartenance : `auteur`, `proprietaire`, `cree_par`,
`compte_id`. La règle de relecture qui en découle est courte : une colonne qui décide d'un droit
et qui figure dans le schéma d'entrée est une faille en attente.

<a id="05-iv-la-matrice-de-droits-comme-spécification"></a>

## IV. La matrice de droits comme spécification

Une règle d'accès écrite seulement dans le code se relit en lisant six routes. Une règle écrite
dans un tableau se relit en un coup d'œil, se discute avec la personne qui a écrit le besoin,
et se traduit en tests. La matrice n'est pas un document de plus : c'est la spécification dont
les tests sont la preuve.

### A. Écrire la matrice avant le code

Trois colonnes et une ligne par route suffisent. Les colonnes sont les situations, pas les
rôles : un rôle qui se comporte différemment selon le propriétaire de la ligne occupe deux
colonnes, sinon la case ment.

| Route | membre, sa réservation | membre, celle d'un autre | administrateur |
| --- | --- | --- | --- |
| `GET /salles` | 200 | 200 | 200 |
| `POST /salles` | 403 | 403 | 201 |
| `GET /reservations/{id}` | 200 | 404 | 200 |
| `DELETE /reservations/{id}` | 204 | 404 | 204 |

Chaque case porte un code et non un oui ou un non. Un oui ne se teste pas ; un 403, un 404 et
un 204 se testent, se comparent entre eux et se cherchent dans un journal. Une matrice dont
toutes les cases valent "autorisé" ne dit rien du refus, et le refus est justement ce qu'on
écrit.

![La matrice du chapitre, projetable telle quelle : quatre routes, trois situations, douze codes. Ce qui change : chaque case est un test attendu, et un refus s'écrit avec le code qu'il rend.](assets/svg/matrice-droits.svg)

Une matrice suppose des conditions initiales, et une matrice qui ne les nomme pas ne se lit
pas. Celle-ci suppose l'annulation demandée plus de 24 heures avant le début, sinon la colonne
`DELETE` mélange la règle de propriété et la règle de délai. Le cas tardif n'est donc pas une
case du tableau : il ne change pas la situation, il change la condition de temps d'une case déjà
écrite, et il se vérifie par un test à part, hors matrice.

### B. La tester case par case

Un test par route ne couvre qu'une case et laisse les autres à l'intuition. Un test par case
rend un compte vérifiable : le nombre de tests de la matrice doit égaler le nombre de cases.
Sur une seule route, la forme est la suivante.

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

L'identifiant de chaque cas nomme la case, et le rapport le reprend tel quel : c'est ce qui
relie un échec à une ligne du tableau, sans ouvrir le fichier de test. Sur le banc complet,
douze cases de matrice et six autres cas rendent, mesuré :

```text
18 passed, 1 warning in 0.22s
```

Le compte se vérifie de deux façons : douze cas paramétrés doivent apparaître comme douze
lignes sélectionnées, et l'ajout d'une route doit faire échouer le compte tant que sa ligne
n'est pas écrite.

<a id="05-v-ce-que-le-client-ne-décide-jamais"></a>

## V. Ce que le client ne décide jamais

Tout ce qui précède suppose un point d'entrée unique, côté serveur. La tentation est grande de
le déplacer là où il se voit : dans l'interface, un bouton qui n'apparaît pas pour tout le
monde. Ce n'est pas un contrôle, c'est une politesse.

### A. Un bouton masqué n'est pas un contrôle

Masquer un bouton retire une envie, pas un chemin. La route reste joignable par un client qui
l'appelle directement, et cet appel est exactement celui qu'un bouton aurait produit : même
chemin, même corps, même en-tête. Le mesureur de ce chapitre n'a pas d'interface du tout, et
c'est ce qui rend la démonstration simple : la requête refusée au membre dans la section
précédente est celle qu'aucun bouton ne lui aurait proposée, et elle rend un 403 sans que rien
n'ait été masqué nulle part.

Le corollaire est plus délicat. Un client peut aussi envoyer ce qu'il veut dans son en-tête,
y compris un rôle qu'il n'a pas, et le serveur ne doit jamais lire un rôle dans ce que le
client déclare. Le rôle se lit sur le compte, en base, après vérification du jeton. Une
application qui accepte un rôle envoyé par l'appelant n'a pas de contrôle d'accès : elle a un
champ de formulaire.

La conclusion tient en une phrase, et c'est celle de tout le chapitre : le serveur décide,
l'interface suggère, et la matrice est la seule liste des décisions.

<a id="05-exercices"></a>

## Exercices

### Exercice 11 - Protéger trois routes selon la matrice

Le socle a trois routes non protégées, et la matrice suivante est arrêtée.

| Route | membre | administrateur |
| --- | --- | --- |
| `GET /salles` | 200 | 200 |
| `POST /salles` | 403 | 201 |
| `GET /reservations/{id}` | 200 si propriétaire, 404 sinon | 200 |

1. écrivez la ligne de dépendance de chacune des trois routes, en réutilisant `require_role`
   et `get_current_user` ;
2. dites quel code un membre obtient sur `POST /salles`, puis ce que ce code apprend à celui
   qui essaie ;
3. dites laquelle des trois routes ne peut pas être protégée par un rôle seul, et pourquoi.

<details>
<summary>Corrigé - Exercice 11</summary>

**1. Les trois lignes de dépendance.** Deux routes se protègent par le rôle, la troisième par
le propriétaire.

| Route | Dépendance |
| --- | --- |
| `GET /salles` | `Depends(require_role("membre", "administrateur"))` |
| `POST /salles` | `Depends(require_role("administrateur"))` |
| `GET /reservations/{id}` | `Depends(get_current_user)` |

La première ligne nomme les deux rôles alors qu'un seul suffirait à tout ouvrir : c'est
volontaire. `require_role("membre")` aurait suffi, et la liste explicite documente l'intention
pour la relecture suivante, sans compter les rôles qu'on ajoutera.

**2. Le 403 du membre.** Le corps obtenu est `{"code": "acces_refuse", "message": "Rôle
requis : administrateur"}`. Le code 403 dit à celui qui essaie deux choses : son compte est
valide, et la route existe. C'est le prix de la lisibilité, et c'est pour cela qu'il ne
convient pas sur la ressource d'autrui.

**3. La route qui échappe au rôle.** `GET /reservations/{id}` a un comportement qui dépend du
propriétaire de la ligne, pas du rôle : un membre obtient 200 sur la sienne et 404 sur celle
d'un autre, avec le même rôle dans les deux cas. Aucune liste de rôles ne distingue ces deux
appels, puisque le rôle est identique. La restriction doit entrer dans la requête, et la route
garde `get_current_user` plutôt que `require_role`.

</details>

### Exercice 12 - Fermer un accès direct par identifiant

Cette route a été écrite pour rendre une réservation à son propriétaire, et se contente de
lire la ligne.

```python
@app.get("/reservations/{reservation_id}")
def lit_reservation(
    reservation_id: int,
    utilisateur: Utilisateur = Depends(get_current_user),
    session: Session = Depends(get_session),
) -> Reservation:
    reservation = session.get(Reservation, reservation_id)
    if reservation is None:
        raise ErreurAPI(404, "introuvable", "Réservation introuvable.")
    return reservation
```

1. réécrivez la route pour qu'un membre n'obtienne jamais la réservation d'un autre ;
2. donnez le code et le corps rendus au membre, et dites pourquoi ce n'est pas un 403 ;
3. dites ce que cette forme évite qu'une correction posée après lecture n'évite pas.

<details>
<summary>Corrigé - Exercice 12</summary>

**1. La requête filtrée.** La restriction quitte le corps de la fonction pour entrer dans la
requête, et la lecture d'un objet devient une recherche d'objet autorisé.

```python
@app.get("/reservations/{reservation_id}")
def lit_reservation(
    reservation_id: int,
    utilisateur: Utilisateur = Depends(get_current_user),
    session: Session = Depends(get_session),
) -> Reservation:
    requete = select(Reservation).where(Reservation.id == reservation_id)
    if utilisateur.role != "administrateur":
        requete = requete.where(Reservation.demandeur == utilisateur.email)
    reservation = session.exec(requete).first()
    if reservation is None:
        raise ErreurAPI(404, "introuvable", "Réservation introuvable.")
    return reservation
```

**2. Le refus, mesuré.** Un membre qui demande la réservation d'un autre compte obtient
`HTTP 404` avec `{"code": "introuvable", "message": "Réservation introuvable."}`.
Rendre 403 aurait confirmé que la ligne existe et que seul le droit manquait : l'identifiant
devient alors une information à énumérer. Le 404 rend la même réponse pour une ligne absente
et pour une ligne interdite, donc il n'apprend rien.

**3. Ce que la forme évite.** Une correction posée après lecture laisse la ligne dans la
session et dans une variable : la première évolution qui compte, pagine ou trie avant de
filtrer ramène le total d'avant le retrait, comme le montre la section III. Avec la
restriction dans la requête, l'objet n'existe pas hors du droit, et il n'y a plus de variable
à oublier de filtrer.

</details>

### Exercice 13 - Écrire les tests de la matrice, une assertion par case

La matrice de la section IV compte douze cases, et le projet dispose déjà d'un client de test,
d'un jeu de trois comptes et d'une fonction `entetes(email)` qui fabrique l'en-tête
d'authentification.

1. écrivez le test paramétré qui couvre les douze cases, avec un identifiant lisible par cas ;
2. dites combien de tests le rapport doit sélectionner ;
3. dites ce qu'une case sans test signifie pour la relecture ;
4. dites ce que le compte devient le jour où une cinquième route est ajoutée.

<details>
<summary>Corrigé - Exercice 13</summary>

**1. Le test paramétré.** Une seule fonction, douze cas, une assertion par cas.

```python
import pytest

from conftest import ADMIN, AUTRE, MEMBRE, cree_reservation, entetes

CORPS_SALLE = {"nom": "Atelier 2", "capacite": 8}


def appel(client, route: str, qui: str, proprietaire: str | None):
    """Joue l'appel décrit par une case de la matrice et rend la réponse."""
    if route == "GET /salles":
        return client.get("/salles", headers=entetes(qui))
    if route == "POST /salles":
        return client.post("/salles", headers=entetes(qui), json=CORPS_SALLE)
    cible = cree_reservation(proprietaire or qui)
    if route == "GET /reservations/{id}":
        return client.get(f"/reservations/{cible}", headers=entetes(qui))
    return client.delete(f"/reservations/{cible}", headers=entetes(qui))


CAS = [
    pytest.param("GET /salles", MEMBRE, None, 200, id="liste-salles-membre"),
    pytest.param("GET /salles", AUTRE, None, 200, id="liste-salles-autre-membre"),
    pytest.param("GET /salles", ADMIN, None, 200, id="liste-salles-administrateur"),
    pytest.param("POST /salles", MEMBRE, None, 403, id="cree-salle-membre"),
    pytest.param("POST /salles", AUTRE, None, 403, id="cree-salle-autre-membre"),
    pytest.param("POST /salles", ADMIN, None, 201, id="cree-salle-administrateur"),
    pytest.param("GET /reservations/{id}", MEMBRE, MEMBRE, 200, id="lit-la-sienne"),
    pytest.param("GET /reservations/{id}", MEMBRE, AUTRE, 404, id="lit-celle-d-autrui"),
    pytest.param("GET /reservations/{id}", ADMIN, AUTRE, 200, id="lit-celle-d-autrui-admin"),
    pytest.param("DELETE /reservations/{id}", MEMBRE, MEMBRE, 204, id="annule-la-sienne"),
    pytest.param("DELETE /reservations/{id}", MEMBRE, AUTRE, 404, id="annule-celle-d-autrui"),
    pytest.param("DELETE /reservations/{id}", ADMIN, AUTRE, 204, id="annule-celle-d-autrui-admin"),
]


@pytest.mark.parametrize(("route", "qui", "proprietaire", "attendu"), CAS)
def test_matrice_de_droits(client, route, qui, proprietaire, attendu):
    """Chaque case de la matrice porte un code attendu, et une seule assertion."""
    assert appel(client, route, qui, proprietaire).status_code == attendu
```

**2. Le compte.** Douze tests, et le rapport le dit deux fois : une fois en tête, une fois en
pied. Obtenu sur ce fichier, avec six autres cas dans le même projet :

```text
collected 18 items / 6 deselected / 12 selected

tests/test_matrice.py::test_matrice_de_droits[cree-salle-membre] PASSED  [ 33%]
tests/test_matrice.py::test_matrice_de_droits[lit-celle-d-autrui] PASSED [ 66%]
tests/test_matrice.py::test_matrice_de_droits[annule-celle-d-autrui] PASSED   [ 91%]

================= 12 passed, 6 deselected, 1 warning in 0.33s ==================
```

L'identifiant entre crochets est celui du cas, et il reprend le nom de la case. Un échec
désigne donc une ligne du tableau par son nom, sans ouvrir le code.

**3. Une case sans test.** Elle n'est pas une case oubliée, c'est une autorisation que personne
n'a relue : rien ne prouve que le code la respecte, et rien ne prouve non plus qu'elle a été
décidée. Une matrice relue sans son compte de tests est une intention ; la même matrice avec
douze tests verts est une règle tenue.

**4. Une cinquième route.** Le nombre de tests ne change pas tant que la nouvelle route n'a pas
sa ligne. Le compte reste à douze et passe au vert, ce qui est précisément le piège : le
contrôle ne se fait pas sur le compte de tests, il se fait sur le rapport entre le nombre de
cases de la matrice et le nombre de cas paramétrés. Deux comptes égaux valent preuve, un
compte vert seul ne vaut rien.

</details>

---

[← Chapitre précédent](04-jwt.md) · [Sommaire](Readme.md) · [Chapitre suivant →](08-chiffrement-donnees.md)
