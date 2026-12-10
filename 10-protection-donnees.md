[← Chapitre précédent](09-secrets.md) · [Sommaire](Readme.md) · [Chapitre suivant →](11-TP-05-durcissement.md)

# 10 - Minimisation, conservation et droits des personnes

## Objectifs

Le chapitre précédent a sorti les secrets du dépôt : aucune clé versionnée, une configuration chargée par environnement. Reste la donnée elle-même, celle qui décrit des personnes et que le code manipule sans se demander si elle devrait exister. Une réservation porte un nom et un effectif ; la question du jour est de savoir lesquels de ces champs ont une raison d'être là, combien de temps ils restent, et ce que le service doit à la personne qui y figure.

À l'issue de ce chapitre, vous serez capable de :

- appliquer la minimisation à un modèle de données existant et en retirer un champ ;
- distinguer donnée personnelle, pseudonymisation et anonymisation ;
- fixer une durée de conservation et la mettre en oeuvre par une purge ;
- dire ce qui ne doit jamais entrer dans un journal, et le vérifier sur une trace ;
- décrire techniquement les routes qui servent les droits d'accès, de rectification et d'effacement.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

> ℹ️ Versions mesurées. Les sorties de ce chapitre ont été obtenues avec Python 3.13.5, FastAPI 0.166.0, SQLModel 0.0.50, Pydantic 2.14.4 et pytest 9.2.0. Un compte de lignes, un code de statut ou un message d'erreur dépendent de ces versions : une sortie recopiée d'une autre installation peut différer sans que le code soit faux.

## Sommaire

