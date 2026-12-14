[← Chapitre précédent](05-autorisation.md) · [Sommaire](Readme.md) · [Chapitre suivant →](09-secrets.md)

# 08 - Chiffrement et protection des données

## Objectifs

Le chapitre précédent a validé des jetons d'identité : il sait qui parle, pas ce que devient une donnée une fois rangée. Le chiffrement des échanges, porté par TLS (Transport Layer Security), s'arrête à la porte du serveur, et la base, la sauvegarde et l'export restent en clair si personne ne s'en occupe. Reste à nommer ce qu'on veut protéger, puis à choisir le mode et la clé qui le protègent.

À l'issue de ce chapitre, vous serez capable de :

- distinguer confidentialité, intégrité et authenticité sur un même besoin ;
- choisir entre chiffrement symétrique et asymétrique selon ce qui est partagé ;
- chiffrer un champ avec un mode authentifié et un nonce tiré à chaque écriture ;
- expliquer ce que le chiffrement des échanges protège, et ce qu'il laisse intact au repos ;
- générer, stocker et faire tourner une clé sans réécrire les données déjà enregistrées.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Versions mesurées

Les sorties recopiées dans ce chapitre ont été obtenues avec Python 3.13.5 et la bibliothèque `cryptography` 51.0.1, sous `pytest` 9.2.0. Un message d'erreur ou une taille d'enveloppe peut changer d'une version à l'autre.

## Sommaire

