[Sommaire](Readme.md) · [Chapitre suivant →](02-mots-de-passe.md)

# 01 - Authentifier : principes et menaces

## Objectifs

Les journées précédentes ont appris à reconnaître une faiblesse et à corriger son occurrence : l'API (interface de programmation d'application) de réservation refuse désormais ce qu'elle acceptait, et ses tests le prouvent. Reste le mécanisme lui-même, celui qui décide qui parle. Avant d'écrire la première ligne d'authentification, il faut nommer les questions qu'elle tranche, les preuves qu'elle accepte, et les campagnes qu'elle subit.

À l'issue de ce chapitre, vous serez capable de :

- distinguer identification, authentification et autorisation sur un même écran ;
- nommer les trois familles de facteurs et ce que chacune résiste ;
- reconnaître un bourrage d'identifiants, une force brute, une énumération et un rejeu dans une trace ;
- placer le contrôle d'authentification à un seul endroit d'une application FastAPI ;
- journaliser un échec de connexion sans écrire l'identifiant secret ni le mot de passe.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

Les sorties de ce chapitre ont été obtenues avec Python 3.13.5, FastAPI 0.166.0, Pydantic 2.14.4 et Starlette 1.10.0. Les messages rendus par les bibliothèques en dépendent, et peuvent changer d'une version à l'autre.

## Sommaire

