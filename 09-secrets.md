[← Chapitre précédent](08-chiffrement-donnees.md) · [Sommaire](Readme.md) · [Chapitre suivant →](10-protection-donnees.md)

# 09 - Secrets, clés et configuration sensible

## Objectifs

Le chapitre précédent a posé qu'une clé se génère, se range et se remplace, sans dire où elle
vit ni qui peut la lire. Une clé rangée dans le dépôt annule le chiffrement qu'elle sert, et un
jeton signé avec une clé publiée ne vaut pas mieux qu'un mot de passe écrit dans un fichier.

À l'issue de ce chapitre, vous serez capable de :

- distinguer configuration, donnée sensible et secret, et ranger une valeur dans la bonne
  catégorie ;
- expliquer ce qu'un fichier d'environnement protège et ce qu'il ne protège pas ;
- charger une configuration par environnement et refuser de démarrer quand elle est
  incomplète ;
- générer une clé de laboratoire et décrire une rotation en deux temps ;
- réagir à un secret versionné autrement qu'en supprimant le commit.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

> ℹ️ Versions. Les sorties de ce chapitre ont été obtenues avec Python 3.13.5, pydantic 2.14.4
> et pydantic-settings 2.16.4. Un message de validation nomme la version qui l'a produit, et
> son texte peut changer d'une version à l'autre.

## Sommaire