- [I. Finalité et minimisation](#10-i-finalité-et-minimisation)
- [II. Donnée personnelle, pseudonymisation, anonymisation](#10-ii-donnée-personnelle-pseudonymisation-anonymisation)
- [III. Durée de conservation et suppression](#10-iii-durée-de-conservation-et-suppression)
- [IV. Journalisation, sauvegarde, export](#10-iv-journalisation-sauvegarde-export)
- [V. Les droits des personnes, côté technique](#10-v-les-droits-des-personnes-côté-technique)
- [VI. Une fiche de traitement pour l'application](#10-vi-une-fiche-de-traitement-pour-l-application)
- [Exercices](#10-exercices)

<a id="10-i-finalité-et-minimisation"></a>

## I. Finalité et minimisation

Une donnée qu'on ne collecte pas n'a rien à protéger, rien à purger et rien à restituer. La minimisation est donc le seul geste de sécurité qui réduise la surface au lieu de la défendre, et il se paie une fois, à la conception. Elle commence par une question posée devant chaque champ du modèle.

### A. La question du champ inutile

L'API (Application Programming Interface) de réservation portait, à la fin du travail sur les vulnérabilités, six champs sur une réservation, dont `telephone`, ajouté pour un rappel par message qu'aucune route n'a jamais envoyé. La question n'est pas de savoir si un numéro de téléphone est sensible, elle est de savoir quelle route le lit et pour quelle décision.

Le contrat OpenAPI de l'application répond sans qu'on ouvre un fichier, puisqu'il énumère pour chaque route les champs qu'elle accepte et ceux qu'elle rend. Lu par script sur les six routes du socle :

| Route | `telephone` au contrat |
| --- | --- |
| `GET /salles` | non |
| `POST /salles` | non |
| `GET /salles/{id}/reservations` | non |
| `POST /reservations` | oui |
| `GET /reservations/{id}` | non |
| `DELETE /reservations/{id}` | non |

Une route sur six le collecte, aucune ne le rend : la valeur entre en base et n'en ressort jamais. C'est la définition exacte d'un champ conservé au cas où, et le coût d'un tel champ n'est pas nul. Il faut le purger avec les autres, l'inclure dans un export, le corriger quand la personne le demande, l'effacer quand elle le réclame, et il figure dans chaque sauvegarde et dans chaque fuite.

Cet inventaire se fait par script, et non par relecture. Un regard qui parcourt six routes finit toujours par les trouver toutes justifiées, puisqu'il connaît l'intention de celui qui les a écrites ; le contrat OpenAPI, lui, est produit par le code et ne sait rien des intentions. C'est ce qui le rend utilisable comme preuve plutôt que comme aide-mémoire.

Le retirer demande deux gestes, et le second est celui qu'on oublie. La colonne quitte le modèle, puis le champ quitte le schéma d'entrée ; supprimer la colonne seule laisse le champ accepté puis jeté en silence. Mesuré sur le modèle réduit : un client qui envoie encore `telephone` obtient `200` et un corps où le champ est absent, sans erreur, la valeur n'étant ni stockée ni refusée. Avec `extra="forbid"` sur le modèle d'entrée, le même envoi rend `422` et le message `Extra inputs are not permitted`, avec le chemin `['body', 'telephone']`.

Le choix entre les deux comportements dépend de ce qu'on veut rendre visible. Ignorer la valeur est le comportement utile à une minimisation, parce que rien n'entre en base et qu'aucun client ne casse. Refuser en `422` se justifie quand le retrait doit se voir, par exemple pour un champ qu'un client croit transmis à un tiers. Ce qui compte dans les deux cas est le même : la donnée n'est plus conservée.

La finalité, elle, est la raison d'être d'une donnée, et elle se formule en une phrase qui nomme un usage du service. `effectif` a une finalité, puisque la capacité de la salle se vérifie contre lui. `demandeur` en a une, puisque le contrôle de propriété du chapitre 05 s'appuie dessus. `telephone` n'en a aucune, et un champ sans finalité n'a pas d'intention, seulement une habitude.

<a id="10-ii-donnée-personnelle-pseudonymisation-anonymisation"></a>

## II. Donnée personnelle, pseudonymisation, anonymisation

Le modèle contient un nom, dans `demandeur`. La question n'est pas de savoir si un nom est sensible, mais si la ligne, prise avec ses voisines, permet de revenir à une personne. Trois mots suffisent à trancher, et le langage courant les confond.

Une donnée personnelle est une information qui se rapporte à une personne physique identifiée ou identifiable, directement ou par recoupement. Le règlement général sur la protection des données (RGPD) en fait la définition de son champ d'application ; ce chapitre en tire des règles d'ingénierie, et laisse les décisions juridiques à qui de droit.

### A. Pseudonymiser n'est pas anonymiser

Pseudonymiser consiste à remplacer un identifiant direct, ici le nom, par un identifiant indirect calculé avec une clé. Le calcul suivant prend les six réservations du socle et remplace chaque nom par un jeton, avec un HMAC (Hash-based Message Authentication Code) tronqué à douze caractères et une clé de démonstration, qui n'a jamais été une clé réelle.

```python
import hashlib
import hmac

CLE = b"cle-de-labo-factice"  # valeur de demonstration, jamais une cle reelle


def pseudonyme(valeur: str) -> str:
    """Jeton stable pour une valeur, calculable seulement avec CLE."""
    return hmac.new(CLE, valeur.encode(), hashlib.sha256).hexdigest()[:12]
```

Le nom a disparu de la table. Les quatre autres colonnes, elles, décrivent des réservations réelles, et c'est par elles que le nom revient. Mesuré sur ces six lignes pseudonymisées : cinq combinaisons `(jour, salle)` distinctes pour six lignes, et quatre lignes seules dans leur classe, soit quatre réservations désignées sans ambiguïté. Ajouter `effectif` ne change pas ce compte. Le planning d'une salle, affiché dans un couloir ou lisible dans l'application, suffit alors à retrouver la personne.

Pseudonymiser protège donc contre la lecture d'un export par quelqu'un qui n'a pas la clé, et ne protège pas contre un recoupement. Deux conséquences de conception en découlent : la clé de pseudonymisation est un secret, au sens du chapitre 09, et une table pseudonymisée reste une donnée personnelle.

Anonymiser est autre chose : c'est rendre la réidentification impossible, et cela se mesure au lieu de se déclarer. Le critère opérationnel est la taille de la classe d'équivalence. On choisit les colonnes publiables, on groupe les lignes qui partagent les mêmes valeurs, et aucune classe ne doit tomber sous un seuil k. Sur les six lignes ci-dessus, cinq classes pour six lignes, dont quatre de taille un : la table n'est pas anonyme, et aucun réglage de la clé n'y changera quoi que ce soit.

Deux réponses existent quand le seuil n'est pas atteint, et aucune n'est un réglage. La première est de ne pas publier la table, ce qui est souvent la bonne, puisqu'une donnée qui n'a pas à sortir n'a pas besoin d'être anonymisée. La seconde élargit les colonnes jusqu'à ce que chaque classe contienne au moins k lignes, en remplaçant le jour par le mois par exemple : l'usage se dégrade, et c'est un arbitrage d'exploitation qu'il faut écrire, pas un paramètre qu'on tourne.

Le seuil k ne se choisit pas ici, parce qu'il dépend de ce que l'adversaire sait déjà. Ce qui se retient est que l'anonymat se constate par un compte, et qu'une table contenant une date, un lieu et un effectif y arrive rarement. Retirer le nom ne suffit pas ; retirer la ligne, si, et c'est l'objet de la section suivante.

<a id="10-iii-durée-de-conservation-et-suppression"></a>

## III. Durée de conservation et suppression

Une durée écrite nulle part n'est pas une règle, c'est une intention, et une intention ne survit pas au premier changement d'équipe. Le code la respecte quand une requête la supprime et qu'un compte le prouve.

### A. Suppression logique et suppression physique

La première façon de faire disparaître une ligne est de la marquer, par une colonne `supprime_le` que toutes les lectures filtrent. Elle a deux coûts. Chaque requête doit porter le filtre, et une seule qui l'oublie rend la ligne visible : c'est le défaut du chapitre 05, filtrer la requête et non la réponse, appliqué à une colonne au lieu d'un propriétaire. Et la ligne reste dans la base, donc la donnée n'a pas été supprimée, elle a été masquée.

La seconde façon supprime pour de bon, par une requête paramétrée sur une date limite. La durée vit alors dans une constante, et la limite se calcule à partir d'elle :

```python
# app/services/conservation.py, avec Session, delete et Reservation importes
from datetime import datetime, timedelta, timezone

DUREE_JOURS = 730  # deux ans apres la fin d'une reservation


def purger(session: Session, maintenant: datetime) -> int:
    """Supprime les reservations terminees avant la limite, et rend le compte."""
    limite = maintenant - timedelta(days=DUREE_JOURS)
    resultat = session.exec(delete(Reservation).where(Reservation.fin < limite))
    session.commit()
    return resultat.rowcount
```

Sur une base de six réservations rejouée au 10 décembre 2026, dont trois terminées avant la limite :

```text
date limite    : 2024-12-10T00:00:00+00:00
base avant     : 6 lignes
lignes purgees : 3
base apres     : 3 lignes
```

La fonction rend le nombre de lignes supprimées pour une raison précise : une purge qui ne dit rien ne se distingue pas d'une purge qui n'a rien fait, et le compte est ce qu'on écrit au journal d'exploitation. Une seconde exécution doit rendre `0`, sinon la même ligne revient à chaque passage et la requête est fausse.

Reste à la déclencher. Une purge écrite et jamais appelée ne protège rien : elle se branche sur une tâche planifiée ou sur un point d'entrée d'administration, et son compte part au journal pour qu'une absence de purge se voie. Un compte à zéro chaque jour est l'information la plus utile du dispositif, parce qu'elle dit que le mécanisme tourne.

La purge, elle, ne supprime que la base. Ce qu'elle laisse est ce qui rend une durée de conservation difficile à tenir :

- les sauvegardes, jusqu'à leur propre expiration, et une restauration ramène la ligne supprimée ;
- les journaux, s'ils ont capté un champ, et ils sont souvent conservés plus longtemps que la base ;
- les exports déjà remis, qui vivent hors de votre infrastructure ;
- les répliques et les caches, qui portent la même ligne avec un autre délai.

> ⚠️ Une sauvegarde n'est pas une archive. Une entreprise qui conserve sept ans de sauvegardes quotidiennes n'a pas fixé deux ans de conservation, elle en a fixé sept. La durée s'applique à chaque copie, ou elle ne s'applique à rien.

![Le cycle de vie d'une donnée et les quatre endroits où elle survit à sa suppression. Ce qui change : une durée de conservation ne vaut que si elle s'applique à chaque copie, sauvegardes et journaux compris.](assets/svg/cycle-de-vie-donnee.svg)

<a id="10-iv-journalisation-sauvegarde-export"></a>

## IV. Journalisation, sauvegarde, export

Une donnée retirée du modèle revient par trois portes : le journal, la sauvegarde et l'export. Les trois se traitent avant l'incident, parce qu'après il est trop tard pour au moins deux d'entre elles.

### A. Ce qui ne doit jamais entrer dans un journal

Quatre familles de valeurs ne s'écrivent jamais dans une ligne de journal. Un secret d'authentification, quel qu'il soit : mot de passe, jeton, cookie, en-tête `Authorization`, corps de requête complet. Un identifiant direct quand il n'est pas nécessaire au diagnostic : adresse de courriel, numéro de téléphone, nom complet. Une donnée sensible par nature, santé, origine, opinion, et le code n'a pas à en connaître l'existence. Et la clé de pseudonymisation, qui rendrait toutes les autres réversibles.

Un filtre posé sur le gestionnaire de journalisation traite les cas reconnaissables. Il remplace le motif par une étiquette neutre, et le journal garde la forme de la phrase, ce qui suffit à instruire un incident :

```python
import logging
import re

MOTIFS = (
    (re.compile(r"[\w.+-]+@[\w-]+\.[\w.]+"), "<email>"),
    (re.compile(r"\+?\d[\d .-]{8,}\d"), "<telephone>"),
)


class Masque(logging.Filter):
    """Filtre du gestionnaire racine : rien ne sort sans passer par lui."""

    def filter(self, record: logging.LogRecord) -> bool:
        texte = record.getMessage()
        for motif, remplacement in MOTIFS:
            texte = motif.sub(remplacement, texte)
        record.msg, record.args = texte, ()
        return True
```

Sur une même ligne écrite deux fois, avant puis après le filtre, la sortie obtenue est celle-ci :

```text
--- sans filtre ---
INFO reservation creee par camille.durand@exemple.test, rappel au +33 6 12 34 56 78
--- avec filtre ---
INFO reservation creee par <email>, rappel au <telephone>
INFO reservation 42 annulee par Camille
```

La sortie montre aussi la limite du procédé, et il vaut mieux la nommer que la découvrir en production : le prénom `Camille` reste lisible. Un prénom seul n'est pas un identifiant direct, il le devient associé à un nom, une date et une salle, ce que le journal porte justement. Un filtre reconnaît des motifs, il ne remplace pas une règle sur ce qu'on écrit.

Vérifier plutôt qu'affirmer demande un test, et ce test est court :

```python
def test_journal_ne_contient_pas_l_email(caplog):
    logger = logging.getLogger("labo.test")
    logger.addFilter(Masque())
    with caplog.at_level(logging.INFO, logger="labo.test"):
        logger.info("reservation creee par %s", EMAIL)
    assert EMAIL not in caplog.text
    assert "<email>" in caplog.text
```

La campagne rend `1 passed in 0.01s`. Sans le filtre, la même assertion échoue et nomme la ligne fautive, ce qui est exactement le comportement attendu d'un test de non-régression.

Une porte reste ouverte au-dessus de votre code. Le journal d'accès du serveur écrit le chemin demandé, si bien qu'une route portant l'identité dans sa chaîne de requête, du genre `GET /moi/donnees?demandeur=...`, la fait écrire dans un fichier que votre filtre ne voit pas puisqu'il ne traverse pas votre code. C'est une raison de plus pour que l'identité vienne du jeton, comme le veut la section suivante.

Un export, enfin, est une copie qui échappe à toutes les règles précédentes : ni filtre, ni purge, ni journal. Il se traite par sa durée de vie propre et par ses colonnes, jamais en remettant le fichier entier parce qu'il est plus simple à produire.

<a id="10-v-les-droits-des-personnes-côté-technique"></a>

## V. Les droits des personnes, côté technique

Un droit qui n'a pas de route est une promesse que le service ne peut pas tenir. Trois gestes suffisent à le rendre technique : lire ce qu'on détient, le corriger, l'effacer.

### A. Accès, rectification, effacement

Les deux routes qui suivent répondent aux premier et troisième gestes, et leur forme naïve montre la mécanique avant d'en montrer le défaut :

```python
@app.get("/moi/donnees")
def mes_donnees(demandeur: str, session: Session = Depends(get_session)) -> dict:
    lignes = session.exec(
        select(Reservation).where(Reservation.demandeur == demandeur)
    ).all()
    return {
        "demandeur": demandeur,
        "reservations": [
            {"id": r.id, "salle_id": r.salle_id, "debut": r.debut.isoformat()}
            for r in lignes
        ],
    }


@app.delete("/moi")
def effacer_moi(demandeur: str, session: Session = Depends(get_session)) -> dict:
    resultat = session.exec(delete(Reservation).where(Reservation.demandeur == demandeur))
    session.commit()
    return {
        "efface_en_base": resultat.rowcount,
        "conserve": ["sauvegardes jusqu'a leur expiration", "journaux sans identite"],
    }
```

Sur une base portant deux réservations au nom de Camille et une au nom de Sacha, le client de test rend ces quatre appels, la liste des réservations étant abrégée ici :

```text
GET /moi/donnees     : 200 {'demandeur': 'Camille', 'reservations': [{'id': 1, ...}, {'id': 2, ...}]}
DELETE /moi          : 200 {'efface_en_base': 2, 'conserve': ['sauvegardes jusqu'a leur expiration', 'journaux sans identite']}
GET apres effacement : 200 {'demandeur': 'Camille', 'reservations': []}
GET autre personne   : 200 {'demandeur': 'Sacha', 'reservations': [{'id': 3, ...}]}
```

La dernière ligne démontre la faute sans qu'on ait eu besoin de la chercher. Ces routes prennent l'identité en paramètre, donc rien n'empêche d'appeler `DELETE /moi?demandeur=Camille` en étant Sacha, et le compte de l'avant-dernière ligne dit quelles lignes sont parties. Une route qui s'appelle `/moi` ne prend pas d'identifiant : elle lit celle du jeton du chapitre 04, par la dépendance du chapitre 05, et le paramètre disparaît de la signature :

```python
@app.delete("/moi")
def effacer_moi(
    utilisateur: Utilisateur = Depends(get_current_user),
    session: Session = Depends(get_session),
) -> dict:
    ...
```

Le paramètre a disparu, et avec lui la question de savoir qui a le droit de le fournir. Ce qui reste à décider est ce que la route répond, et c'est la partie la plus utile de son contrat. `efface_en_base : 2` nomme le compte des lignes parties, et `conserve` nomme les copies qui survivent : une route d'effacement qui rend `204` sans rien dire laisse la personne croire que tout a disparu, y compris les sauvegardes qu'elle ne verra jamais.

La rectification est des trois la plus piégeuse, parce qu'elle touche à l'histoire. Corriger une adresse en place est le cas simple. Le cas difficile est celui où l'ancienne valeur survit dans une table d'historique, dans un journal ou dans un export : une correction n'efface donc pas l'ancienne donnée, elle en crée une seconde. La règle tenable est qu'une correction écrit la nouvelle valeur et ne conserve l'ancienne que si une obligation le justifie, auquel cas la fiche de la section suivante le dit.

Les trois routes écrivent une ligne de journal qui nomme le geste, la date et le compte, jamais la donnée. Une demande d'effacement qui laisse une trace contenant l'adresse effacée n'a rien effacé, elle a déplacé le problème d'une table vers un fichier que personne ne purge.

<a id="10-vi-une-fiche-de-traitement-pour-l-application"></a>

## VI. Une fiche de traitement pour l'application

Une fiche de traitement décrit ce que l'application fait des données. Elle ne vaut que si un relecteur peut la contredire en ouvrant le code, sans discuter l'intention ni la bonne volonté de l'auteur.

### A. Les colonnes de la fiche

Six colonnes suffisent, et chacune se remplit depuis le code : la donnée et l'endroit où elle vit, sa finalité, sa durée, qui peut la lire, à qui elle est transmise, et ce qui la supprime. Une colonne qu'on ne peut pas remplir depuis le code indique une donnée dont le sort n'est pas décidé.

| Donnée | Finalité | Durée | Qui la lit | Transmise à | Ce qui la supprime |
| --- | --- | --- | --- | --- | --- |
| `reservation.demandeur` | rattacher la réservation à la personne, et fonder le contrôle de propriété | 730 jours après la fin | la personne, un administrateur | aucun | purge et `DELETE /moi` |
| `reservation.effectif` | comparer la demande à la capacité de la salle | 730 jours après la fin | la personne, un administrateur | aucun | purge et `DELETE /moi` |
| `reservation.debut`, `reservation.fin` | détecter un chevauchement et libérer la salle | 730 jours après la fin | la personne, un administrateur | aucun | purge et `DELETE /moi` |
| `salle.nom`, `salle.capacite` | décrire la ressource, non une personne | sans objet | tout appelant | aucun | non concernée |
| lignes de journal | instruire un incident | 90 jours | l'exploitant | outil d'agrégation | rotation du fichier |

Les deux dernières lignes disent des choses différentes et méritent d'être lues ensemble. Une salle n'est pas une personne, donc la ressource du socle sort du champ de la fiche, et c'est le signe que la minimisation a été faite. Les journaux, eux, n'ont pas de durée dans le code tant que la rotation n'est pas réglée : la durée de 90 jours est un choix d'exploitation, et il ne tient que si le fichier tourne.

### B. Ce que la relecture doit pouvoir contredire

Trois contrôles se rejouent en une passe, et chacun relie une ligne de la fiche à un endroit du code. Ils se lisent dans cet ordre.

1. Chaque champ du modèle figure dans la fiche, et chaque ligne de la fiche correspond à un champ. Le `telephone` de la section I est le contre-exemple exact : un champ dans le modèle, absent de la fiche, et aucune route pour l'expliquer.
2. Chaque durée de la fiche a une requête qui l'applique. Une durée de 730 jours sans purge est une intention, et le compte rendu par la purge est la seule preuve qu'elle s'applique.
3. Chaque mention de masquage ou de chiffrement a un filtre ou un chiffreur dans le code, et un test qui échoue sans lui. Une mention sans code est une croyance, et une croyance ne survit pas à la première relecture qui ouvre le fichier.

Une fiche est fausse dès qu'un de ces trois contrôles échoue, et c'est ce qui la rend utile : elle se corrige en même temps que le code, ou elle devient un document de communication qui ne protège personne.

<a id="10-exercices"></a>

## Exercices

### Exercice 21 - Retirer un champ et fixer une conservation

Le modèle du socle porte ceci, et `telephone` a été ajouté pour un rappel que personne n'envoie.

```python
class Reservation(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    salle_id: int
    debut: datetime
    fin: datetime
    demandeur: str
    effectif: int
    telephone: str | None = None
```

La table contient six réservations, et la règle de conservation retenue est de deux ans après la fin. La purge est rejouée le 10 décembre 2026.

```python
# couples (debut, fin) presents en base
LIGNES = [
    ("2023-06-03", "2023-06-03"),
    ("2023-09-15", "2023-09-15"),
    ("2023-11-28", "2023-11-28"),
    ("2025-01-11", "2025-01-11"),
    ("2025-02-04", "2025-02-04"),
    ("2025-03-19", "2025-03-19"),
]
```

1. dites, sans ouvrir la base, si `telephone` est collecté et s'il est rendu, et par quelle route ;
2. retirez-le du modèle et du schéma d'entrée, puis dites ce que reçoit un client qui l'envoie encore ;
3. écrivez la purge de la règle de conservation, en rendant le nombre de lignes supprimées ;
4. dites ce que cette purge ne supprime pas.

<details>
<summary>Corrigé - Exercice 21</summary>

**1. Collecté, jamais rendu.** Le contrat OpenAPI se lit par script, route par route. Sur les six routes du socle, `POST /reservations` est la seule à porter `telephone`, et aucune route de lecture ne le rend. Le champ entre donc en base sans usage, et son retrait ne prive aucune route d'une valeur qu'elle lisait.

**2. Le retrait, et ce que reçoit le client.** Deux endroits changent : la colonne quitte `Reservation`, et le champ quitte `ReservationCreate`. Un client qui envoie encore la valeur obtient `200`, et le corps rendu ne contient pas le champ, sans message d'erreur. Avec `model_config = ConfigDict(extra="forbid")` sur le modèle d'entrée, le même envoi rend `422`, avec `Extra inputs are not permitted` et le chemin `['body', 'telephone']`. Le choix se fait selon ce qu'on veut rendre visible, sachant que dans les deux cas la donnée n'est plus conservée.

**3. La purge.**

```python
from datetime import datetime, timedelta
from sqlmodel import delete

DUREE_JOURS = 730


def purger(session: Session, maintenant: datetime) -> int:
    """Supprime les reservations terminees avant la limite, et rend le compte."""
    limite = maintenant - timedelta(days=DUREE_JOURS)
    resultat = session.exec(delete(Reservation).where(Reservation.fin < limite))
    session.commit()
    return resultat.rowcount
```

Rejouée au 10 décembre 2026, la limite tombe au 10 décembre 2024, et les trois réservations de 2023 passent avant elle :

```text
date limite    : 2024-12-10T00:00:00+00:00
base avant     : 6 lignes
lignes purgees : 3
base apres     : 3 lignes
```

Une seconde exécution doit rendre `0` : la condition porte sur `fin`, donc une ligne déjà supprimée ne peut pas revenir. Une purge qui rend deux fois `3` signale une erreur de requête, pas une base qui se remplit.

**4. Ce qu'elle ne supprime pas.** Les sauvegardes, jusqu'à leur expiration, et une restauration ramène les lignes ; les journaux, s'ils ont capté un champ ; les exports déjà remis ; les répliques et les caches. La durée de conservation ne vaut que si elle s'applique à chacune de ces copies, et c'est le point que le compte de la purge ne prouve jamais à lui seul.

</details>

### Exercice 22 - La fiche de traitement et les journaux

L'application écrit aujourd'hui ces deux lignes :

```text
INFO reservation creee par camille.durand@exemple.test, rappel au +33 6 12 34 56 78
INFO reservation 42 annulee par Camille
```

1. dites quels éléments de ces deux lignes ne doivent pas y figurer, et pourquoi le journal est plus exposé que la base ;
2. écrivez le filtre qui les retire, et donnez la sortie obtenue après filtrage ;
3. écrivez le test qui empêche le défaut de revenir ;
4. écrivez la fiche de la ressource `reservation` en quatre colonnes, donnée, finalité, durée, ce qui la supprime, en y ajoutant la ligne des journaux.

<details>
<summary>Corrigé - Exercice 22</summary>

**1. Ce qui ne doit pas y figurer.** L'adresse de courriel et le numéro de téléphone sont deux identifiants directs, et aucun diagnostic ne les demande. Le journal est plus exposé que la base pour trois raisons : il est lu par l'exploitant, donc par quelqu'un qui n'a pas besoin de la donnée ; il est copié dans un outil d'agrégation, ce qui multiplie les endroits où il vit ; et il est conservé plus longtemps que la base, souvent sans purge. Le prénom `Camille` reste, un prénom seul n'étant pas un identifiant direct.

**2. Le filtre, et la sortie.**

```python
MOTIFS = (
    (re.compile(r"[\w.+-]+@[\w-]+\.[\w.]+"), "<email>"),
    (re.compile(r"\+?\d[\d .-]{8,}\d"), "<telephone>"),
)


class Masque(logging.Filter):
    """Filtre du gestionnaire racine : rien ne sort sans passer par lui."""

    def filter(self, record: logging.LogRecord) -> bool:
        texte = record.getMessage()
        for motif, remplacement in MOTIFS:
            texte = motif.sub(remplacement, texte)
        record.msg, record.args = texte, ()
        return True
```

```text
--- sans filtre ---
INFO reservation creee par camille.durand@exemple.test, rappel au +33 6 12 34 56 78
--- avec filtre ---
INFO reservation creee par <email>, rappel au <telephone>
INFO reservation 42 annulee par Camille
```

Le remplacement de `record.args` par un tuple vide n'est pas décoratif : un journal paresseux écrit `logger.info("... %s", valeur)` et formate plus tard ; laisser `args` en place ferait réapparaître la valeur d'origine au formatage.

**3. Le test de non-régression.**

```python
def test_journal_ne_contient_pas_l_email(caplog):
    logger = logging.getLogger("labo.test")
    logger.addFilter(Masque())
    with caplog.at_level(logging.INFO, logger="labo.test"):
        logger.info("reservation creee par %s", EMAIL)
    assert EMAIL not in caplog.text
    assert "<email>" in caplog.text
```

La campagne rend `1 passed in 0.01s`. Sans le filtre, la première assertion échoue et le rapport affiche la ligne fautive avec l'adresse en clair, ce qui est le comportement attendu d'un test qui mesure quelque chose.

**4. La fiche.**

| Donnée | Finalité | Durée | Ce qui la supprime |
| --- | --- | --- | --- |
| `demandeur` | rattacher la réservation à la personne et fonder le contrôle de propriété | 730 jours après la fin | purge et `DELETE /moi` |
| `effectif` | comparer la demande à la capacité de la salle | 730 jours après la fin | purge et `DELETE /moi` |
| `debut`, `fin` | détecter un chevauchement et libérer la salle | 730 jours après la fin | purge et `DELETE /moi` |
| lignes de journal | instruire un incident | 90 jours | rotation du fichier |

Trois lignes disparaissent avec la purge, la quatrième avec la rotation du fichier, et aucune des quatre ne disparaît toute seule : une durée sans mécanisme reste une intention. Les deux colonnes écartées, qui peut la lire et à qui elle est transmise, sont celles que le relecteur remplit en ouvrant le modèle et les dépendances.

</details>

---

[← Chapitre précédent](09-secrets.md) · [Sommaire](Readme.md) · [Chapitre suivant →](11-TP-05-durcissement.md)