- [I. Trois propriétés à ne pas confondre](#08-i-trois-propriétés-à-ne-pas-confondre)
- [II. Symétrique, asymétrique, et l'usage de chacun](#08-ii-symétrique-asymétrique-et-lusage-de-chacun)
- [III. Chiffrement authentifié et nonce](#08-iii-chiffrement-authentifié-et-nonce)
- [IV. TLS en transit, données au repos](#08-iv-tls-en-transit-données-au-repos)
- [V. Clés : génération, stockage, rotation](#08-v-clés-génération-stockage-rotation)
- [VI. Hachage de mot de passe et chiffrement](#08-vi-hachage-de-mot-de-passe-et-chiffrement)
- [Exercices](#08-exercices)

<a id="08-i-trois-propriétés-à-ne-pas-confondre"></a>

## I. Trois propriétés à ne pas confondre

La demande arrive rarement nommée, et "il faudrait chiffrer ce champ" en contient trois. Masquer une valeur, empêcher qu'elle change sans qu'on le voie, et savoir qui l'a produite sont trois besoins distincts, que le même mécanisme ne couvre pas toujours. Nommer le besoin avant de choisir l'outil évite d'écrire un chiffrement qui ne protège rien de ce qui compte.

| Propriété | Question posée | Ce qui la détruit |
| --- | --- | --- |
| Confidentialité | qui peut lire cette valeur ? | une lecture par qui n'a pas la clé |
| Intégrité | la valeur reçue est-elle celle écrite ? | une modification qui ne se voit pas |
| Authenticité | qui a produit cette valeur ? | une valeur fabriquée par un autre porteur de clé |

### A. Ce qu'un besoin demande exactement

Trois besoins de l'application de réservation suffisent à séparer les propriétés. Un numéro de téléphone rangé en base demande la confidentialité, pour qu'une copie du fichier ne le livre pas, et l'intégrité par-dessus : une valeur altérée devient un numéro faux que quelqu'un composera. Vérifier qu'un fichier de configuration n'a pas bougé demande l'intégrité seule, et rien n'oblige à le rendre illisible. Recevoir une notification d'un partenaire demande l'authenticité, sans confidentialité si le contenu n'est pas sensible.

Un contrôle d'intégrité seul ne dit pas d'où vient la valeur. Une somme de contrôle rangée à côté de la donnée la protège d'une corruption de disque, pas d'une réécriture : qui peut écrire la valeur peut recalculer la somme. C'est l'authenticité qui manque, et elle demande une clé que l'écrivain ne partage pas avec n'importe qui.

Une nuance sépare les deux dernières. Avec une clé partagée, l'authenticité vaut entre les détenteurs de cette clé et pas au-delà : trois partenaires qui partagent la même clé peuvent tous produire un message que les deux autres tiendront pour authentique. Une paire de clés lève cette limite, et déplace le problème vers la confiance dans la clé publique, que la section II aborde.

Un même outil couvre souvent deux propriétés sans les nommer. Un mode authentifié, décrit plus bas, rend une valeur illisible et refuse une valeur modifiée : confidentialité et intégrité d'un seul geste, pour qui détient la clé. Ce qu'il ne donne jamais, c'est l'authenticité envers un tiers : le destinataire d'une valeur chiffrée avec une clé partagée ne peut pas prouver à un juge que c'est bien l'autre partie qui l'a écrite, puisque lui aussi détient la clé.

Reste une limite que le chiffrement ne franchit pas, et qu'il vaut mieux dire tôt. Le chiffrement protège la donnée d'un lecteur qui n'a pas la clé, pas d'un lecteur autorisé. L'application déchiffre pour servir la valeur, donc une route trop bavarde, une injection, un export ou un journal rendent la donnée en clair malgré une base parfaitement chiffrée.

> 💡 Nommer avant de choisir. Une phrase suffit, et elle se cite en relecture de code : "personne d'autre ne doit lire ce numéro, et personne ne doit pouvoir le changer sans que je le voie".

<a id="08-ii-symétrique-asymétrique-et-lusage-de-chacun"></a>

## II. Symétrique, asymétrique, et l'usage de chacun

Le chiffrement symétrique emploie une seule clé, la même pour chiffrer et pour déchiffrer. L'asymétrique en emploie deux, une publique que tout le monde peut lire et une privée que son porteur garde. Le choix ne se fait pas sur la solidité, comparable entre les deux familles, mais sur ce qui doit être partagé et avec qui.

### A. Une clé partagée suffit quand le partage est clos

Le cas le plus fréquent dans une application est celui où celui qui écrit et celui qui lit sont le même système : une colonne chiffrée, une sauvegarde, un export. La clé ne sort alors pas du serveur, et le chiffrement symétrique est le bon outil, parce qu'il est rapide et qu'il ne demande aucune infrastructure.

```python
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

cle = AESGCM.generate_key(bit_length=256)
```

L'appel rend 32 octets, la taille de clé de l'algorithme de chiffrement symétrique le plus répandu, AES (*Advanced Encryption Standard*), dans sa variante à 256 bits. La difficulté ne vient pas de la clé mais de sa distribution : dès que plusieurs partenaires doivent se lire entre eux, chaque paire réclame sa propre clé, et quatre partenaires en demandent six. Six clés à distribuer, six façons d'en perdre une.

Ce qui se partage, ce n'est pas seulement la clé mais la confiance dans les personnes. Une clé symétrique confiée à un partenaire est connue de quiconque a lu son fichier de configuration, ce qui ne se compte pas et ne se révoque pas. La rotation ne protège que ce qui a été chiffré après elle : ce qui a circulé avant reste lisible par tous ceux qui détenaient la clé.

Un système qui garde beaucoup de valeurs chiffrées ne les range pas toutes sous une clé unique, pour une raison pratique autant que théorique. La pratique courante est le chiffrement par enveloppe : une clé maîtresse reste hors de la base, et chaque valeur, ou chaque groupe de valeurs, est chiffrée par une clé de données tirée pour l'occasion, elle-même chiffrée par la clé maîtresse. Faire tourner la clé maîtresse ne demande alors que de rechiffrer les clés de données, jamais les données.

La génération mérite un mot, parce qu'elle est souvent remplacée par autre chose. `AESGCM.generate_key` tire la clé par le générateur du système, celui dont on ne prédit pas la suite. Le module `random` de la bibliothèque standard convient à un tirage de jeu et pas à une clé, parce que son état se reconstruit à partir de quelques sorties ; le module `secrets` existe précisément pour ce que `random` ne doit pas faire.

Le partage clos a une fin, et c'est le partenaire. Dès qu'une autre organisation doit lire la valeur, deux options seulement : lui remettre une clé symétrique, qui devient alors une clé de plus à révoquer chez elle le jour où le contrat s'arrête, ou passer à une paire de clés, qui évite de transporter un secret partagé.

### B. Une paire de clés ne sert pas qu'à chiffrer

Une paire de clés porte deux usages qu'on confond, parce que les mêmes objets apparaissent des deux côtés. Chiffrer et signer n'ont ni le même but ni le même sens de circulation.

| Usage | Ce qui produit | Ce qui vérifie |
| --- | --- | --- |
| Confidentialité | la clé publique du destinataire | sa clé privée |
| Signature | la clé privée de l'émetteur | sa clé publique |

Chiffrer avec la clé publique du destinataire, que lui seul peut ouvrir avec sa clé privée, sert la confidentialité. Signer avec sa propre clé privée, que chacun vérifie avec la clé publique correspondante, sert l'authenticité et l'intégrité : le destinataire n'a rien à garder de secret pour contrôler. L'asymétrie ne règle pas pour autant la question de confiance, car rien dans une clé publique ne dit à qui elle appartient, et c'est un tiers, une autorité de certification, qui répond de ce lien.

Un certificat n'est rien d'autre que cette réponse rendue portable : une clé publique, un nom, une durée de validité, et la signature de l'autorité qui atteste que les trois vont ensemble. C'est ce que le client vérifie au début d'une connexion, et c'est pourquoi une autorité compromise ou un certificat fabriqué mettent en cause la troisième propriété de la section I sans toucher au chiffrement lui-même.

Une signature ne couvre pas le message directement, elle couvre son empreinte. On hache le message, on signe l'empreinte, et le vérificateur refait le même calcul : c'est ce qui permet de signer un document de plusieurs mégaoctets à coût constant, et c'est aussi ce qui rend une signature liée au moindre octet du message, sans quoi elle attesterait d'un contenu qui a pu changer.

Une confusion fréquente consiste à chiffrer avec sa propre clé privée pour prouver son identité. Le geste produit bien quelque chose que la clé publique vérifie, mais il ne protège rien : la clé publique étant publique, n'importe qui lit le message. Ce n'est pas un chiffrement, c'est une signature mal nommée, et la distinction n'est pas de vocabulaire, elle dit qui peut lire.

Les durées de vie ne se ressemblent pas non plus. Une clé symétrique se change sans prévenir personne, puisque celui qui chiffre et celui qui déchiffre sont le même système ; une paire de clés se change plus rarement, parce que la clé publique a circulé et que sa nouvelle version doit être publiée avant que l'ancienne cesse d'être acceptée.

Le coût tranche le reste. Une clé publique d'un algorithme à factorisation se compte en milliers de bits là où une clé symétrique en demande 256, et une opération asymétrique coûte plusieurs ordres de grandeur de plus que l'opération symétrique sur le même volume. En pratique les deux familles travaillent donc ensemble : l'asymétrie sert à convenir d'une clé symétrique, et le volume est chiffré avec elle. C'est exactement ce que fait le protocole qui porte les échanges.

![Les deux familles de clés et ce que chacune permet, avec le partage comme critère. Ce qui change : le choix ne porte pas sur la solidité mais sur ce qui doit circuler, et une paire déplace le problème vers l'identité de la clé publique.](assets/svg/cle-partagee-cle-paire.svg)

<a id="08-iii-chiffrement-authentifié-et-nonce"></a>

## III. Chiffrement authentifié et nonce

Un chiffrement qui rend un texte indéchiffrable sans prévenir ne suffit pas. Ce qu'il doit garantir, c'est aussi que le texte rendu est celui qui a été écrit : sans cela, l'application déchiffre, obtient une valeur plausible, et la sert sans savoir qu'elle a changé.

Un algorithme de chiffrement par blocs traite seize octets à la fois, et un mode est la règle qui enchaîne ces blocs pour couvrir un message plus long. Les modes anciens traitent chaque bloc isolément, si bien que deux blocs identiques produisent deux chiffrés identiques et laissent deviner la structure du message, ce qui suffit à reconnaître un champ constant dans une colonne. Le mode CTR (*Counter*) transforme le chiffrement par blocs en flot continu et fait disparaître cette ressemblance, sans rien ajouter à la vérification. Le mode GCM (*Galois/Counter Mode*) fait la même chose et calcule en plus une étiquette sur l'ensemble.

### A. Pourquoi un mode authentifié

Un mode authentifié joint au chiffre cette étiquette, et le couple porte un nom, chiffrement authentifié avec données associées, ou AEAD (*Authenticated Encryption with Associated Data*). AES en mode GCM en est un, et la bibliothèque le nomme `AESGCM`.

```python
# app/securite/champs.py
import os

from cryptography.hazmat.primitives.ciphers.aead import AESGCM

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

L'enveloppe rangée en base contient le nonce puis le chiffre, et rien d'autre. Sur la valeur de laboratoire `+33 6 12 34 56 78`, une exécution rend ceci, le nonce et le chiffre changeant à chaque appel :

```
clé           : 32 octets
enveloppe     : 45 octets
nonce         : 3e087fc81f3dfc195a2bccbb
chiffre       : 1cfe2f90c917f74a146f05e4b068a84d7a8d4224b0b4c2f828838a3ab1f0d2c9cc
relecture     : +33 6 12 34 56 78
autre clé     : refus, InvalidTag
octet modifié : refus, InvalidTag
```

Les 45 octets se décomposent sans reste : 12 de nonce, 17 de clair et 16 d'étiquette, que la bibliothèque ajoute au chiffre sans qu'on la voie. Les deux dernières lignes sont le fait du mode : une autre clé échoue, et un seul octet modifié échoue aussi, par la même exception `InvalidTag`.

Le surcoût de l'enveloppe n'est pas anecdotique : 45 octets pour 17 de donnée, dont 28 ne servent qu'à retrouver le nonce et à vérifier l'étiquette. Sur une colonne courte, le stockage fait plus que doubler, et c'est le prix de l'intégrité. Il se paie sans hésiter sur un numéro de téléphone ou une adresse, et il se discute sur des millions de lignes d'un identifiant qui n'a rien de sensible.

L'étiquette n'est pas une somme de contrôle déguisée, et c'est ce qui la distingue. Elle se calcule avec la clé : quelqu'un qui modifie le chiffre sans détenir la clé ne peut pas recalculer une étiquette juste, donc la modification se voit toujours, là où une somme de contrôle se refait aussi facilement que la donnée qu'elle couvre.

Un mode non authentifié ne dit rien de tel. Le même octet modifié, sur le même numéro, chiffré en mode CTR puis déchiffré avec la bonne clé :

```
CTR, octet 0 modifié : *33 6 12 34 56 78
```

Aucune exception, un résultat, et un numéro qui n'est plus celui d'origine. L'application n'a aucun moyen de faire la différence avec un numéro juste. C'est pourquoi le choix du mode compte autant que celui de l'algorithme, et pourquoi un mode authentifié se prend par défaut, sans exception.

Le nonce qui change à chaque appel a un second effet, et il compte pour la confidentialité. Deux écritures de la même valeur produisent deux enveloppes différentes, donc une copie de la base ne révèle pas que deux réservations portent le même numéro de téléphone. Un chiffrement à nonce fixe, choisi pour rendre les valeurs comparables, rend aussi cette égalité visible à qui lit la base.

Le modèle porte l'enveloppe, jamais le clair. La colonne est binaire, et le champ en clair n'existe pas dans le modèle, ce qui évite qu'une sérialisation le serve par distraction.

```python
# app/models/reservation.py
class Reservation(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    demandeur: str
    telephone_chiffre: bytes | None = None
```

Vérifié sur SQLModel avec SQLite : la valeur relue est bien de type `bytes`, et c'est le service qui appelle `dechiffrer` au moment où il a besoin du numéro, jamais plus tôt. Deux colonnes, l'une chiffrée et l'autre en clair, finiraient par servir la seconde.

### B. Le nonce, et l'erreur qui casse tout

Le nonce est un nombre employé une seule fois sous une clé donnée. En GCM, il fait 12 octets, et sa valeur n'a pas besoin d'être secrète : elle se range à côté du chiffre, en clair. Ce qui compte est qu'elle ne se répète jamais sous la même clé, et la bibliothèque laisse cette décision à l'appelant, puisque lui passer `None` lève une `TypeError` au lieu de la tirer.

La répétition ne provoque aucune erreur, et c'est ce qui la rend dangereuse. Deux clairs différents chiffrés avec le même nonce et la même clé se déchiffrent tous les deux, sans un mot. Mesure faite sur deux numéros voisins : la différence entre les deux chiffrés est égale à la différence entre les deux clairs, autrement dit les deux messages se lisent l'un par l'autre.

Situer le risque vaut mieux que le redouter. Un nonce de 96 bits tiré au hasard ne se répète pas de façon appréciable avant plusieurs milliards de messages sous une même clé, ce qui laisse de la marge à une application ordinaire. Un compteur, lui, se répète dès qu'il repart de zéro, et c'est exactement ce que produisent un redémarrage, un déploiement, ou une seconde instance qui reprend le même fichier d'état.

Deux règles en découlent, et elles s'écrivent dans le code. Le nonce se tire par `os.urandom(TAILLE_NONCE)` à chaque écriture, jamais par un compteur remis à zéro au redémarrage, jamais par une constante de configuration. Et il se range dans l'enveloppe, sans quoi le déchiffrement n'a aucun moyen de le retrouver.

Il reste un usage qui vaut d'être connu, les données associées. Elles ne sont pas chiffrées, mais elles entrent dans le calcul de l'étiquette, ce qui lie un chiffré à son contexte. En y passant l'identifiant de la ligne, recopier l'enveloppe d'une réservation sur une autre est refusé :

```
bonne ligne      : b'+33 6 12 34 56 78'
ligne 42 vers 43 : refus, InvalidTag
```

Le nonce, lui, ne se passe jamais par là : il est un argument de l'appel, pas une donnée associée. Une donnée associée sert à décrire le contexte dans lequel le chiffré a un sens, pas les paramètres sans lesquels le déchiffrement ne peut pas commencer.

Une donnée associée doit pouvoir être reconstituée au déchiffrement, sinon elle ne sert à rien. L'identifiant de ligne convient parce qu'il vient de la requête qui a ramené l'enveloppe ; une valeur que le code devrait deviner, un horodatage ou un compteur recalculé, ne convient pas et rend le champ illisible le jour où le calcul change.

<a id="08-iv-tls-en-transit-données-au-repos"></a>

## IV. TLS en transit, données au repos

Le chiffrement des échanges est celui qu'on ne choisit pas, puisqu'il est déjà là. Il couvre un trajet, entre le client et le serveur, et la question qui compte est de savoir où ce trajet s'arrête.

### A. Ce que le chiffrement des échanges ferme

Pendant le trajet, TLS donne les trois propriétés de la section I : personne ne lit ce qui passe, personne ne le modifie sans que l'autre extrémité s'en aperçoive, et le client sait qu'il parle au serveur attendu. Un réseau partagé, un point d'accès public ou un mandataire ne suffisent donc plus à lire une requête ni une réponse.

| Ce que TLS couvre | Ce qu'il ne couvre pas |
| --- | --- |
| la lecture du trafic sur le réseau | la lecture du fichier de base |
| la modification pendant le transport | la modification en base |
| l'identité du serveur | la lecture d'une sauvegarde ou d'un export |

Le trajet s'arrête à la porte du serveur. Ce que l'application reçoit est en clair, ce qu'elle range l'est aussi, et TLS n'a plus rien à dire sur ce qui suit : le fichier de la base, la copie de sauvegarde, l'export, la ligne de journal, la réplique. Pour l'application de réservation, la base est un fichier SQLite, et recopier ce fichier suffit à lire les valeurs qu'il contient.

La fuite la plus fréquente ne demande aucune attaque, et elle est dans le code. Une ligne de journal qui recopie le corps de la requête pour déboguer range le numéro en clair dans un fichier que personne ne chiffre, qu'on lit sans droit particulier et qu'on garde plus longtemps que la donnée d'origine. Le chiffrement d'une colonne ne sert à rien si la même valeur traverse une trace en clair.

Une nuance de déploiement mérite d'être dite, parce qu'elle décide de ce que "chiffré de bout en bout" veut dire. Quand un répartiteur de charge termine TLS, le trafic reprend en clair entre lui et l'application, sur le réseau interne. La donnée reste protégée sur le trajet public et circule sans chiffrement à l'intérieur, ce qui déplace le périmètre de confiance au lieu de le supprimer.

> ⚠️ Un chiffrement d'échanges n'est pas un chiffrement de données. Une application entièrement en TLS dont la base est en clair protège la donnée pendant quelques millisecondes, et la laisse lisible pendant des années.

Le chiffrement au repos ne remplace pas TLS pour autant, et l'inverse est vrai aussi : les deux couvrent des moments différents. La donnée sensible traverse les deux, la clé de l'un n'a aucune raison d'être la clé de l'autre, et une clé compromise ne doit pas ouvrir les deux à la fois.

La sauvegarde est le point faible habituel. Une production chiffrée dont la sauvegarde est un export en clair protège la base vivante et expose l'archive, qui est justement ce qu'on garde le plus longtemps et ce qu'on déplace le plus. La question à poser n'est donc pas "la base est-elle chiffrée", mais "par où passe cette valeur, et chacune de ces copies est-elle protégée".

Les endroits à regarder tiennent en quatre lignes, et le dernier est toujours celui qu'on oublie :

- la colonne, et son chiffrement quand elle est sensible ;
- les copies de la base, sauvegardes et répliques, produites par le même geste que la production ;
- les journaux applicatifs et les messages d'erreur, qui recopient souvent ce qu'on ne voulait pas ranger ;
- les exports et les fichiers de travail, ceux qu'un service produit pour un partenaire ou pour un tableur.

<a id="08-v-clés-génération-stockage-rotation"></a>

## V. Clés : génération, stockage, rotation

Une clé se génère par la bibliothèque, jamais par un mot de passe tapé au clavier ni par une chaîne écrite dans un fichier de configuration. Reste la question qui décide de la tenue du dispositif : où vit cette clé, qui peut la lire, et comment la remplacer sans perdre les données déjà rangées.

### A. Faire tourner une clé sans perdre les données

Le chiffré doit porter de quoi savoir avec quelle clé il a été produit. Une enveloppe commence donc par un octet de version, que le trousseau traduit en clé réelle.

```python
# app/securite/champs.py, la version de clé en tête d'enveloppe
def chiffrer(trousseau: dict[int, bytes], clair: str) -> bytes:
    """Chiffre avec la version de clé la plus récente du trousseau."""
    version = max(trousseau)
    nonce = os.urandom(TAILLE_NONCE)
    chiffre = AESGCM(trousseau[version]).encrypt(nonce, clair.encode("utf-8"), None)
    return bytes([version]) + nonce + chiffre
```

```python
def dechiffrer(trousseau: dict[int, bytes], enveloppe: bytes) -> str:
    """Rend le clair en choisissant la clé par la version de l'enveloppe."""
    version = enveloppe[0]
    nonce = enveloppe[1 : 1 + TAILLE_NONCE]
    chiffre = enveloppe[1 + TAILLE_NONCE :]
    return AESGCM(trousseau[version]).decrypt(nonce, chiffre, None).decode("utf-8")
```

Ces deux fonctions remplacent celles de la section III dans le même fichier : dès qu'une
deuxième clé existe, la signature sans trousseau n'a plus de sens et disparaît. Un fichier qui
garderait les deux versions verrait la seconde écraser la première sans un mot, et les appels
écrits pour la première lèveraient un `TypeError`.

La rotation tient alors en trois gestes, dans cet ordre : la nouvelle version rejoint le trousseau et rien n'est réécrit, les lignes se réécrivent avec la nouvelle version au fil des écritures et des lectures, puis l'ancienne version quitte le trousseau quand plus aucune enveloppe ne la porte. Mesure faite sur trois lignes :

```
versions en base  : [1, 1, 1]
relecture v1      : ['+33 6 12 34 56 78', '+33 6 98 76 54 32', '+33 7 00 11 22 33']
après ajout de v2 : ['+33 6 12 34 56 78', '+33 6 98 76 54 32', '+33 7 00 11 22 33']
versions en base  : [2, 2, 2]
après retrait v1  : ['+33 6 12 34 56 78', '+33 6 98 76 54 32', '+33 7 00 11 22 33']
```

Trois lignes suffisent ici, et le même code tient sur un million : ce qui coûte n'est pas la réécriture, c'est de savoir quand elle est finie. Sans octet de version, il faut choisir entre tout réécrire d'un coup, dans une transaction qu'on ne peut pas interrompre, et laisser la moitié des lignes dans l'ancienne clé le jour où elle casse.

La version en tête d'enveloppe n'est pas la seule façon de faire. Une colonne `cle_id` à côté du chiffré dit la même chose en clair, se lit dans une requête, et permet de compter ce qui reste à migrer avant de retirer une clé, ce qu'un octet isolé ne montre pas sans parcourir toutes les lignes. Un octet tient en revanche dans la même colonne que la donnée, ce qui évite une colonne de plus sur une table large.

Une rotation ne répare rien. Si la clé a fuité, tout ce qu'elle a chiffré est à considérer comme lu : la rotation limite la durée de l'exposition, elle ne l'annule pas. C'est la raison pour laquelle la date de dernière rotation se note quelque part, et pourquoi un incident sur une clé se traite comme un incident sur les données, pas comme une opération de maintenance.

Combien de versions garder ? Deux suffisent le plus souvent : celle qui chiffre et celle qui déchiffre encore. La bonne mesure n'est pas le nombre de clés du trousseau mais le nombre de lignes qui portent encore l'ancienne, et une version oubliée dans le trousseau est une clé qui traîne.

Un trousseau rangé dans un fichier du dépôt n'est pas un trousseau. À deux versions il tient dans deux variables d'environnement ; le jour où il en faut trois, c'est le signe qu'une migration n'a pas été terminée plutôt qu'une raison d'ajouter une clé.

Une clé tirée au démarrage du processus est une clé perdue au redéploiement suivant. Le symptôme est net : les valeurs écrites lundi ne se relisent plus mardi, et le champ se remplit de valeurs qu'on finit par écraser parce que l'exception ne se traite pas. Une clé qui protège des données rangées survit aux redémarrages, et c'est ce qui la distingue d'une clé de session.

L'emplacement de la clé compte autant que sa taille. Elle ne vit ni dans le dépôt, ni dans la base qu'elle protège, ni dans le même dossier que la sauvegarde, sinon la copie de la base et la copie de la clé voyagent ensemble et le chiffrement ne protège plus rien. Une variable d'environnement lue au démarrage ou un coffre de secrets convient ; dans les deux cas la clé se sauvegarde à part des données, et sa perte est une perte de données.

> ⚠️ Une clé dérivée d'une phrase de passe se dérive lentement. `os.urandom` quand la clé est tirée au hasard, et une fonction de dérivation prévue pour cela, scrypt ou Argon2id, quand elle doit venir d'une phrase. Une fonction de hachage rapide employée pour cela rend la phrase de passe attaquable au rythme d'une empreinte de mot de passe.

<a id="08-vi-hachage-de-mot-de-passe-et-chiffrement"></a>

## VI. Hachage de mot de passe et chiffrement

Les deux opérations se ressemblent à l'appel et diffèrent par une question : a-t-on besoin de retrouver le clair ? Un mot de passe ne se retrouve jamais, un numéro de téléphone se réaffiche.

### A. Un hachage ne se déchiffre pas

Un hachage est une fonction à sens unique : elle rend une empreinte de taille fixe, on ne remonte pas de l'empreinte au clair, et la vérification consiste à recalculer. Un chiffrement est réversible par construction, et sa clé est le seul moyen de retrouver le clair.

| | Hachage | Chiffrement |
| --- | --- | --- |
| Réversible | non | oui, avec la clé |
| Clé | aucune pour vérifier | indispensable |
| Usage | vérifier un mot de passe | restituer un numéro, une adresse |
| Erreur coûteuse | hacher un champ à réafficher, la donnée est perdue | chiffrer un mot de passe, la clé ouvre tous les comptes |

Les réglages ne se transposent pas non plus. Un hachage de mot de passe se règle par un sel et par un coût : le sel empêche que deux comptes partageant le même mot de passe portent la même empreinte, et le coût règle le temps d'un calcul, donc le prix d'une tentative. Un chiffrement ne se règle ni par un sel ni par un coût : il a une clé, et sa solidité tient à cette clé et à la façon dont elle est gardée.

Les deux erreurs se rencontrent, et en sens inverse. Hacher un champ dont l'application doit afficher la valeur rend la donnée définitive et inutilisable, sans recours. Chiffrer une colonne de mots de passe fait dépendre tous les comptes d'une seule clé, et celui qui l'obtient lit l'ensemble d'un coup, alors qu'une empreinte de mot de passe se casse une par une, à un coût qui se règle.

Une troisième erreur est plus discrète, et elle consiste à hacher avec la bonne fonction mais au mauvais rythme. Une empreinte produite par une fonction rapide se casse à un rythme qui rend la protection illusoire, et le défaut ne se voit pas dans le code : l'appel est correct, l'empreinte est irréversible, et la base n'en est pas moins lisible en pratique.

Chercher dans une colonne chiffrée, enfin, ne fonctionne pas, et c'est la question qui arrive toujours après. Une condition d'égalité sur la colonne, du type `telephone = ?`, ne trouve rien, puisque la même valeur chiffrée deux fois donne deux chiffrés différents. Deux réponses existent, aucune n'est gratuite : ranger à côté du chiffré un index aveugle, calculé par un code d'authentification de message, ou HMAC (*Hash-based Message Authentication Code*), sur la valeur normalisée avec une clé distincte, ce qui rend l'égalité cherchable et révèle seulement quels enregistrements partagent la même valeur ; ou renoncer à la recherche exacte et ranger la correspondance dans une table à part, moins exposée.

Sur la fiche de réservation, cela donne deux sortes de champs et deux traitements. Le nom du demandeur, le début, la fin et l'effectif restent en clair, parce qu'ils servent à décider d'un chevauchement et à afficher un planning. Le numéro de téléphone se chiffre, parce qu'il ne sert qu'à joindre quelqu'un, et que rien dans le métier n'a besoin de le comparer.

La règle tient donc en une ligne : un mot de passe se hache, avec une fonction lente et salée prévue pour cela, et le reste se chiffre, avec un mode authentifié et une clé rangée ailleurs que la donnée. Aucune des deux opérations ne remplace l'autre, et aucune colonne ne demande les deux.

<a id="08-exercices"></a>

## Exercices

### Exercice 17 - Chiffrer un champ et refuser une autre clé

La fiche de réservation porte un champ `telephone` que le contrat de l'application ne publie pas. Il se range dans une colonne binaire et se relit quand le service en a besoin ; la clé est passée en paramètre, un `bytes` de 32 octets.

1. écrivez la paire `chiffrer` et `dechiffrer`, l'enveloppe rangée en base portant de quoi retrouver le clair ;
2. donnez la taille de l'enveloppe pour un numéro de 17 caractères, et décomposez-la ;
3. écrivez les deux tests qui montrent l'aller-retour et le refus d'une autre clé, puis relevez la ligne de résumé de la campagne ;
4. dites ce que le second test prouve, et ce qu'il ne prouve pas.

<details>
<summary>Corrigé - Exercice 17</summary>

**1. La paire de fonctions.** C'est celle de la section III, sans trousseau : l'exercice mesure la
taille de cette enveloppe-là. Le fichier du projet, lui, porte ensuite la version de la section V,
qui la remplace.

```python
# app/securite/champs.py
import os

from cryptography.hazmat.primitives.ciphers.aead import AESGCM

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

**2. La taille.** 45 octets, mesurés : 12 de nonce, 17 pour le numéro en UTF-8, et 16 d'étiquette. L'étiquette ne se stocke pas à part, c'est la fin du chiffre que rend la bibliothèque.

**3. Les deux tests et la campagne.**

```python
# tests/test_champs.py
import pytest
from cryptography.exceptions import InvalidTag
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

from app.securite.champs import chiffrer, dechiffrer

TELEPHONE = "+33 6 12 34 56 78"
CLE = AESGCM.generate_key(bit_length=256)


def test_aller_retour_rend_le_meme_telephone():
    enveloppe = chiffrer(CLE, TELEPHONE)
    assert dechiffrer(CLE, enveloppe) == TELEPHONE


def test_autre_cle_refusee():
    enveloppe = chiffrer(CLE, TELEPHONE)
    autre = AESGCM.generate_key(bit_length=256)
    with pytest.raises(InvalidTag):
        dechiffrer(autre, enveloppe)
```

`python -m pytest -q` rend la ligne obtenue, la durée variant d'une machine à l'autre : `2 passed in 0.07s`.

**4. Ce que le test prouve, et ce qu'il ne prouve pas.** Il prouve que l'étiquette refuse une clé qui n'est pas celle qui a chiffré, donc qu'une clé recopiée par erreur quelque part ne rend pas un clair faux sans le dire. Il ne prouve pas que la clé est rangée hors de portée, ni qu'aucune copie en clair ne subsiste dans un journal, un export ou une colonne voisine, ni que le nonce est unique : deux écritures qui répéteraient le même nonce passeraient ce test sans bruit.

Facultatif, et utile : un troisième test qui chiffre deux fois la même valeur et affirme que les deux enveloppes diffèrent. Il attrape le nonce fixe, que le test de l'aller-retour ne voit pas.

</details>

### Exercice 18 - Altérer un octet du chiffre

Le script suivant chiffre le même numéro deux fois, en mode authentifié puis en mode CTR, sans rien déchiffrer. Les nonces sont fixes pour que deux exécutions comparent la même chose, ce qui est une faute en production et un confort d'atelier.

```python
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

CLE = AESGCM.generate_key(bit_length=256)
TELEPHONE = b"+33 6 12 34 56 78"
NONCE_GCM = bytes(range(12))
NONCE_CTR = bytes(range(16))

chiffre_aead = AESGCM(CLE).encrypt(NONCE_GCM, TELEPHONE, None)

chiffreur = Cipher(algorithms.AES(CLE), modes.CTR(NONCE_CTR)).encryptor()
chiffre_ctr = chiffreur.update(TELEPHONE) + chiffreur.finalize()
```

1. modifiez le premier octet de chaque chiffré, puis déchiffrez les deux et relevez ce que chacun rend ;
2. nommez ce que le premier mode empêche et que le second laisse passer ;
3. dites ce qu'un porteur de la valeur altérée peut obtenir sans jamais connaître la clé ;
4. dites ce que l'application doit faire de l'exception obtenue, et ce qu'elle ne doit surtout pas faire.

<details>
<summary>Corrigé - Exercice 18</summary>

**1. Les deux déchiffrements.** Le déchiffrement en mode CTR demande la même mise en place que le chiffrement, avec un déchiffreur à la place du chiffreur.

```python
def dechiffrer_ctr(nonce: bytes, chiffre: bytes) -> bytes:
    dechiffreur = Cipher(algorithms.AES(CLE), modes.CTR(nonce)).decryptor()
    return dechiffreur.update(chiffre) + dechiffreur.finalize()


aead_altere = bytearray(chiffre_aead)
aead_altere[0] ^= 0x01
ctr_altere = bytearray(chiffre_ctr)
ctr_altere[0] ^= 0x01
```

L'exécution rend ces deux lignes :

```
authentifié : refus, InvalidTag
non authentifié : b'*33 6 12 34 56 78'
```

**2. Ce que chaque mode fait.** Le mode authentifié recalcule l'étiquette sur le chiffré reçu et refuse de rendre un clair quand elle ne correspond pas : l'altération est détectée, et le clair ne sort pas. Le mode CTR ne porte aucune étiquette, il rend un clair de la même longueur sans rien vérifier, et l'octet modifié devient un autre caractère dans le résultat. La confidentialité est intacte des deux côtés, c'est l'intégrité que le premier mode ajoute.

**3. Ce qu'un porteur de la valeur altérée obtient.** Sans la clé, il ne lit pas le numéro d'origine : le chiffrement tient. Ce qu'il obtient est différent et suffit à nuire : la valeur qu'il a modifiée est servie par l'application comme une valeur juste, et un numéro qui n'est plus celui du demandeur devient un numéro que l'application tiendra pour valide dans toute la suite du traitement. Le défaut n'est pas une lecture, c'est une écriture que personne ne voit.

**4. Ce que l'application fait de l'exception.** `InvalidTag` est un refus, pas un incident technique : la valeur est considérée comme corrompue ou fabriquée, l'application ne rend aucun clair, journalise le fait sans recopier la valeur, et répond une erreur d'état. Ce qu'elle ne fait jamais : rendre une valeur par défaut, rendre un clair partiel, ni réessayer avec une autre clé du trousseau pour voir si celle-là passe, ce qui transformerait un refus en contournement silencieux.

</details>

---

[← Chapitre précédent](05-autorisation.md) · [Sommaire](Readme.md) · [Chapitre suivant →](09-secrets.md)