- [I. Configuration, donnée sensible, secret](#09-i-configuration-donnée-sensible-secret)
- [II. Pourquoi un fichier d'environnement n'est pas un coffre](#09-ii-pourquoi-un-fichier-denvironnement-nest-pas-un-coffre)
- [III. Charger par environnement](#09-iii-charger-par-environnement)
- [IV. Ce qu'un coffre apporte](#09-iv-ce-quun-coffre-apporte)
- [V. Générer, faire tourner, révoquer](#09-v-générer-faire-tourner-révoquer)
- [VI. Une fuite dans Git](#09-vi-une-fuite-dans-git)
- [Exercices](#09-exercices)

<a id="09-i-configuration-donnée-sensible-secret"></a>

## I. Configuration, donnée sensible, secret

Une application porte des valeurs de trois natures, et les traiter de la même façon est le
premier défaut. Une valeur publiable n'a pas les mêmes lecteurs qu'une valeur qui ouvre un
accès, et la confusion se paie au pire moment : quand il faut décider ce qui est compromis.

La configuration règle le comportement et se publie sans dommage : l'adresse de la base, la
durée de vie d'un jeton, le niveau de journalisation. N'importe qui lisant le code peut la
lire, et c'est même souhaitable, puisqu'elle sert à reproduire une exécution.

La donnée sensible décrit une personne : le nom du demandeur, l'effectif d'une réservation,
un téléphone. Elle vit dans la base, se minimise et se chiffre au repos, et son traitement
relève de la protection des personnes plutôt que de l'accès au système.

Le secret ouvre un accès. Une clé de signature, un mot de passe de base, un jeton d'API : le
service s'en sert, personne n'a besoin de le lire, et sa divulgation ne coûte pas une
relecture mais une réémission. Le critère qui tranche est le coût de la fuite : si publier la
valeur oblige à changer autre chose qu'un fichier, c'est un secret.

| Catégorie | Exemple dans l'API de réservation | Qui la lit | Traitement |
| --- | --- | --- | --- |
| Configuration | `duree_jeton_minutes`, adresse de la base | le développeur, en clair | fichier par environnement, versionné sous forme d'exemple |
| Donnée sensible | nom du demandeur, effectif | le service, pour répondre | base, minimisation, chiffrement au repos |
| Secret | clé de signature, clé de chiffrement | personne | hors du dépôt, permissions, rotation |

Le code porte cette différence. `SecretStr` est le type qui empêche une valeur de s'afficher,
et il suffit à retirer les secrets des traces et des messages d'erreur.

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

Avec les valeurs de laboratoire de ce chapitre, l'impression de l'objet rend ceci, obtenu tel
quel :

```text
base_url='sqlite:///reservations.db' cle_signature=SecretStr('**********') cle_signature_precedente=None duree_jeton_minutes=30
```

Le type ne protège pas la valeur : elle reste en clair en mémoire, et `get_secret_value()` la
rend à qui la demande. Ce qu'il garantit est plus étroit et vaut déjà beaucoup, à savoir
qu'aucun `print`, aucun `repr` et aucun message de validation ne la laisse sortir par
accident.

<a id="09-ii-pourquoi-un-fichier-denvironnement-nest-pas-un-coffre"></a>

## II. Pourquoi un fichier d'environnement n'est pas un coffre

Le fichier d'environnement est la réponse la plus répandue, et c'est une bonne réponse à une
question plus étroite qu'on ne le croit. Il sépare une valeur de son code, ce qui est réel et
utile ; il ne la protège pas, et le croire est ce qui coûte.

Ce qu'il protège : la valeur ne figure ni dans le code ni dans l'historique du dépôt. Le
dépôt peut être publié, cloné, relu par un tiers sans que la clé suive, et c'est l'essentiel
d'une fuite évitée. La condition est stricte : le fichier n'a jamais été indexé, ce qui veut
dire que `.gitignore` est écrit avant le premier secret et non après.

Trois conditions le rendent tenable. Le fichier n'est pas versionné, ses permissions le
ferment au propriétaire seul, et sa valeur ne ressort par aucune autre porte : ni un journal,
ni un message d'erreur, ni une capture d'écran, ni un terminal partagé.

Ce qu'il ne donne pas : il est en clair sur le disque, donc lisible par tout processus du
même compte ; rien ne note qui l'a lu ni quand ; rien n'expire ; et le remplacer demande
d'éditer le fichier sur chaque machine, puis de redémarrer chaque processus. C'est un
contenant local, pas un contrôle d'accès.

### A. Ce qu'un `.env.example` peut contenir

L'exemple documente des noms, et seulement des noms. Une valeur de configuration s'y écrit
avec son défaut, puisqu'elle est publique ; une ligne de secret reste vide, ou porte une
valeur manifestement inutilisable.

Le but est qu'une copie de l'exemple ne démarre pas. Un exemple qui fonctionne donne la même
clé à toutes les personnes qui clonent, et le jour où elle fuit, plus personne ne peut dire
quelle instance s'en servait.

L'exemple du dépôt de démonstration de l'exercice 19 laisse les deux clés vides, et la classe de
réglages de ce dépôt les déclare d'au moins 32 caractères. Cette variante porte un autre nom,
`ReglagesStricts`, et c'est lui que le message ci-dessous affiche ; les autres mesures du
chapitre restent sur `Reglages`. Mesure faite :

```text
1 validation error for ReglagesStricts
cle_signature
  Value should have at least 32 items after validation, not 0 [type=too_short, input_value='', input_type=str]
    For further information visit https://errors.pydantic.dev/2.14/v/too_short
```

L'application refuse de démarrer, et le message nomme le champ. Ce refus est la fonctionnalité,
pas l'incident : la première chose qu'un nouveau venu fait est de produire une clé de
laboratoire sur sa machine, jamais d'en recevoir une.

> 💡 Un exemple qui démarre est un exemple qui circule. Un exemple qui refuse de démarrer oblige
> chacun à produire sa valeur, ce qui laisse une trace de qui a quoi, et empêche qu'une même
> clé serve à dix personnes.

![Les trois niveaux de secret et ce que la fuite du dépôt expose dans chacun. Ce qui change : un fichier d'environnement ne protège que ce qui n'a jamais été versionné, et le coffre s'achète un service à exploiter.](assets/svg/trois-niveaux-secrets.svg)

<a id="09-iii-charger-par-environnement"></a>

## III. Charger par environnement

Une valeur peut venir de quatre endroits, et il faut savoir lequel gagne avant d'écrire la
première ligne. Sans cet ordre, la même application se comporte différemment selon la machine
qui la lance, et le défaut se cherche longtemps.

L'ordre est celui de pydantic-settings, du plus faible au plus fort : le défaut déclaré dans
la classe, puis le fichier `.env`, puis la variable d'environnement du processus, puis
l'argument passé au constructeur. Un coffre, quand il y en a un, se branche comme une source
supplémentaire : il rend la valeur au démarrage, qui arrive ensuite par l'une des deux voies
précédentes.

Le chargement se fait une seule fois, au démarrage, et l'objet obtenu est injecté dans les
routes. Reconstruire les réglages à chaque requête ferait payer la validation à chaque appel,
et surtout laisserait l'application démarrer avec une configuration incomplète.

### A. Priorité des sources et validation au démarrage

Les trois mesures qui suivent viennent du même banc, avec le fichier `.env` du laboratoire qui
déclare `DUREE_JETON_MINUTES=30`. Une variable d'environnement posée à 15 sur la ligne de
commande donne :

```text
durée retenue : 15
```

La variable d'environnement l'emporte sur le fichier, et c'est ce qui permet de faire tourner
la même image avec une valeur différente sans reconstruire. Le fichier `.env` d'un conteneur
n'est qu'un défaut local.

Sans la clé de signature, ni dans le fichier ni dans l'environnement, la construction échoue
avant l'ouverture du port d'écoute, et rend :

```text
1 validation error for Reglages
cle_signature
  Field required [type=missing, input_value={}, input_type=dict]
    For further information visit https://errors.pydantic.dev/2.14/v/missing
```

Une faute de frappe dans le fichier est traitée de la même façon, grâce à `extra="forbid"`.
Avec `DUREE_JETON_MINUTE` au lieu de `DUREE_JETON_MINUTES`, la construction rend :

```text
1 validation error for Reglages
duree_jeton_minute
  Extra inputs are not permitted [type=extra_forbidden, input_value='45', input_type=str]
    For further information visit https://errors.pydantic.dev/2.14/v/extra_forbidden
```

Sans cette option, la variable inconnue serait ignorée en silence, l'application démarrerait
avec 30 quand l'exploitant croit avoir réglé 45, et personne ne verrait l'écart avant
l'incident. Un réglage ignoré sans bruit est plus dangereux qu'un réglage refusé.

Plusieurs environnements se traitent par un fichier par environnement, choisi au lancement, et
en production par les variables fournies par la plateforme plutôt que par un fichier embarqué
dans l'image. Un fichier de production livré avec l'application est une clé livrée avec elle.

Enfin, ce que la validation ne doit jamais devenir : un `try` qui retombe sur une clé par
défaut. Une clé absente est un arrêt, pas un avertissement, parce qu'une application qui
démarre sans clé signe avec autre chose, et ce quelque chose est écrit dans le code.

<a id="09-iv-ce-quun-coffre-apporte"></a>

## IV. Ce qu'un coffre apporte

Un coffre est un service dont le métier est de rendre un secret à qui y a droit, de le noter,
et de le remplacer. Trois propriétés le séparent d'un fichier, et chacune répond à un défaut
observé.

L'accès nominatif et révocable. Le coffre identifie l'appelant, une application ou un rôle, et
accorde le secret à cette identité. Retirer un droit suffit alors à fermer l'accès, là où un
fichier oblige à courir après chaque copie de la valeur sur chaque machine.

Le journal d'audit. Chaque lecture est enregistrée avec l'identité, le nom du secret et
l'horodatage. Un fichier ne note rien : sa lecture est un appel système qui ne laisse pas de
trace, et après une fuite personne ne peut dire depuis quand la clé était lue ni par qui.

La rotation centralisée. La valeur change une fois, au même endroit, et les consommateurs
suivants la reçoivent. Un fichier se remplace sur chaque machine, avec la machine qu'on oublie
et le processus qu'on ne redémarre pas.

Le prix est réel et vaut d'être dit : un coffre est un service à exploiter, une authentification
à configurer, et un mode de panne supplémentaire, puisque coffre indisponible veut dire
application incapable de démarrer. Il se justifie quand plusieurs environnements, plusieurs
consommateurs ou une obligation d'audit l'exigent, pas pour une application de laboratoire sur
une seule machine.

Ce qu'un fichier donne, en revanche, se vérifie en trois lignes, et c'est le niveau raisonnable
du laboratoire : des permissions fermées, contrôlées au démarrage.

```python
def verifier_permissions(chemin: Path) -> None:
    """Refuse un fichier de secret lisible par le groupe ou par les autres."""
    mode = chemin.stat().st_mode
    if mode & 0o077:
        raise PermissionError(f"{chemin} est lisible au-delà du propriétaire")
```

Sur le fichier de clé du laboratoire, le contrôle rend, modes obtenus dans cet ordre :

```text
mode 644 : refusé, cle-de-labo.txt est lisible au-delà du propriétaire
mode 600 : accepté
```

Ce contrôle ferme une porte, la lecture par un autre compte du système, et laisse les deux
autres ouvertes : il n'audite rien et ne fait tourner aucune clé. Le nommer pour ce qu'il est
évite de croire l'application protégée par un `chmod`.

<a id="09-v-générer-faire-tourner-révoquer"></a>

## V. Générer, faire tourner, révoquer

Un secret se génère, se date et se remplace. Les trois gestes tiennent en quelques lignes, et
c'est leur ordre qui décide de ce qu'une fuite coûte.

La génération passe par `secrets`, jamais par `random`, qui convient à un tirage mais pas à une
clé. `secrets.token_urlsafe(32)` rend une valeur de 43 caractères, longueur mesurée sur le
banc de ce chapitre, et chaque appel en rend une différente.

```python
import secrets


def nouvelle_cle() -> str:
    """Rend une valeur de clé de laboratoire, jamais versionnée."""
    return secrets.token_urlsafe(32)
```

Une clé choisie par un humain est réemployée ailleurs ; une clé dérivée du nom de
l'application est devinable ; une clé transmise par messagerie est copiée dans un historique.
La valeur se produit là où elle servira, ou dans le coffre, et nulle part ailleurs.

La datation n'est pas un ornement. Une clé sans date est une clé que personne n'ose changer,
parce que rien ne dit si elle est récente ou oubliée depuis deux ans. La date se note à côté
de la valeur, ou dans le coffre, et la durée de vie se fixe à partir de ce qu'elle protège.

### A. Une rotation en deux temps

Remplacer une clé d'un seul geste refuse d'un coup tous les jetons signés avec l'ancienne :
tous les clients sont déconnectés au même instant, et si un travail de fond signe pendant qu'un
autre vérifie, une partie des requêtes échoue d'une façon que personne ne reproduit.

Le premier temps fait du nouveau la clé de signature, et la vérification accepte les deux. Le
second retire l'ancienne, quand plus aucun jeton signé avec elle ne peut être vivant.

```python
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

Un jeton signé avec l'ancienne clé, éprouvé sur les deux états, rend ceci, obtenu tel quel :

```text
pendant la rotation, jeton signé avec l'ancienne : True
après retrait de l'ancienne, même jeton : False
longueur d'une clé produite par token_urlsafe(32) : 43
```

La condition qui termine le premier temps se calcule, elle ne s'estime pas : il faut attendre
la durée de vie maximale d'un jeton signé avec l'ancienne clé, comptée depuis le moment où
cette clé a cessé de signer. Avec `duree_jeton_minutes` à 30, aucun jeton de l'ancienne
génération ne survit trente minutes après le basculement.

Une rotation qui n'enlève jamais l'ancienne clé n'est pas une rotation. Deux clés valides
indéfiniment, c'est une clé fuitée qui continue de fonctionner, et la tolérance du premier
temps devient permanente par simple oubli.

La révocation, enfin, n'est pas une rotation. Une clé compromise se retire tout de suite, même
si cela déconnecte tout le monde, parce que la tolérance a besoin de deux clés valides et que
l'une des deux est entre d'autres mains. Le temps de confort est exactement ce qu'une fuite
interdit.

<a id="09-vi-une-fuite-dans-git"></a>

## VI. Une fuite dans Git

Le dépôt est le premier endroit où un secret se perd, parce qu'il est le plus copié. Ce qui
rend la fuite grave n'est pas la publication, c'est la copie : chaque clone, chaque fork et
chaque cache d'intégration continue en détient une version complète.

Un dépôt public est parcouru en continu par des robots de collecte. Une clé poussée est donc
présumée lue, et non présumée cachée, et ce raisonnement vaut aussi pour un dépôt privé dont
les accès ne sont pas tous connus.

### A. Supprimer le commit ne suffit pas

Retirer le fichier et commiter le retire de l'arborescence courante seulement. Le commit qui
l'a introduit reste un objet du dépôt, et `git log --all -- .env` l'énumère encore.

Réécrire le dernier commit ne change rien si le secret a été introduit plus tôt, et laisse
l'ancien objet dans le journal des références. Réécrire toute l'histoire, avec les outils faits
pour cela, retire la valeur des objets que vous republiez, mais pas de ce qui a déjà été
cloné, ni des forks, ni des versions mises en cache par la plateforme ; c'est de plus une
opération partagée, qui invalide les copies de chacun et ne se décide pas seul.

L'ordre qui marche est celui de la gravité, pas celui de la propreté :

1. révoquer le secret et en produire un nouveau, tout de suite, sans attendre le nettoyage ;
2. regarder ce que la valeur ouvrait, et ce qui a été fait avec, dans les journaux d'accès du
   service concerné ;
3. nettoyer l'histoire seulement une fois la valeur morte, et en le décidant avec les autres,
   parce que le nettoyage casse les clones ;
4. empêcher la récidive par un `.gitignore` écrit avant, un contrôle local qui refuse un
   fichier d'environnement indexé, et une détection dans la chaîne d'intégration.

> ⚠️ Un secret poussé une fois est un secret à remplacer. Nettoyer l'histoire protège la
> réputation du dépôt, pas l'accès : tant que la valeur est valide, elle fonctionne, où qu'elle
> soit rangée.

La détection automatique mérite une réserve, parce qu'elle rassure à tort. Un contrôle
reconnaît la forme d'une clé connue, pas un mot de passe écrit à la main dans un module de
réglages ; il attrape le cas facile et laisse passer l'autre. Le `.gitignore` reste la
première ligne, et l'habitude de ne jamais indexer un fichier d'environnement la seconde.

<a id="09-exercices"></a>

## Exercices

### Exercice 19 - Sortir les secrets d'un dépôt de démonstration

Un dépôt de démonstration porte trois fichiers. Toutes les valeurs sont factices, écrites pour
l'exercice, et ne donnent accès à rien.

```text
reservation/
  app/conf.py
  .env
  .env.example
```

```ini
# .env, indexé par erreur
BASE_URL=sqlite:///reservations.db
DUREE_JETON_MINUTES=30
CLE_SIGNATURE=cle-de-labo-factice-a-remplacer
CLE_CHIFFREMENT=cle-de-chiffrement-factice-a-remplacer
```

```ini
# .env.example, copié du vrai
BASE_URL=sqlite:///reservations.db
DUREE_JETON_MINUTES=30
CLE_SIGNATURE=cle-de-labo-factice-a-remplacer
CLE_CHIFFREMENT=cle-de-chiffrement-factice-a-remplacer
```

La classe de réglages du dépôt déclare `cle_signature: SecretStr = Field(min_length=32)` et
`cle_chiffrement: SecretStr = Field(min_length=32)`.

1. rangez les quatre variables dans les trois catégories de la section I, et justifiez la ligne
   de la clé de chiffrement, qui n'ouvre aucun accès à distance ;
2. réécrivez `.env.example` pour qu'il documente les quatre noms sans rendre l'application
   démarrable, et dites ce qui empêche le démarrage ;
3. donnez les deux gestes qui empêchent le fichier de revenir dans le dépôt ;
4. dites ce que le retrait de `.env` ne répare pas, et ce qu'il faut faire avant toute autre
   chose.

<details>
<summary>Corrigé - Exercice 19</summary>

**1. Les quatre variables rangées.**

| Variable | Catégorie | Pourquoi |
| --- | --- | --- |
| `BASE_URL` | configuration | publiable, et sa publication ne coûte rien |
| `DUREE_JETON_MINUTES` | configuration | règle un comportement, ne donne aucun accès |
| `CLE_SIGNATURE` | secret | signe les jetons, donc ouvre l'application à qui la détient |
| `CLE_CHIFFREMENT` | secret | déchiffre chaque téléphone de la base, sans passer par le réseau |

La clé de chiffrement est un secret et non une donnée sensible, parce qu'elle n'appartient à
personne et qu'elle ouvre tout : sa fuite ne divulgue pas un enregistrement, elle divulgue
tous ceux d'un champ, sur toutes les sauvegardes où il figure. Le fait qu'elle ne serve qu'en
local ne la range pas ailleurs : le coût de sa fuite est une réémission de toutes les données
chiffrées.

**2. L'exemple qui ne démarre pas.**

```ini
# .env.example, valeurs à produire sur la machine
BASE_URL=sqlite:///reservations.db
DUREE_JETON_MINUTES=30
# au moins 32 caractères, produite par secrets.token_urlsafe(32)
CLE_SIGNATURE=
# au moins 32 caractères, produite par secrets.token_urlsafe(32)
CLE_CHIFFREMENT=
```

Les deux lignes vides suffisent : la contrainte de longueur minimale refuse une valeur vide, et
la construction rend le message mesuré dans la section II, `Value should have at least 32 items
after validation, not 0`. Recopier l'exemple tel quel ne démarre donc pas, et la première
action d'un nouveau venu est de produire ses deux valeurs.

**3. Les deux gestes.** Ajouter `.env` au `.gitignore` et commiter ce `.gitignore` avant le
prochain secret ; puis poser un contrôle local qui refuse d'indexer un fichier d'environnement,
de sorte que la règle ne dépende plus de la mémoire de chacun. Un détecteur dans la chaîne
d'intégration complète le dispositif sans le remplacer : il reconnaît des formes de clés
connues, pas une valeur écrite à la main.

**4. Ce que le retrait ne répare pas.** Les deux valeurs restent dans le commit qui les a
introduites, dans chaque clone déjà fait et dans les objets que la plateforme conserve : elles
sont compromises. La première action est donc de les révoquer et d'en produire de nouvelles,
pas de nettoyer l'histoire. Le nettoyage vient après, quand les anciennes valeurs ne servent
plus à rien.

</details>

### Exercice 20 - Simuler une rotation en deux temps

L'application signe ses jetons avec une clé unique, lue dans `CLE_SIGNATURE`, et deux clients
détiennent un jeton signé avec la clé actuelle, `K1`. La vérification ne connaît aujourd'hui
que cette clé.

1. produisez une clé de remplacement `K2`, et dites où elle s'écrit et où elle ne s'écrit
   jamais ;
2. modifiez le code pour que la vérification accepte `K1` et `K2` pendant la rotation, la
   signature n'utilisant que `K2` ;
3. donnez les deux temps de la rotation et la condition qui termine le premier, chiffrée avec
   la durée de vie de 30 minutes du laboratoire ;
4. écrivez le test qui prouve les deux états, et donnez son résultat ;
5. dites ce qui change dans cette procédure si `K1` a fuité au lieu d'être remplacée par
   précaution.

<details>
<summary>Corrigé - Exercice 20</summary>

**1. La clé de remplacement.** `secrets.token_urlsafe(32)` produit 43 caractères, mesure du
banc. `K2` s'écrit dans le fichier d'environnement de chaque machine, ou dans le coffre quand
il y en a un ; elle ne s'écrit jamais dans le dépôt, ni dans un message, ni dans le fichier
d'exemple, ni dans un ticket.

**2. Le code qui accepte les deux clés.** Le champ optionnel porte l'ancienne, et la
vérification parcourt la liste des clés servies.

```python
class Reglages(BaseSettings):
    cle_signature: SecretStr
    cle_signature_precedente: SecretStr | None = None


def verifier(charge: str, signature: str, reglages: Reglages) -> bool:
    cles = [reglages.cle_signature.get_secret_value()]
    if reglages.cle_signature_precedente is not None:
        cles.append(reglages.cle_signature_precedente.get_secret_value())
    return any(hmac.compare_digest(signer(charge, cle), signature) for cle in cles)
```

La signature, elle, ne lit que `cle_signature` : tout jeton émis pendant la rotation porte
`K2`, et `K1` ne sert plus qu'à ne pas couper le service.

**3. Les deux temps.** Premier temps : `K2` devient `cle_signature`, `K1` passe dans
`cle_signature_precedente`, et les deux sont acceptées. La condition de fin se calcule : aucun
jeton signé avec `K1` ne peut vivre plus de 30 minutes après le basculement, puisque
`duree_jeton_minutes` vaut 30. Second temps, au plus tôt trente minutes après le basculement :
`cle_signature_precedente` revient à `None`, et un jeton signé avec `K1` est refusé.

**4. Le test, et son résultat.** Les deux états se prouvent par deux tests indépendants.

```python
from conf import Reglages
from jetons import signer, verifier

ANCIENNE = "cle-de-labo-ancienne-factice"
NOUVELLE = "cle-de-labo-nouvelle-factice"
CHARGE = "reservation-42"


def test_jeton_ancien_accepte_pendant_la_rotation() -> None:
    reglages = Reglages(cle_signature=NOUVELLE, cle_signature_precedente=ANCIENNE)
    assert verifier(CHARGE, signer(CHARGE, ANCIENNE), reglages) is True


def test_jeton_ancien_refuse_apres_retrait() -> None:
    reglages = Reglages(cle_signature=NOUVELLE)
    assert verifier(CHARGE, signer(CHARGE, ANCIENNE), reglages) is False
```

`python -m pytest -q test_rotation.py` rend `2 passed in 0.07s`. Un seul test qui vérifierait
les deux états successifs dans le même corps ne dirait pas lequel a changé quand il tombe.

**5. Si la clé a fuité.** La procédure de tolérance disparaît. `K1` est retirée immédiatement,
tous les jetons signés avec elle sont refusés, et les clients se reconnectent. Le premier
temps existe pour ne pas couper le service ; quand la clé est entre d'autres mains, ce confort
est précisément le risque, et il ne s'achète pas trente minutes de tranquillité.

</details>

---

[← Chapitre précédent](08-chiffrement-donnees.md) · [Sommaire](Readme.md) · [Chapitre suivant →](10-protection-donnees.md)