- [I. Identification, authentification, autorisation](#01-i-identification-authentification-autorisation)
- [II. Preuves d'identité et facteurs](#01-ii-preuves-didentité-et-facteurs)
- [III. Les attaques contre une page de connexion](#01-iii-les-attaques-contre-une-page-de-connexion)
- [IV. Le point de contrôle dans FastAPI](#01-iv-le-point-de-contrôle-dans-fastapi)
- [V. Journaliser un échec sans écrire le secret](#01-v-journaliser-un-échec-sans-écrire-le-secret)
- [Exercices](#01-exercices)

<a id="01-i-identification-authentification-autorisation"></a>

## I. Identification, authentification, autorisation

Une application demande qui parle, puis ce qu'on a le droit d'y faire, et ces deux questions n'ont ni la même durée de vie ni le même lieu. Les confondre produit du code qui a l'air de contrôler quelque chose, et qui contrôle la mauvaise chose.

### A. Trois questions, trois réponses différentes

Le langage courant emploie les trois verbes l'un pour l'autre, et le code hérite de la confusion. Chacun répond pourtant à une question distincte, avec une réponse de nature différente.

| Verbe | Question posée | Ce qui répond | Ce que le code en fait |
| --- | --- | --- | --- |
| Identifier | qui prétendez-vous être ? | un identifiant, courriel ou numéro | une donnée d'entrée, non vérifiée |
| Authentifier | prouvez-le | un secret, un code, une clé | une vérification, à un instant |
| Autoriser | avez-vous le droit sur cette ressource ? | une décision, oui ou non | une décision, à chaque appel |

Quatre confusions reviennent, et chacune laisse passer quelque chose de précis.

| Confusion | Ce qu'elle laisse passer |
| --- | --- |
| l'identifiant traité comme une preuve | n'importe qui nomme un compte existant et l'endosse |
| la preuve redemandée à chaque geste | un secret qui circule à chaque requête, donc autant d'occasions de le perdre |
| la décision prise dans le contrôle d'authentification | un contrôle qui ne connaît pas la ressource, et ne peut donc pas la protéger |
| le droit déduit de l'interface | un client modifié qui demande ce qu'il n'a pas le droit de faire, et l'obtient |

Un identifiant n'est pas un secret. Il se change, se partage, s'écrit dans un formulaire et se recopie dans un carnet ; le courriel d'un compte figure dans un annuaire, dans un carnet de contacts, dans l'historique d'un autre service. Il est public par nature, et le rendre confidentiel est une illusion d'interface, qui coûte cher le jour où l'annuaire des comptes devient public. Ce qui doit rester secret est la preuve, jamais le nom.

La conséquence dans le code est nette : trois responsabilités, trois endroits. L'identifiant arrive dans le corps de la requête et se valide comme une donnée d'entrée. La preuve se compare à un stockage qui ne la garde pas en clair. La décision se prend sur la ressource visée, à chaque appel, parce que le droit peut changer entre deux appels quand la preuve, elle, a déjà été vérifiée.

Ces trois responsabilités n'ont pas non plus la même durée de vie, et c'est ce qui rend leur séparation utile plutôt qu'élégante. La preuve est vérifiée une fois, à la connexion, puis remplacée par un jeton ou par une session ; la décision est reprise à chaque appel, sur une ressource qui a pu changer de propriétaire entre-temps. Un code qui vérifie le mot de passe au moment de supprimer une réservation a donc deux défauts d'un coup : il redemande un secret à chaque geste, et il le fait dans une fonction qui ne connaît que cette réservation.

Une erreur de catégorie fréquente tient dans les codes de statut : répondre 403 à une requête qui ne présente aucun jeton confond "je ne sais pas qui vous êtes" et "je sais qui vous êtes, et vous n'avez pas le droit". Le premier refus invite à s'authentifier, le second ne l'invite à rien. Les deux ne se traitent pas au même endroit du code, et les mélanger rend le diagnostic impossible côté client.

L'application de réservation, elle, se posait la troisième question sans jamais poser la première. Le champ `demandeur` d'une réservation acceptait n'importe quelle chaîne : l'appelant écrivait un nom, et l'application le croyait. Ce n'était pas une authentification faible, c'était son absence, déguisée en donnée métier.

### B. Ce que l'API de réservation fait aujourd'hui

Depuis les corrections apportées aux faiblesses déjà traitées, un mécanisme subsiste, et il faut savoir ce qu'il vaut avant de le remplacer par autre chose. Trois objets le composent : une table `compte` avec un courriel et une empreinte, une route `POST /connexion` qui rend un jeton, et une dépendance que les routes protégées déclarent pour obtenir le porteur courant.

| Ce que le mécanisme garantit | Ce qu'il ne garantit pas encore |
| --- | --- |
| le mot de passe est empreint par une bibliothèque éprouvée, jamais rangé en clair | un seul secret signe et vérifie, et il vit dans le code de départ |
| la réponse de connexion ne distingue plus un compte inconnu d'un mot de passe faux | le jeton ne porte ni expiration courte ni identifiant, donc rien ne le révoque |
| les tentatives sont bornées, dans une fenêtre glissante | le compteur vit dans la mémoire du processus, et meurt au redémarrage |
| le jeton est vérifié avec un algorithme imposé et une liste de champs exigés | `demandeur` reste une chaîne libre, et rien ne relie une réservation à son auteur |
| les six routes du socle et leurs contrats n'ont pas changé | deux rôles existent dans les données, et aucun ne décide d'un accès |

Une sixième propriété n'a pas de contrepartie en face : aucune route ne déclare la dépendance par obligation, donc une route ajoutée sans elle est ouverte, et rien dans le code ne le signale.

La colonne de droite n'est pas une liste de défauts à corriger un par un : c'est la raison d'être du travail qui suit. Un jeton sans expiration rend la révocation impossible, un `demandeur` libre rend le contrôle au niveau objet sans objet, deux rôles que rien ne consulte ne sont qu'une colonne de plus. Chaque ligne appelle une décision de conception, et aucune ne se règle par un correctif de trois lignes.

La tentation, quand ces trois responsabilités vivent dans la même application, est de les écrire dans la même fonction. Le résultat tient debout, passe ses premiers tests, et ne protège rien.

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

Les trois réponses obtenues en l'exécutant disent ce que le code fait vraiment.

```text
cle absente      : 403 {"code":"refus","message":"Refus."}
cle juste, autrui: 404 {"code":"introuvable","message":"Reservation introuvable."}
cle juste, sien  : 200 {"etat":"annulee"}
```

Quatre défauts, dont aucun ne se voit à la lecture rapide. La clé est unique et partagée : elle ne dit pas qui parle, seulement que l'appelant connaît une valeur, et cette valeur est dans le code source. Le refus d'une preuve absente rend 403, qui est un code d'autorisation pour un problème d'identification. Le nom du code, `refus`, n'existe pas dans l'enveloppe du socle, où les refus d'identité portent `acces_refuse` : recopié tel quel, il ajoute au journal un code orphelin que personne ne saura chercher. Le refus de droit rend 404, ce qui masque l'existence de la ressource mais rend le diagnostic impossible pour l'exploitant. Et surtout, le `demandeur` vient du corps de la requête : l'appelant choisit son identité, donc la comparaison qui suit ne vérifie rien du tout, elle compare deux valeurs qu'il a fournies.

Cet inventaire est l'état de départ, écrit en clair. Une faiblesse connue et nommée n'est pas une dette cachée ; une faiblesse crue corrigée parce que le code est propre est ce qui coûte cher au premier audit.

Le sort du champ `demandeur` résume l'ensemble. Dans la version d'origine, c'est une chaîne fournie par l'appelant ; dans un socle authentifié, c'est une valeur déduite du jeton, que l'appelant ne fournit plus du tout. Le champ garde son nom et son type, et change de nature : il cesse d'être une donnée d'entrée pour devenir une donnée dérivée. C'est le genre de modification qu'aucun schéma de base ne montre, et qui se lit uniquement dans les routes.

> ⚠️ Les valeurs du cours sont factices. Les comptes, jetons, empreintes et adresses employés dans les exemples sont écrits pour être lus, ne correspondent à aucun système et ne fonctionnent nulle part. Un exemple qui ressemble à un vrai secret est un incident qui attend son heure.

<a id="01-ii-preuves-didentité-et-facteurs"></a>

## II. Preuves d'identité et facteurs

Un facteur n'est pas une preuve plus forte, c'est une preuve d'une autre nature. Ce qui décide de la solidité d'une authentification est le nombre de familles différentes qu'un attaquant doit franchir, et non le nombre d'étapes affichées à l'écran.

### A. Connaissance, possession, être

Trois familles se partagent les preuves d'identité. Chacune résiste à une chose et se perd d'une autre manière, et c'est cette asymétrie qui les rend complémentaires plutôt que substituables.

| Famille | Exemples | Ce qu'elle résiste | Comment elle se perd |
| --- | --- | --- | --- |
| connaissance | mot de passe, code de récupération, réponse à une question | la perte ou le vol d'un appareil | réutilisation, hameçonnage, fuite d'un autre service, valeur devinable |
| possession | téléphone qui reçoit un code, clé matérielle, certificat, jeton d'un appareil | le vol d'une base de données | copie, prêt, relais d'un code affiché |
| être | empreinte digitale, reconnaissance faciale | l'oubli et la perte | copie d'une donnée biométrique, et l'impossibilité de la remplacer |

Deux preuves de même famille ne font pas deux facteurs. Un mot de passe et une question secrète sont deux connaissances : qui obtient l'une obtient souvent l'autre, parce que les deux se devinent ou se hameçonnent de la même façon. Deux mots de passe successifs, non plus. L'authentification multifacteur (MFA, *multi-factor authentication*) suppose au moins deux familles différentes, vérifiées dans le même mouvement.

La possession elle-même se divise sur un critère qui décide de tout : la preuve est-elle liée à l'origine de la requête ? Un code à usage unique dérivé du temps, dit TOTP (*Time-based One-Time Password*), se relaie très bien : un site d'imitation le demande au nom de l'application, l'utilisateur le lit sur son téléphone et le recopie, et l'attaquant le présente à son tour dans les secondes qui suivent. Sa force n'est pas là : elle tient à une durée de vie de quelques dizaines de secondes et à un usage unique, qui rendent un code intercepté inutilisable le lendemain. Une clé d'accès matérielle liée à un nom de domaine ne se relaie pas de la même façon, parce que la preuve est calculée pour l'origine réellement visitée. Ce mécanisme relève de WebAuthn (Web Authentication) et sort du périmètre de ce cours, qui ne déploie ni clé matérielle ni fournisseur d'identité. Le nommer suffit à savoir que ce qui manque aux deux autres familles n'est pas un facteur de plus, mais un facteur lié à l'origine.

Une clé d'API, fréquemment rangée dans la même case que la possession, n'est pas un facteur d'humain. Elle prouve qu'un programme autorisé parle, pas qui se sert de ce programme : elle ne se distingue pas d'une copie, et ne se révoque pas sans arrêter le service qui l'emploie.

La famille de l'être porte une propriété qu'aucune des deux autres ne partage : elle ne se remplace pas. Un mot de passe se change le jour où il fuite, une clé se révoque, une empreinte digitale ne se change pas. C'est ce qui justifie qu'elle reste sur l'appareil qui la vérifie et qu'elle n'en sorte pas, sous forme de verdict plutôt que de valeur : un serveur qui reçoit une empreinte et la compare la garde, et cette copie est définitive. Ce n'est pas une raison de l'écarter, c'est une raison de ne jamais en faire le seul facteur d'un compte qu'on doit pouvoir récupérer.

L'ordre des vérifications compte autant que leur nombre. Quand deux facteurs sont demandés, le mot de passe se vérifie avant le code à usage unique, jamais l'inverse : dans l'autre sens, un appelant qui présente un code valide sans le bon mot de passe apprend que son code était juste, et cette information porte sur un secret qui ne devrait rien dire avant la fin du parcours. Le refus, lui, reste identique quel que soit le facteur qui a échoué. Un message qui nomme le facteur fautif indique à qui essaie lequel des deux est déjà franchi, et lui épargne la moitié du travail.

Le coût d'un facteur supplémentaire est réel et se paie trois fois : un écran de plus à chaque connexion, un recours à organiser quand l'appareil est perdu, un support à assurer. Il se justifie quand le pouvoir accordé le justifie, comme la suppression d'une réservation qui appartient à quelqu'un d'autre, et pas par principe sur toutes les routes. Un second facteur imposé sur une route qui ne fait que lire une liste publique coûte à tout le monde et ne protège rien.

Un second facteur ne répare pas non plus un premier facteur faible, et c'est l'erreur d'appréciation la plus fréquente. Un mot de passe réutilisé ailleurs reste réutilisé : celui qui l'obtient par un autre service le présente, franchit le premier facteur, et se heurte seulement au second. Le facteur ajouté divise donc le risque sans l'annuler, et la route de récupération qui rend un compte à qui répond à deux questions mal choisies est souvent plus faible que les deux facteurs réunis.

> 💡 Le recours est la partie du second facteur qu'on oublie de concevoir. Un appareil perdu sans procédure de secours produit un appel au support, puis un contournement improvisé qui annule le facteur pour tout le monde. La procédure se décide en même temps que le facteur, pas après le premier incident.

<a id="01-iii-les-attaques-contre-une-page-de-connexion"></a>

## III. Les attaques contre une page de connexion

Une route de connexion est le seul endroit d'une application où un inconnu présente un secret et obtient un droit. Quatre campagnes différentes y arrivent, et la requête ne les distingue pas : ce qui les sépare est dans la trace qu'elles laissent, donc dans ce qu'on a décidé d'écrire.

### A. Bourrage d'identifiants et force brute

Les deux visent la même route et ne se comptent pas de la même façon. La force brute essaie beaucoup de valeurs sur un compte, ou sur un petit ensemble de comptes. Le bourrage d'identifiants essaie une valeur par compte, avec des couples courriel et mot de passe venus d'un autre service, là où ils ont déjà fuité.

Ce qui les trahit diffère d'autant. La force brute produit une répétition sur la même clé de compte, à cadence régulière, avec des mots de passe proches les uns des autres. Le bourrage produit un essai par compte, un taux de réussite très faible, une grande diversité de comptes et d'adresses d'origine, et une cadence qui ressemble à un import plutôt qu'à une main humaine.

Cette distinction par la cadence vaut ce qu'elle vaut, et il faut le dire avant de bâtir une détection dessus. Une campagne automatisée est régulière, donc repérable ; une campagne lente, étalée sur des semaines avec une adresse différente par essai, ne l'est plus. Ce qu'on peut écrire sans se tromper n'est pas un détecteur de cadence, c'est une trace assez complète pour que la question soit reposable après coup : des horodatages, une clé de comptage reconstituable, et le code de refus réel. Une trace qui ne permet pas de recompter les échecs par compte et par adresse ne permet aucune analyse, ni pendant l'incident ni après.

Le choix qui compte est donc l'axe de comptage, et aucun axe ne ferme tout.

| Axe de comptage | Ce qu'il arrête | Ce qu'il laisse passer | Son effet collatéral |
| --- | --- | --- | --- |
| le compte | l'acharnement sur un compte précis | la pulvérisation, un essai par compte | un tiers peut bloquer le compte d'autrui |
| l'adresse d'origine | une source unique et insistante | la rotation d'adresses | une salle entière partage une adresse publique |
| le couple compte et adresse | le cas le plus courant | la pulvérisation distribuée | un compteur par couple, donc beaucoup de lignes |
| le jeton présenté | l'abus d'une preuve volée | la connexion elle-même, qui n'a pas encore de jeton | ne concerne pas la route de connexion |

Le couple compte et adresse est le compromis le plus fréquent, parce qu'il arrête les deux campagnes les plus banales sans fermer la porte à un utilisateur légitime qui se trompe trois fois. Il se choisit quand même en regardant ce que l'application peut se permettre de refuser : sur une application où toute une salle partage une adresse, un compteur par adresse bloque des gens qui n'ont rien fait.

Le second réglage est la réponse opposée à un compteur dépassé. Un verrouillage définitif transforme une attaque en déni de service contre un compte précis : celui qui veut empêcher quelqu'un d'entrer n'a pas besoin de le pénétrer. Une fenêtre glissante rend la campagne chère sans jamais fermer la porte, et la réponse doit rester identique à celle d'un mot de passe faux, sans quoi elle apprend à l'attaquant que le compte existe.

Ce coût se paie aussi en attention, et c'est la part qu'on oublie de chiffrer. Un utilisateur légitime arrêté par un compteur par adresse ne voit pas un dispositif de sécurité, il voit une application cassée, et sa réaction prévisible est de redemander l'accès par un autre chemin, ou d'appeler le support. Le message rendu reste donc celui d'un refus ordinaire, avec une indication de réessai et sans explication du mécanisme : expliquer le mécanisme, c'est l'enseigner à qui l'éprouve, et le premier à l'éprouver n'est pas toujours un utilisateur légitime.

Le plafond et la longueur de la fenêtre se choisissent de la même façon qu'un coût de hachage : en regardant un usage réel, pas en recopiant une valeur lue quelque part. Le point de départ raisonnable est le nombre d'essais qu'une personne qui se trompe sincèrement peut faire avant d'appeler le support, sur une durée qui couvre une séance de travail. Un plafond de trois essais par minute arrête les maladroits avant les attaquants ; un plafond de mille ne borne rien. La valeur se mesure ensuite sur le journal des premiers jours, en comptant les refus par compte : si des comptes légitimes atteignent le plafond, il est trop bas, et c'est un incident d'exploitation au même titre qu'une attaque. Un plafond qu'on ne relève jamais est un plafond choisi pour ne pas gêner, donc un plafond qui ne borne plus rien.

Reste le troisième réglage, celui du lieu où le compteur vit, et il décide de ce que la limitation vaut. Un compteur en mémoire de processus meurt au redémarrage, ne vaut que pour une instance, et n'expire pas les clés qu'il n'utilise plus. Ces trois limites ne se corrigent pas par du code applicatif : elles demandent un stockage partagé, donc un service de plus, et c'est un arbitrage à écrire dans la documentation du service plutôt qu'à improviser.

### B. Énumération de comptes et rejeu

Une route de connexion rend un verdict binaire. Tout ce qu'elle ajoute à ce verdict, code de statut, texte, en-tête, durée, répond à une question que l'appelant n'a pas à poser : ce courriel a-t-il un compte. L'énumération ne se limite pas à la connexion, et c'est ce qui la rend tenace. Une inscription qui refuse un courriel déjà pris, une réinitialisation qui répond "envoyé" ou "inconnu", un délai qui diffère selon que le compte existe : trois autres routes qui répondent à la même question.

Une quatrième porte échappe complètement à la page de connexion : les routes métier. Une route qui rend 404 pour une ressource inexistante et 403 pour une ressource qui appartient à quelqu'un d'autre distingue les deux cas, et permet donc de savoir lesquelles existent. La règle de la réponse uniforme s'y applique aussi, sans pour autant mentir au client : elle demande de choisir un code unique et de le documenter, plutôt que d'en choisir deux qui racontent l'état de la base.

Le prix de cette uniformité est payé par le support, et il faut le reconnaître au lieu de le taire. Un utilisateur qui se trompe deux fois reçoit la même réponse qu'un compte inconnu et qu'un compte bloqué, et son appel au support ne peut pas s'appuyer sur ce qu'il a lu à l'écran. C'est le journal qui répond à sa place : l'exploitant y retrouve l'heure, l'identifiant présenté et le code interne, et peut dire à cette personne ce qui s'est passé sans que la réponse publique l'ait dit à tout le monde.

Le temps de réponse constant suffit-il ? Non, pour deux raisons qu'il vaut mieux mesurer que croire. Depuis un client, le réseau ajoute un bruit qui dépasse l'écart entre deux calculs d'empreinte, et il faut des séries pour le voir. Et un compteur qui bloque répond sans exécuter de calcul du tout : l'écart réapparaît précisément au moment où l'attaquant en profite, et il annonce en plus que le compte existe. La réponse uniforme doit donc couvrir tous les chemins, y compris le chemin bloqué, et c'est le journal qui garde la raison du refus, pour qui a le droit de la lire.

Le rejeu est l'autre moitié du problème, et il change de forme selon le mécanisme. Dans une API sans session, la preuve est un jeton que le client présente à chaque appel : quiconque l'obtient devient le porteur, sans rien deviner. Ce qui borne le rejeu se décide donc à l'émission, et non à la réception : une durée de vie courte, un identifiant de jeton qui permet de le refuser avant son expiration, un transport chiffré qui empêche de le lire au passage, et un renouvellement distinct de l'accès, qui ne se présente pas à l'API. Un jeton de longue durée transforme la moindre fuite de journal ou de proxy en accès permanent.

La durée de vie est un curseur, pas une valeur absolue, et ses deux extrémités coûtent. Trop courte, elle multiplie les renouvellements, donc les occasions de perdre un jeton de renouvellement, qui est le plus précieux des deux. Trop longue, elle rend la révocation théorique : on ne révoque pas ce qui circule déjà chez un client qu'on ne contrôle pas. La question à poser n'est pas "combien de temps", mais "combien de temps peut-on tolérer qu'un jeton volé fonctionne", et la réponse dépend de ce que le jeton permet de faire.

Avec un état côté serveur, le rejeu prend une autre forme et la parade est ailleurs : l'identifiant de session doit être renouvelé à la connexion, puis détruit à la déconnexion. Un identifiant qui survit à la connexion est un identifiant qu'on a pu donner à quelqu'un d'autre avant qu'il ne se connecte, et cette valeur d'avance est la fixation de session.

| Attaque | Ce qu'elle cherche | Le signal dans la trace | La décision de conception qui la borne |
| --- | --- | --- | --- |
| bourrage d'identifiants | un compte réutilisé ailleurs | un essai par compte, un faible taux de succès | limite par couple compte et adresse, réponse uniforme |
| force brute | un mot de passe deviné | répétition sur un même compte | fenêtre glissante, coût de vérification |
| énumération | la liste des comptes | des réponses ou des durées qui diffèrent | code et texte uniques sur tous les chemins |
| rejeu | l'usage d'une preuve volée | la même preuve employée depuis deux origines | durée courte, identifiant de jeton, chiffrement du transport |

<a id="01-iv-le-point-de-contrôle-dans-fastapi"></a>

## IV. Le point de contrôle dans FastAPI

Trois emplacements permettent de vérifier une identité dans FastAPI, et un seul laisse la vérification visible à l'endroit où elle s'applique. Ce qui se joue n'est pas une préférence de style, c'est le nombre d'endroits où l'oubli reste possible.

![Trois bandes pour un seul point de contrôle : la requête porte le jeton, la dépendance décide, la route ne s'exécute qu'après un nom rendu. Le refus n'a qu'une sortie, l'enveloppe de l'application.](assets/svg/controle-authentification.svg)

Un intergiciel, ou middleware, s'exécute avant le routage : il voit la requête brute, pas la route qui va la traiter ni ses paramètres. Il ne peut donc pas distinguer une route publique d'une route protégée, et la seule façon de le faire est de lui fournir une liste de chemins à exclure, qui se désynchronise du code au premier renommage. Un décorateur maison s'applique à la fonction de route, mais court-circuite l'injection de dépendances : la session de base et les paramètres validés deviennent difficiles à atteindre, et la documentation d'API ne déclare plus le schéma d'authentification.

Une dépendance déclarée par la route reçoit ce que la route reçoit, apparaît dans la documentation générée, et se teste comme une fonction ordinaire. C'est l'emplacement retenu, et voici sa forme minimale, celle du socle.

Ce que la dépendance déclare n'est pas un ornement de documentation. Le schéma d'authentification qu'elle porte indique au client quel en-tête présenter et sous quelle forme, et un client qui ne le sait pas place le jeton dans l'adresse de la requête, où il atterrit dans les journaux d'accès de tous les intergiciels traversés. Une convention écrite dans un fichier de documentation séparé ne produit pas cet effet : elle vieillit, et le client qui l'a lue une fois ne la relit pas.

```python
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

`COMPTES` désigne ici un magasin de trois jetons factices, écrit pour l'exemple ; dans l'application, la même ligne lit la table `compte` par la session de base, et le reste de la fonction ne change pas. `Refus` est l'exception par laquelle le socle rend son enveloppe unique d'erreur, `{code, message}`, le même chemin que les trois codes métier de la réservation.

Le paramètre `auto_error=False` n'est pas un détail. Avec le schéma par défaut, une requête sans en-tête d'autorisation est refusée avant que la dépendance ne s'exécute, et le corps de la réponse ne passe pas par l'exception du socle. La sortie obtenue le montre.

```text
schema par defaut, sans en-tete : 401 {"detail":"Not authenticated"}
```

Le statut est juste, le corps ne l'est pas : une seconde enveloppe apparaît, avec un texte en anglais, et le client qui lit `code` n'y trouve rien. En désactivant l'erreur automatique, c'est la dépendance qui décide, et les trois réponses mesurées tiennent dans une seule enveloppe.

Une troisième voie consisterait à garder l'erreur automatique et à traduire, dans un gestionnaire global, l'exception que la bibliothèque lève. Elle fonctionne, et elle déplace la décision de format vers un endroit qui ne connaît ni la route ni la raison du refus. Elle laisse surtout deux chemins de refus à maintenir pour un seul contrôle : celui de la bibliothèque, et celui de la dépendance. Sur dix lignes, la traduction coûte plus qu'elle ne rapporte.

```text
jeton absent : 401 {"code":"jeton_absent","message":"Jeton absent."}
jeton inconnu: 401 {"code":"jeton_invalide","message":"Jeton invalide."}
jeton de labo: 200 {"demandeur":"Camille"}
```

Ces trois réponses se figent en trois tests, et ce sont eux qui empêchent la dépendance de régresser au prochain changement de bibliothèque. Un contrôle qui accepte le bon jeton et refuse tout le reste est le minimum ; un contrôle dont les refus sortent du format de l'application casse chaque client qui lit le champ `code`.

```python
def test_sans_jeton_refuse_dans_enveloppe(client):
    reponse = client.get("/moi")
    assert reponse.status_code == 401
    assert reponse.json()["code"] == "jeton_absent"


def test_jeton_inconnu_refuse(client):
    reponse = client.get("/moi", headers={"Authorization": f"{SCHEMA} jeton-factice"})
    assert reponse.status_code == 401
    assert reponse.json()["code"] == "jeton_invalide"


def test_jeton_valide_nomme_le_porteur(client):
    reponse = client.get("/moi", headers={"Authorization": f"{SCHEMA} jeton-de-labo-camille"})
    assert reponse.json() == {"demandeur": "Camille"}
```

Ce que la dépendance rend mérite d'être décidé une fois pour toutes. Elle rend ici le nom du porteur, c'est-à-dire le strict nécessaire à une route qui doit savoir qui parle ; une route qui a besoin du compte complet le relit par la session, à partir de ce nom. Rendre l'objet complet paraît plus commode et attache le contrôle à un modèle de données : le jour où la table change de forme, le contrôle change aussi, alors qu'il n'a besoin que d'un identifiant stable. Une frontière étroite entre le contrôle et le domaine se paie d'une lecture de plus et s'économise en modifications risquées.

La dépendance a un défaut connu, et il faut le nommer plutôt que l'espérer : elle est déclarée route par route, donc une route ajoutée sans elle est ouverte. Une dépendance posée au niveau de l'application ferme ce trou : elle couvre toutes les routes de l'application, sans exception de route, et une route publique doit alors vivre dans une sous-application montée à côté, qui n'hérite pas de la garde. C'est un déplacement, pas une case à cocher, et c'est précisément ce qui rend l'oubli visible dans le code.

Cette garde globale porte un piège que le banc du chapitre a mesuré : une exception applicative levée par une dépendance posée au niveau de l'application ne passe pas par le gestionnaire d'exception des routes, et le client reçoit une erreur serveur au lieu du refus attendu.

```text
garde globale, statut reel : 500 'Internal Server Error'
sous-app publique         : 200 {"etat":"ok"}
```

La leçon n'est pas d'écarter la garde globale, c'est de décider par quoi elle refuse. Un refus qui doit devenir une réponse passe par le mécanisme d'erreur de la bibliothèque, ou par un gestionnaire posé au bon niveau ; et le test qui vérifie le statut du refus vaut mieux que la confiance dans le montage.

Un test ferme le troisième trou, celui qu'aucune garde ne voit : une route ajoutée par un collègue dans un autre fichier, ou une sous-application montée sans réflexion. Le test énumère les routes de l'application et vérifie que chacune déclare le contrôle, ou figure dans la liste courte des routes publiques.

```python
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

Sur une application de trois routes dont une seule a été oubliée, la campagne rend un échec qui nomme la route, et il suffit de lire.

```text
routes ouvertes  : ['/salles']
E  AssertionError: routes sans controle : ['/salles']
1 failed in 0.22s
```

Ce filtre a une limite qu'il vaut mieux écrire que découvrir : il ne voit que les routes déclarées à FastAPI. Un montage d'application plus ancienne, une route ajoutée par une autre bibliothèque, un point d'entrée écrit à la main hors de l'application ne figurent pas dans cette liste et ne sont donc pas couverts. Le test attrape l'oubli ordinaire, pas l'exception architecturale.

La liste des routes publiques vieillit comme toute liste écrite à la main, et c'est son défaut prévisible. Une route qui devient publique par décision s'y ajoute en une ligne ; une route supprimée y laisse une entrée morte, qui ne gêne personne et trompe le prochain lecteur. La liste se relit donc à chaque revue de code, et sa taille est elle-même un signal : trois entrées se vérifient d'un oeil, trente ne se vérifient plus, et une liste qu'on ne vérifie plus ne protège plus rien.

Ce que le point de contrôle ne fait pas mérite la même précision. Il établit qui parle ; il ne dit pas ce que le porteur a le droit de faire. Un jeton dont la signature est vérifiée n'accorde aucun droit par lui-même, et une dépendance d'authentification ne connaît pas la ressource visée, donc elle ne peut pas la protéger. La décision d'accès se prend sur la ressource, à chaque appel, et c'est un autre contrôle que celui-ci.

Appliqué aux six routes du socle, l'inventaire se lit vite, et il montre que toutes ne se ressemblent pas. `GET /salles` rend un catalogue de noms et de capacités, sans donnée personnelle : elle peut rester publique. `POST /salles` modifie ce catalogue et appelle une identité avec un droit. `POST /reservations` engage un nom sur une salle. `GET /reservations/{id}` rend ce nom, et `DELETE /reservations/{id}` retire la réservation à quelqu'un. `GET /salles/{id}/reservations` rend une liste de demandeurs, donc des noms. Cinq routes sur six appellent une identité, et deux d'entre elles appellent en plus une décision de droit propre à l'objet visé, que ce chapitre ne tranche pas.

<a id="01-v-journaliser-un-échec-sans-écrire-le-secret"></a>

## V. Journaliser un échec sans écrire le secret

Un échec de connexion produit la seule ligne d'un journal qui doive servir deux fois : à instruire un incident après coup, et à le prévenir pendant qu'il se déroule. Elle doit donc porter assez pour compter, et rien de ce qui permettrait de recommencer.

Quatre champs suffisent à instruire, et à décider d'une limitation. L'instant, l'identifiant présenté, l'adresse d'origine, et un code de refus interne court et stable qui dit la raison. Un identifiant de corrélation, facultatif, relie la ligne à la requête qui l'a produite quand l'application en journalise d'autres traces.

Ce qu'une ligne ne doit jamais porter tient en une liste courte, et chacune de ses entrées a déjà provoqué un incident : le mot de passe reçu, le jeton présenté, l'en-tête d'autorisation complet, le corps de la requête en entier, l'empreinte et son sel. Un journal n'est pas un espace clos : il est copié vers un système d'agrégation, sauvegardé, exporté à un prestataire, et lu par des gens qui n'ont pas accès à la base de données. Écrire un mot de passe dans un journal, c'est le publier à un public qu'on n'a pas choisi.

Le partage se lit champ par champ.

Une fuite fréquente ne vient pas du journal applicatif mais des journaux d'accès du serveur, qui enregistrent l'adresse complète de chaque requête. Un jeton placé dans l'adresse plutôt que dans l'en-tête s'y retrouve en clair, à chaque appel, y compris dans les journaux du proxy et du répartiteur de charge, et personne ne l'a écrit exprès. C'est la raison pratique pour laquelle le schéma d'authentification se déclare dans la dépendance : il rend l'en-tête évident, et l'adresse redevient ce qu'elle doit être, un chemin et des paramètres qui ne portent aucun secret.

| Champ | À écrire | Pourquoi |
| --- | --- | --- |
| instant | oui | compter, mesurer une fenêtre, ordonner une campagne |
| identifiant présenté | oui, en clair, avec une durée | rappeler un utilisateur, recompter les échecs par compte |
| adresse d'origine | oui, avec la même durée | recompter par source, distinguer une campagne distribuée |
| code interne | oui, court et stable | agréger sans expression régulière |
| identifiant de corrélation | oui, si d'autres traces existent | relier la ligne à la requête qui l'a produite |
| mot de passe reçu | jamais | c'est le secret lui-même, et il est souvent réutilisé ailleurs |
| jeton présenté, en-tête d'autorisation | jamais | la valeur vaut un accès, sans rien deviner |
| empreinte et sel | jamais | ils se cassent hors ligne, et la fuite devient définitive |
| corps de la requête en entier | jamais | il contient les trois précédents |
| identifiant ou adresse au-delà de la durée | non | donnée personnelle sans usage passé le délai |

La réponse au client et le journal ne disent pas la même chose, et c'est délibéré. La réponse reste uniforme sur tous les chemins, parce qu'elle est lue par n'importe qui. Le journal distingue le compte inconnu, le mot de passe faux et le compte bloqué, parce qu'il est lu par l'exploitant. Une ligne obtenue sur le banc d'essai du chapitre a cette forme.

```json
{"instant": "2027-01-22T09:14:07+01:00", "niveau": "avertissement", "evenement": "connexion_refusee", "code": "identifiants_invalides", "identifiant": "camille@exemple.test", "origine": "203.0.113.24", "correlation": "9f2c41"}
```

Le code vaut `identifiants_invalides` pour un compte inconnu comme pour un mot de passe faux : la ligne ne permet donc pas de distinguer les deux cas, et c'est voulu, puisque l'exploitant n'a pas besoin de cette distinction pour compter les échecs par compte et par adresse. Quand il en a besoin, le champ s'ajoute à côté, jamais dans la réponse.

La forme compte autant que le contenu. Un objet par ligne, en JSON, s'agrège et se compte ; une phrase concaténée à la main ne se compte pas sans une expression régulière fragile, qui casse au premier message reformulé. Le niveau aussi se choisit : un refus d'identifiants est un avertissement, parce qu'il est fréquent et normal ; une erreur interne sur la route de connexion est une alerte, parce qu'elle peut signaler une base indisponible ou une sonde. Tout mettre au même niveau revient à n'avoir aucun niveau.

L'horodatage mérite une ligne à lui seul, parce qu'il se rate une fois pour toutes. Un instant écrit en heure locale, sans fuseau, est inutilisable dès que deux services ne sont pas dans le même : sur une campagne qui traverse deux fuseaux, la chronologie s'inverse, et l'ordre des essais qu'on croyait lire est faux. L'instant s'écrit donc avec son décalage, ou en temps universel coordonné (UTC, *Coordinated Universal Time*) de bout en bout, et jamais dans les deux formes à la fois dans le même journal.

L'identifiant présenté est une donnée personnelle, et son écriture en clair est un choix à assumer plutôt qu'un défaut à ignorer. Il se défend, parce qu'il faut pouvoir rappeler un utilisateur qui signale un problème. Il s'accompagne alors de trois décisions : une durée de conservation écrite, un accès restreint, et aucune duplication dans trois systèmes qui n'en ont pas besoin. L'adresse d'origine suit la même règle.

Reste ce que le journal ne remplace pas : une alerte. Une trace que personne ne lit ne prévient rien, et un incident découvert trois semaines plus tard l'a été par un utilisateur. Le journal est la matière première ; ce qui en fait un dispositif de sécurité est la question qu'on lui pose régulièrement, écrite quelque part, avec un seuil et un destinataire.

Le contrôle de non-fuite s'écrit comme un test, et il tient en peu de lignes : construire un événement de refus, le sérialiser, puis vérifier qu'aucun des champs de la liste interdite n'apparaît dans le résultat, y compris sous une forme imbriquée. Un tel test ne prouve pas que le journal est utile ; il prouve qu'il ne contient pas ce qu'il ne doit jamais contenir, et c'est le seul de ses défauts qui ne se corrige pas après coup.

> ⚠️ Un journal mal formé est une fuite différée. Une ligne écrite par erreur reste dans les sauvegardes, dans les exports et dans les index, et la corriger dans le code ne la retire d'aucun de ces endroits. Le contrôle qui compte n'est pas la relecture du code, c'est un test qui sérialise une ligne de journal et vérifie qu'aucun des champs interdits n'y figure.

<a id="01-exercices"></a>

## Exercices

### Exercice 1 - Choisir un mécanisme pour trois contextes

Trois applications du même domaine doivent décider comment leurs appelants prouvent leur identité. Le mécanisme se choisit par contexte, pas par habitude.

1. L'API de réservation, appelée par un script et par le client de test, sans navigateur : un utilisateur ouvre une session de travail, puis enchaîne les requêtes.
2. Un service d'export qui interroge l'API toutes les heures pour relever les réservations du lendemain. Aucun humain n'est présent au moment de l'appel.
3. Une interface d'administration ouverte dans un navigateur, à deux personnes, qui peuvent supprimer n'importe quelle réservation, y compris celles des autres.

Le socle expose six routes, sans préfixe : `GET /salles`, `POST /salles`, `POST /reservations`, `GET /reservations/{id}`, `DELETE /reservations/{id}` et `GET /salles/{id}/reservations`. Leurs contrats ne changent pas dans cet exercice ; c'est la façon dont l'appelant prouve son identité qui change.

Mécanismes disponibles, un seul par contexte : mot de passe seul ; mot de passe et jeton signé à durée courte ; session à cookie ; couple identifiant et secret de service ; clé d'API partagée ; mot de passe et second facteur.

1. associez un mécanisme à chaque contexte ;
2. pour chaque choix, nommez la preuve employée et sa famille ;
3. dites lequel des trois contextes justifie un second facteur, et pourquoi les deux autres ne le justifient pas ;
4. nommez le risque que le contexte 2 conserve quel que soit le mécanisme retenu, et la décision qui le réduit ;
5. dites, pour la route `GET /salles/{id}/reservations`, laquelle des trois questions de la section I elle pose, et pourquoi sa protection diffère de celle de `GET /salles`.

<details>
<summary>Corrigé - Exercice 1</summary>

**1. Les trois choix.**

- contexte 1 : mot de passe et jeton signé à durée courte. L'appelant est un humain, mais le client est un script : un cookie de navigateur n'aurait personne pour le conserver, et le jeton se présente dans un en-tête à chaque requête.
- contexte 2 : couple identifiant et secret de service. La preuve est portée par le service lui-même, sans intervention humaine, et elle se révoque sans toucher aux comptes des utilisateurs.
- contexte 3 : mot de passe et second facteur, avec une session à cookie. Deux personnes, un pouvoir de suppression sur les données de tous, et un navigateur qui sait conserver un cookie sans que personne n'ait à le recopier.

**2. Les familles.**

- le mot de passe et le secret de service sont des connaissances, l'une humaine, l'autre rangée dans une configuration ;
- le second facteur du contexte 3 est une possession, un appareil ou une clé ;
- la clé d'API, écartée ici, serait aussi une possession, mais sans porteur humain.

**3. Le second facteur.** Le contexte 3 seul le justifie : le pouvoir accordé porte sur les données de tous, et une preuve volée y donne ce pouvoir entier. Les contextes 1 et 2 n'ont pas d'écran de connexion humain au moment de l'appel ; y imposer un second facteur demanderait un appareil que personne ne porte, et le recours en cas de perte arrêterait le service.

**4. Le risque du contexte 2.** Le secret de service est une preuve unique, partagée et sans porteur : elle ne dit pas qui parle, seulement qu'un service autorisé parle. Deux conséquences en découlent, et aucune ne se corrige par le choix du mécanisme. La première est qu'une copie du secret est indiscernable de l'original, donc que sa fuite vaut un accès complet jusqu'à sa révocation. La seconde est qu'il ne se révoque pas sans arrêter le service, ce qui pousse à le laisser vivre trop longtemps. Ce qui le réduit : une durée de vie courte avec renouvellement autonome, une restriction par route, et un journal qui distingue les appels de ce service de ceux des utilisateurs.

**5. Les deux routes de salle.** `GET /salles` rend un catalogue de noms et de capacités : aucune donnée personnelle, donc elle peut rester publique et ne pose aucune des trois questions. `GET /salles/{id}/reservations` rend des réservations, donc les noms des demandeurs : elle pose la question de l'identification et celle de l'autorisation, et sa protection dépend en plus d'une décision de droit sur l'objet, puisqu'une réservation appartient à quelqu'un. Deux routes du même voisinage, deux régimes.

Une consigne facultative, à traiter si le sujet vient : dites dans quel cas le contexte 1 devrait malgré tout refuser le jeton signé, au profit d'une session à état côté serveur.

</details>

### Exercice 2 - Six lignes de journal, deux fuites

Voici six lignes extraites du journal de connexion d'une application de démonstration, dans leur ordre d'écriture. Les adresses d'origine appartiennent aux plages réservées à la documentation par la RFC 5737, et les comptes sont factices.

```text
1 2027-01-22T09:14:07 connexion_refusee code=identifiants_invalides compte=camille@exemple.test origine=203.0.113.24
2 2027-01-22T09:14:09 connexion_refusee code=identifiants_invalides compte=sacha@exemple.test mot_de_passe=Atelier2027 origine=203.0.113.24
3 2027-01-22T09:14:11 connexion_reussie compte=nour@exemple.test jeton=jeton-de-labo-nour origine=203.0.113.24
4 2027-01-22T09:15:02 connexion_refusee code=identifiants_invalides compte=camille@exemple.test origine=198.51.100.7
5 2027-01-22T09:15:04 connexion_refusee code=compte_bloque compte=camille@exemple.test origine=198.51.100.7 mot_de_passe=Atelier2027!
6 2027-01-22T09:15:06 connexion_refusee code=identifiants_invalides compte=intrus@exemple.test origine=198.51.100.7
```

1. repérez les deux lignes qui écrivent un mot de passe en clair ;
2. repérez la ligne qui écrit un jeton complet, et dites ce qu'elle offre à qui lit le journal ;
3. réécrivez les lignes 2 et 3 dans la forme attendue ;
4. lisez les lignes 1 et 4 ensemble, puis les lignes 4, 5 et 6 : que décrivent-elles, et quelle décision de la section III chacune révèle-t-elle ?
5. la ligne 5 emploie un code différent des autres. Est-ce un défaut ? Justifiez.
6. laquelle des six lignes est acceptable bien qu'imparfaite, et quelle décision lui manque-t-il ?

<details>
<summary>Corrigé - Exercice 2</summary>

**1. Les deux mots de passe.** Les lignes 2 et 5. La ligne 5 aggrave la ligne 2 : le mot de passe de la ligne 2 a été refusé, et la ligne 5 réessaie la même valeur augmentée d'un point d'exclamation. Le journal raconte donc à la fois la valeur d'origine et la variante essayée, ce qui donne à qui le lit deux candidats au lieu d'un.

**2. Le jeton.** La ligne 3. Quiconque lit cette ligne obtient une preuve complète et l'identifiant du compte auquel elle appartient : il la présente telle quelle et devient Nour, sans rien deviner et sans effraction. Un journal part vers des systèmes d'agrégation et des sauvegardes dont la protection est souvent plus faible que celle de la base ; y écrire un jeton, c'est le publier à un public qu'on n'a pas choisi.

**3. Les deux lignes réécrites.**

```text
2027-01-22T09:14:09 connexion_refusee code=identifiants_invalides compte=sacha@exemple.test origine=203.0.113.24
2027-01-22T09:14:11 connexion_reussie compte=nour@exemple.test origine=203.0.113.24
```

Si l'identité d'un jeton précis devient utile au diagnostic, on écrit son identifiant et jamais sa valeur, sous une forme du type `jti=7c1e`. Le reste est inchangé : ni l'en-tête d'autorisation, ni le corps de la requête.

**4. Les deux lectures.**

Les lignes 1 et 4 portent le même compte depuis deux adresses différentes, à une minute d'intervalle. C'est la signature d'une campagne distribuée : le compteur par compte la voit passer sans la comprendre, puisqu'aucun compte n'est sollicité assez souvent pour atteindre sa borne. Un axe par couple compte et adresse la sépare en deux compteurs, chacun encore sous son plafond, et c'est précisément pourquoi le choix de l'axe de comptage se fait avant l'incident.

Les lignes 4, 5 et 6 montrent la même adresse qui revient sur un compte, se fait bloquer, puis essaie un compte différent. Le blocage a fonctionné sur le compte visé et n'a rien arrêté du tout : l'attaquant a changé de cible et poursuivi. C'est le déni de service par verrouillage vu de l'autre côté, et l'argument pour une fenêtre glissante plutôt qu'un verrouillage définitif.

**5. Le code de la ligne 5.** Ce n'est pas un défaut, au contraire. Le code interne au journal dit la raison vraie, `compte_bloque`, et c'est ce qui permet à l'exploitant de voir qu'un compte est attaqué. Ce qui doit rester uniforme est la réponse faite à l'appelant, pas la ligne écrite par le serveur pour lui-même. Le défaut serait l'inverse : un code unique dans le journal, qui efface la raison et rend l'incident illisible.

**6. Ce qui reste acceptable.** Les lignes 1, 4 et 6 sont correctes : aucun secret, une enveloppe claire, un code stable. Elles portent un courriel en clair, ce qui est une donnée personnelle, et c'est ce qui leur manque : une décision de conservation, écrite, avec la durée et les personnes qui y ont accès. Un journal qui garde des identifiants pour toujours grossit comme une base de données sans en avoir la protection.

</details>

---

[Sommaire](Readme.md) · [Chapitre suivant →](02-mots-de-passe.md)
