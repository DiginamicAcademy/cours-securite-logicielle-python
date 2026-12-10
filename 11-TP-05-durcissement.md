[← Chapitre précédent](10-protection-donnees.md) · [Sommaire](Readme.md) · [Chapitre suivant →](A-Glossaire-et-ressources.md)

# TP-05 - Durcir une API de bout en bout

> **Nature :** travail pratique de fin de parcours, rendu final · **Notation :** barème sur 20, partie V · **Départ :** tag `tp-04` · **Arrivée :** tag `tp-05`

## Objectifs

Chaque chapitre de ce module a posé un mécanisme : une empreinte de mot de passe qui ne se relit pas, un jeton qu'on ne croit pas sur parole, une décision d'accès prise côté serveur, une donnée chiffrée dans la base, un secret sorti du dépôt. Aucun ne tient seul, et c'est leur assemblage qui décide si l'API (interface de programmation applicative) de réservation est défendable. Ce TP ne vous demande pas un mécanisme de plus : il vous demande de mener l'application entière à un état où chaque route sait qui parle et ce que l'appelant peut y faire, puis de le prouver pièce par pièce.

À l'issue de ce TP, vous serez capable de :

- reprendre une application déjà corrigée de ses faiblesses et la mener jusqu'à un contrôle d'identité qui vaut pour toutes ses routes, y compris celles qu'on ajoutera après vous ;
- remplacer un secret de signature écrit dans le code par une paire de clés produite sur la machine et jamais versionnée ;
- valider un jeton sur l'algorithme, l'émetteur, l'audience et l'expiration, puis provoquer les trois refus qui le démontrent ;
- décider un accès au niveau du rôle puis de la ressource, et couvrir chaque case d'une matrice de droits par une assertion ;
- chiffrer au repos la donnée personnelle du socle, et nommer pour chaque colonne sa finalité et sa durée de conservation ;
- rendre un dépôt et un rapport de preuves qu'un relecteur juge sans vous avoir vu travailler.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Le contexte](#tp-05-i-le-contexte)
- [II. L'état de départ](#tp-05-ii-létat-de-départ)
- [III. Le travail demandé](#tp-05-iii-le-travail-demandé)
- [IV. Le livrable](#tp-05-iv-le-livrable)
- [V. Le barème et l'auto-évaluation](#tp-05-v-le-barème-et-lauto-évaluation)

<a id="tp-05-i-le-contexte"></a>

## I. Le contexte

Un centre de formation loue ses salles à des groupes extérieurs. Le planning vivait dans un tableur partagé, où deux personnes posaient la même salle sur la même plage horaire sans le voir. L'API de réservation a remplacé ce tableur, et le travail mené sur les vulnérabilités l'a rendue plus difficile à malmener : elle refuse une entrée mal formée, elle ne rend plus la réservation d'un autre compte quand on lui en présente l'identifiant, elle borne ce qu'elle rend. Ses six routes répondent aux codes de son contrat, et ses tests passent.

Et pourtant l'application n'est toujours pas défendable. Elle accepte n'importe quelle chaîne dans le champ qui désigne le demandeur : le contrôle de propriété compare donc une valeur que l'appelant a écrite lui-même. Deux rôles existent dans les données et aucun ne décide d'un accès. Aucune route ne déclare la dépendance d'identité par obligation, si bien qu'une route ajoutée demain sera ouverte par défaut, sans que rien ne le signale. Un seul secret signe et vérifie les jetons, et il vit dans le code de départ. Le jeton ne porte ni expiration courte ni identifiant, donc rien ne le révoque. Les numéros de téléphone dorment en clair dans le fichier de la base, et le champ qui les porte n'a même pas de route qui le lise.

Ce sont ces constats, et non des faiblesses inédites, qui font l'objet de ce TP. Il ne rediagnostique pas : il conçoit. La question qu'il pose n'est plus "cette requête passe-t-elle alors qu'elle ne devrait pas", c'est "qu'est-ce qui, dans l'application, décide qui parle, de quoi, et pour combien de temps".

### A. Les trois tables, et ce qu'elles portent

Table `salle` :

| Colonne | Type | Contrainte |
| --- | --- | --- |
| `id` | entier | clé primaire, attribuée par la base |
| `nom` | texte | obligatoire, de 1 à 60 caractères |
| `capacite` | entier | obligatoire, de 1 à 500 |

Table `compte` :

| Colonne | Type | Contrainte |
| --- | --- | --- |
| `id` | entier | clé primaire, attribuée par la base |
| `courriel` | texte | obligatoire, unique, de 3 à 120 caractères |
| `empreinte` | texte | obligatoire, l'empreinte du mot de passe, jamais le mot de passe |
| `role` | texte | obligatoire, `membre` ou `administrateur` |

Table `reservation` :

| Colonne | Type | Contrainte |
| --- | --- | --- |
| `id` | entier | clé primaire, attribuée par la base |
| `salle_id` | entier | clé étrangère vers `salle.id`, obligatoire |
| `debut` | horodatage | obligatoire, avec son décalage horaire |
| `fin` | horodatage | obligatoire, strictement postérieure à `debut` |
| `demandeur` | texte | obligatoire, l'identité du compte propriétaire de la réservation |
| `effectif` | entier | obligatoire, supérieur ou égal à 1 |
| `telephone_chiffre` | binaire | facultatif, le numéro à joindre rangé chiffré ; le corps de requête porte `telephone`, la colonne ne porte jamais le clair |

Une salle porte plusieurs réservations, un compte porte plusieurs réservations : deux relations un-à-plusieurs. Deux tables portent le métier, `salle` et `reservation` ; la troisième ne porte que l'identité de qui parle, et elle est déjà là au départ. Une réservation de la même salle ne chevauche pas une autre, et le service refuse ce cas avec le code `salle_indisponible`.

### B. Le contrat des six routes, et les codes qui le portent

| Méthode | Route | Ce qu'elle fait | Succès | Refus |
| --- | --- | --- | --- | --- |
| `GET` | `/salles` | liste les salles | 200 | 401 |
| `POST` | `/salles` | crée une salle | 201 | 401, 403, 422 |
| `POST` | `/reservations` | réserve une plage dans une salle | 201 | 401, 404, 409, 422 |
| `GET` | `/reservations/{id}` | lit une réservation | 200 | 401, 404 |
| `DELETE` | `/reservations/{id}` | annule une réservation | 204 | 401, 404, 409 |
| `GET` | `/salles/{id}/reservations` | liste les réservations d'une salle | 200 | 401, 404 |

Aucune route n'est préfixée, et ce détail compte : le contrat des modules précédents ne bouge pas d'un chemin. La connexion est `POST /connexion` : elle rend un jeton et sa durée de validité, et c'est la seule route qui ne demande pas de jeton. Deux routes s'ajoutent, et deux seulement, parce que les droits d'une personne sur ses propres données n'avaient aucune route où s'exercer : `GET /moi/donnees` et `DELETE /moi`.

| Situation | Statut | Code |
| --- | --- | --- |
| Le jeton est absent, illisible, expiré ou mal signé | 401 | `acces_refuse` |
| Le couple présenté à la connexion ne correspond à aucun compte | 401 | `identifiants_invalides` |
| Le rôle ne couvre pas la fonction appelée | 403 | `acces_refuse` |
| La ressource n'existe pas, ou elle appartient à un autre compte | 404 | `introuvable` |
| La plage chevauche une réservation de la même salle | 409 | `salle_indisponible` |
| L'effectif dépasse la capacité de la salle | 409 | `capacite_depassee` |
| L'annulation vise une réservation déjà commencée | 409 | `annulation_tardive` |
| Le compte détient déjà cinq réservations actives | 409 | `quota_atteint` |
| Le corps de la requête est mal formé | 422 | `validation` |

Les refus métier partagent l'enveloppe unique du socle, deux clés `code` et `message`, plus `details` pour la validation. `acces_refuse` porte les deux refus d'identité, et le statut les sépare : `401` dit que l'appelant n'est pas identifié, `403` dit qu'il l'est et n'a pas le droit. Confondre les deux rend le diagnostic impossible côté client, parce que le premier refus invite à s'authentifier et le second n'invite à rien.

Une réservation est active tant que sa fin n'est pas atteinte : une annulation rend donc une place dans le quota, et le test de la sixième réservation doit vérifier ce retour autant que le refus.

### C. Ce que le durcissement change, et ce que ce TP ne demande pas

Le contrat des six routes ne bouge pas d'un chemin, mais il bouge sur deux points, et les deux se justifient.

Le premier est que `demandeur` quitte le corps de `POST /reservations`. Un appelant qui se nomme lui-même n'est pas authentifié : il se déclare. Le serveur écrit donc cette colonne avec l'identité que porte le jeton, et le champ disparaît du schéma d'entrée. C'est ce changement qui rend le contrôle de propriété possible, puisque c'est la même valeur qui décide et qui s'affiche.

Le second est que `telephone` reçoit enfin une route qui le lit. Un champ que rien ne rend est un champ conservé au cas où : il faut le purger, l'exporter, le corriger et l'effacer sans que rien ne l'ait justifié. Ce TP lui donne la finalité qui lui manquait, celle de joindre la personne qui a réservé, et il le limite à trois lecteurs.

Ce que ce TP ne demande pas : aucune ressource nouvelle, aucune pagination, aucun filtre, aucun fournisseur d'identité déployé, aucun chiffrement des échanges puisque le serveur écoute en local, aucune migration outillée du schéma.

<a id="tp-05-ii-létat-de-départ"></a>

## II. L'état de départ

Vous partez du tag `tp-04`, c'est-à-dire de l'application telle qu'elle est sortie du travail sur les vulnérabilités. Ce socle fonctionne, et il vaut la peine de savoir exactement ce qu'il garantit avant de lui ajouter quoi que ce soit : un mécanisme qu'on remplace sans savoir ce qu'il tenait se remplace à l'aveugle.

### A. Ce que le socle garantit, et ce qu'il ne garantit pas

| Ce que le mécanisme garantit | Ce qu'il ne garantit pas encore |
| --- | --- |
| le mot de passe est empreint par une bibliothèque éprouvée, jamais rangé en clair | un seul secret signe et vérifie, et il vit dans le code de départ |
| la réponse de connexion ne distingue plus un compte inconnu d'un mot de passe faux | le jeton ne porte ni expiration courte ni identifiant, donc rien ne le révoque |
| les tentatives de connexion sont bornées, dans une fenêtre glissante | le compteur vit dans la mémoire du processus, et meurt au redémarrage |
| le jeton est vérifié avec un algorithme imposé et une liste de champs exigés | `demandeur` reste une chaîne libre, que l'appelant écrit lui-même |
| les six routes du socle et leurs contrats n'ont pas changé | deux rôles existent dans les données, et aucun ne décide d'un accès |

Une sixième propriété manque, et elle n'a pas de contrepartie dans la colonne de gauche : aucune route ne déclare la dépendance d'identité par obligation, si bien qu'une route ajoutée sans elle est ouverte et que rien dans le code ne le signale.

La colonne de droite n'est pas une liste de défauts à corriger un par un. Chaque ligne appelle une décision de conception, et c'est cette décision que le rendu doit montrer : un jeton sans expiration rend la révocation impossible, un demandeur libre prive le contrôle de propriété de son support, deux rôles que rien ne consulte ne sont qu'une colonne de plus.

### B. Trois constats à faire avant d'écrire une ligne

Trois vérifications, sur votre propre dépôt, avant tout travail. Elles ne demandent aucune modification, et chacune décide de l'ordre de vos gestes. Si l'une d'elles montre que votre socle fait déjà ce qui est demandé, le travail devient la preuve à produire, pas la réécriture.

1. **Le décodage du jeton impose-t-il l'algorithme, l'émetteur et l'audience ?** Ouvrez la fonction de décodage. Si l'algorithme vient d'une valeur lue dans le jeton, ou si `issuer` et `audience` ne sont pas passés, c'est le premier travail de la partie III.B, avant tout le reste.
2. **Qu'est-ce qui relie une réservation à son auteur ?** Regardez qui écrit la colonne `demandeur` : le corps de la requête, ou le serveur. Si c'est le corps, le contrôle de propriété de la partie III.C n'a rien sur quoi s'appuyer, et la colonne changera de source.
3. **D'où vient le secret de signature, et où vit-il ?** Si la valeur est une constante du module, ou si un fichier `.env` est versionné, le socle porte un secret que tout lecteur du dépôt peut lire. Commencez par `git ls-files` et regardez ce qui y figure, `.env` et dossier de clés compris.

### C. Le jeu de données de travail

| `nom` | `capacite` |
| --- | --- |
| Atelier | 8 |
| Amphithéâtre | 60 |

| `courriel` | `role` |
| --- | --- |
| camille@exemple.test | membre |
| sacha@exemple.test | membre |
| administrateur@exemple.test | administrateur |

| `salle_id` | `debut` | `fin` | `effectif` | propriétaire |
| --- | --- | --- | --- | --- |
| 1 | `2027-01-11T09:00:00+01:00` | `2027-01-11T11:00:00+01:00` | 6 | camille |
| 1 | `2027-01-11T14:00:00+01:00` | `2027-01-11T17:00:00+01:00` | 8 | sacha |
| 2 | `2027-01-12T09:00:00+01:00` | `2027-01-12T12:00:00+01:00` | 40 | camille |

Les mots de passe du jeu sont les vôtres, choisis à la création des comptes. Ils ne s'écrivent ni dans le dépôt, ni dans le rapport de preuves, et le jeu n'est pas à livrer : votre README montre vos propres appels.

Ce jeu porte ce qu'il faut pour éprouver la matrice de droits : deux membres et un administrateur, et une réservation qui appartient à quelqu'un d'autre que l'appelant. Il porte aussi de quoi atteindre le quota de cinq réservations actives, et de quoi vérifier qu'une annulation rend une place.

<a id="tp-05-iii-le-travail-demandé"></a>

## III. Le travail demandé

Six morceaux, dans cet ordre. Le premier et le dernier ne sont pas des chapitres de plus : ils encadrent le travail, l'un en réglant la vérification d'identité, l'autre en s'assurant que rien de ce qui tenait n'a été emporté par le changement.

### A. Les mots de passe

Le socle empreint déjà les mots de passe, et ce n'est pas ce qui manque. Ce qui manque est ce qui rend l'empreinte tenable dans le temps, et qui se mesure.

Le coût du hachage est une valeur de la configuration, pas un nombre écrit dans le module : il se règle en fonction du matériel, il se relève quand le matériel progresse, et il doit pouvoir changer sans qu'on réécrive une fonction. Mesurez-le sur votre machine, et gardez la mesure : une durée de vérification trop courte se constate, une durée supposée ne se constate pas. Une durée trop longue est un défaut du même ordre, dans l'autre sens : chaque connexion légitime paie le coût, et une poignée de requêtes suffit alors à saturer le serveur.

Une seule fonction hachage, une seule fonction vérification, appelées partout. Aucune comparaison entre deux empreintes ne sert à authentifier : la comparaison qui décide est celle que la bibliothèque fait, à temps constant, contre l'empreinte du compte.

Le cas du compte inconnu mérite le détour. Si la route rend une réponse sans rien calculer, elle répond plus vite, et le temps de réponse dit à qui essaie quels comptes existent, même quand le corps de la réponse ne dit rien. La connexion compare donc contre une empreinte factice quand le compte est inconnu, pour que la durée ne distingue pas les deux cas. La politique de mot de passe, elle, tient en quatre lignes : une longueur minimale, un refus des mots de passe les plus compromis, aucune règle de composition, aucune rotation imposée.

Aucun mot de passe ne sort : ni dans une réponse, ni dans un journal, ni dans un message d'erreur, ni dans une ligne de trace laissée par une bibliothèque. Le schéma de sortie du compte ne déclare pas la colonne, et c'est ce qui garantit la retenue plutôt qu'une relecture attentive.

### B. Le jeton, et la session qu'on n'a pas retenue

L'application porte ses jetons en porteur : le client présente un en-tête `Authorization` et le serveur le vérifie. C'est le mécanisme retenu ici, et il se justifie par trois propriétés de l'application : elle n'a pas de client navigateur, son contrat est du JSON (JavaScript Object Notation) et rien d'autre, et son état de session n'a aucun besoin de survivre à côté d'une base qui le porte déjà. Une session à cookie demanderait un stockage partagé pour tenir sur deux instances, et rouvrirait la question du CSRF (Cross-Site Request Forgery, la requête forgée depuis un autre site), que rien dans cette application ne demande de traiter.

Le renoncement a un prix, et il s'écrit. Un jeton porteur volé reste valable jusqu'à son expiration, sans qu'aucune route ne puisse le retirer. Cette phrase appartient au registre de durcissement, avec la durée retenue et ce qu'il faudrait pour révoquer : un identifiant de jeton rangé dans une liste de révocation, ou un compteur de version par compte, comparé à chaque appel. Le choix se défend, à condition d'être écrit. Et le jour où un client navigateur apparaîtrait, une session à cookie `HttpOnly` et `SameSite` serait le bon mécanisme, ce que la même ligne dit aussi.

Le reste du travail est mécanique, et il se vérifie refus par refus.

La paire de clés est produite par un script que vous exécutez, l'algorithme de signature est `RS256`, la clé privée ne sert qu'à signer et ne quitte pas le dossier des clés, la clé publique sert à vérifier, et ce dossier est exclu par `.gitignore`. Une clé versionnée est une clé perdue : elle vaut exactement ce que vaut un mot de passe en clair en base.

Le décodage impose quatre choses, et chacune a son refus. L'algorithme vient d'une constante du module et jamais d'une valeur lue dans le jeton, sans quoi un jeton qui déclare `none` ou un algorithme symétrique passerait. L'émetteur et l'audience sont passés au décodage, sans quoi un jeton émis pour un autre service vaut ici. La présence de `exp`, `iat`, `aud`, `iss` et `sub` est exigée, sans quoi un jeton sans date de fin est un jeton éternel. Et trois refus se provoquent : un jeton signé d'une autre clé, un jeton expiré, un jeton destiné à une autre audience. Chacun donne un test, et le test nomme l'exception que la bibliothèque lève, parce que c'est elle qui distingue le motif.

Le contenu du jeton se limite à ce qui décide : l'identifiant du compte, l'émetteur, l'audience, les dates, l'identifiant du jeton. Ni courriel, ni nom, ni rôle. Le rôle se lit dans la base à chaque requête, ce qui a une conséquence utile : un rôle retiré prend effet au prochain appel, et non à l'expiration du jeton.

La durée de vie est courte, et sa valeur vient de la configuration. Rien n'oblige à écrire une route de rafraîchissement ; si vous en écrivez une, elle est hors barème et se juge à la même aune : un jeton de rafraîchissement a sa propre durée, sa propre audience et sa propre rotation.

### C. L'autorisation, le rôle puis la ressource

La décision d'accès se prend côté serveur, à un seul endroit, et elle refuse par défaut. Une dépendance prend les noms de rôles autorisés et rend le porteur courant ; appelée sans argument, elle n'autorise personne, ce qui fait qu'une route gardée par erreur se ferme au lieu de s'ouvrir. Chaque route protégée la déclare, et une route qui oublie de la déclarer est ouverte sans que rien ne le signale : c'est précisément ce que le test de matrice doit faire échouer.

| Route | sans jeton | membre, sa ressource | membre, celle d'un autre | administrateur |
| --- | --- | --- | --- | --- |
| `GET /salles` | 401 | 200 | 200 | 200 |
| `POST /salles` | 401 | 403 | 403 | 201 |
| `POST /reservations` | 401 | 201 | - | 201 |
| `GET /reservations/{id}` | 401 | 200 | 404 | 200 |
| `DELETE /reservations/{id}` | 401 | 204 | 404 | 204 |
| `GET /salles/{id}/reservations` | 401 | 200, ses lignes | 200, ses lignes | 200, toutes |
| `GET /moi/donnees` | 401 | 200 | - | 200 |
| `DELETE /moi` | 401 | 200 | - | 200 |

Chaque case porte un code et non un oui ou un non : un oui ne se teste pas, un `403` et un `404` se testent, se comparent et se cherchent dans un journal. Une case sans objet porte un tiret, et le test ne l'écrit pas.

Deux règles accompagnent le tableau.

La première est que le filtrage se fait dans la requête. Charger une réservation puis comparer son propriétaire en mémoire fonctionne, et c'est le motif exact que le travail sur les vulnérabilités a corrigé : la ligne d'autrui est lue, puis écartée, et toute erreur de branche la rend. La condition de propriété appartient donc à la requête, et la ligne d'un autre compte n'est jamais chargée.

La seconde est que le choix du code sur la ressource d'autrui s'écrit. `404` est retenu ici, parce qu'un `403` confirme l'existence de la réservation et permet de la compter. Un `403` se défend aussi, et un rendu qui le choisit en le documentant dans le registre est accepté : le barème ne note pas une convention, il note une décision écrite et tenue partout.

Trois choses, enfin, ne viennent jamais du client : son identité, son rôle, et le propriétaire d'une réservation. Le corps de `POST /reservations` ne porte plus `demandeur`, et la colonne se remplit avec l'identité du porteur. Un corps qui porte encore le champ est accepté puis ignoré, ou refusé en `422` selon ce que votre modèle d'entrée déclare : le choix se documente, l'important est que la valeur du client ne décide de rien.

### D. Les données sensibles

Trois gestes, qui se tiennent : chiffrer ce qui est personnel, sortir les secrets du dépôt, et décider combien de temps l'application garde.

**Chiffrer au repos le numéro de téléphone.** C'est la seule donnée du socle qui demande la confidentialité en base et que rien n'a besoin de comparer : une copie du fichier de la base ne doit pas livrer les numéros. La colonne s'appelle `telephone_chiffre`, le corps de requête porte `telephone`, et le clair ne descend jamais en base. Le chiffrement est authentifié, `AES-GCM` (AES pour Advanced Encryption Standard, GCM pour Galois/Counter Mode) avec une clé de 256 bits et un nonce de 12 octets tiré à chaque écriture. L'enveloppe rangée en colonne porte un octet de version, le nonce, puis le chiffré : la version est ce qui rend une rotation possible sans relire toute la base. Deux écritures du même numéro donnent deux enveloppes différentes, et c'est voulu : une copie de la base ne révèle pas que deux réservations portent le même numéro. Une clé erronée ou un octet altéré fait échouer la lecture, et c'est la propriété qu'on attend d'un mode authentifié.

Le numéro se lit par deux routes et aucune autre : `GET /reservations/{id}`, pour son propriétaire et pour un administrateur, et `GET /moi/donnees`, pour la personne elle-même. Aucune route de liste ne le rend, parce qu'une liste est une lecture en masse. Et le numéro ne se recopie dans aucun journal, aucun message d'erreur, aucune trace de débogage : un chiffrement de colonne ne sert à rien si la même valeur traverse une trace en clair.

**Sortir les secrets du dépôt.** Les réglages passent par une classe de configuration qui lit l'environnement, porte les secrets dans un type qui refuse de s'afficher, et refuse un nom de variable inconnu plutôt que de l'ignorer. La validation se fait au démarrage : si la clé de signature ou la clé de chiffrement manque, ou si sa longueur est insuffisante, l'application ne démarre pas et le message nomme la variable absente. Un fichier `.env.example` documente les noms et ne porte aucune valeur qui fonctionne ; copié en `.env`, il ne suffit pas à démarrer. `.env` et le dossier des clés sont dans `.gitignore`, et le `.gitignore` est commité avant eux.

Si un secret a déjà été commité, le retirer ne répare rien : l'historique le garde, et tout clone le contient. Le secret se considère comme compromis, il se remplace, et le rapport dit ce que le retrait ne répare pas.

**Minimiser, dater, effacer.** La fiche de protection des données de la partie IV.C nomme chaque colonne du modèle, sa finalité, sa durée, qui la lit, à qui elle est transmise et ce qui la supprime. Une colonne sans finalité écrite se retire, et une durée sans requête qui l'applique est une intention.

Deux routes servent les droits d'une personne : `GET /moi/donnees` rend toutes ses données, et `DELETE /moi` efface. La route d'effacement lit l'identité du jeton, jamais un paramètre, et elle rend un corps qui dit ce qui a été effacé et ce qui subsiste hors de portée, sauvegardes et journaux sans identité compris : une route d'effacement qui rend `204` sans rien dire laisse croire que tout a disparu.

La conservation des réservations est de 730 jours après leur fin, et cette durée n'est pas décorative : une commande de purge la supprime, et sa sortie est une preuve. Un compte effacé l'est immédiatement, avec ses réservations, et le journal garde le geste sans la donnée.

### E. La lecture d'un jeu d'identité

Ce morceau est demandé et n'est pas noté : il porte sur la délégation d'identité, qu'aucune ligne du barème ne mesure, mais dont le registre a besoin pour dire ce que l'application ne fait pas.

Dans cette partie, OAuth2 (protocole de délégation d'autorisation) et OIDC (OpenID Connect, la couche d'identité posée dessus) se lisent, et aucun fournisseur ne se déploie. Le travail est le suivant : produisez localement un jeu de trois jetons, un jeton d'accès, un jeton d'identité et un jeton de rafraîchissement, signés par une paire de clés de laboratoire ; validez le jeton d'identité sur sa signature, son émetteur, son audience et son expiration ; classez les trois par ce qu'ils prouvent et par qui les consomme ; et écrivez dans le registre la ligne qui dit que l'application authentifie localement, qu'aucune fédération n'est en place, et que si un fournisseur arrivait, ce serait le `sub` qui relierait le compte local au compte distant, jamais le courriel.

### F. La non-régression

Rien de ce qui tenait ne doit être parti.

La suite de tests des modules précédents continue de passer, et elle est mise à jour en un seul endroit : les tests qui postaient `demandeur` ne le postent plus, puisque le contrat a changé sur ce point. Le rapport nomme les tests modifiés et la raison, parce qu'un test modifié sans explication ressemble à un test désarmé.

Les tests de sécurité vivent dans un dossier à part, un fichier par mécanisme. Chacun doit passer au rouge quand le mécanisme est retiré : c'est la seule preuve qu'un test garde quelque chose, et c'est ce que la relecture vérifie en retirant un contrôle au hasard. Sur le mot de passe, on retire la vérification et la connexion accepte n'importe quoi ; sur le jeton, on retire l'audience et le jeton destiné ailleurs passe ; sur l'autorisation, on retire la dépendance et la route s'ouvre.

Le journal structuré du socle reste, et gagne deux choses : un événement de sécurité pour chaque refus, avec un motif pris dans une liste fermée, et l'identifiant de corrélation qui relie les lignes d'un même appel. Aucun champ du journal ne porte un mot de passe, un jeton, un courriel, un nom ni un numéro.

Le pipeline du socle rejoue le style, les types et les tests, et il reste vert. Aucun nouveau fichier de workflow n'est demandé.

<a id="tp-05-iv-le-livrable"></a>

## IV. Le livrable

Le rendu est votre dépôt, mené du tag `tp-04` au tag `tp-05` : mêmes chemins de routes, un contrat qui ne bouge que là où la partie I.C l'annonce, une application défendable et la preuve de ce qu'elle protège.

### A. Le dépôt

```text
mon-tp-api/
├── app/
│   ├── conf/
│   │   └── reglages.py
│   ├── db/
│   ├── models/
│   ├── routers/
│   │   ├── comptes.py
│   │   ├── reservations.py
│   │   └── salles.py
│   ├── securite/
│   │   ├── chiffrement.py
│   │   ├── jetons.py
│   │   └── mots_de_passe.py
│   └── main.py
├── cles/                 (exclu par .gitignore, jamais versionné)
├── preuves/
│   ├── fiche-protection-donnees.md
│   ├── journal.jsonl
│   └── rapport-de-preuves.md
├── scripts/
│   └── generer-cles.py
├── tests/
│   ├── securite/
│   └── test_reservations.py
├── .env.example
├── .gitignore
├── NOTE-DE-SYNTHESE.md
├── README.md
├── pyproject.toml
├── requirements.txt
└── requirements-dev.txt
```

L'organisation interne de `app/` reste la vôtre. Ce que le rendu exige tient en cinq gestes qui doivent fonctionner depuis la racine d'un clone neuf, dans cet ordre : `pip install -r requirements-dev.txt`, `python scripts/generer-cles.py`, `python -m app.db.init`, `uvicorn app.main:app`, puis `python -m pytest`. Le README les donne dans l'ordre, avec l'adresse de la documentation automatique et l'emplacement du fichier de base.

### B. Le rapport de preuves, et le registre de durcissement

`preuves/rapport-de-preuves.md` porte, dans cet ordre, et rien d'autre : la sortie des trois constats de la partie II.B telle qu'elle était avant votre travail, le registre de durcissement, les traces, et la liste des tests modifiés avec leur raison. Pas de journal de vos essais : un rapport se relit, il ne se déroule pas.

Le registre est l'objet central du rendu. Six colonnes, dont un numéro de ligne qui sert à citer une ligne depuis la note de synthèse ou depuis un commentaire de test, une ligne par faiblesse traitée, et aucune ligne sans preuve.

| # | Faiblesse constatée | Mécanisme retenu | Où dans le code | Comment on le vérifie | Limite connue |
| --- | --- | --- | --- | --- | --- |
| | | | | | |

Ce que chaque colonne porte :

- **le numéro de ligne**, celui qui se cite ailleurs dans le rendu ;
- **la faiblesse constatée**, telle qu'elle était, en une phrase qui nomme ce qui était possible et ne le sera plus ;
- **le mécanisme retenu**, en une phrase, et le nom du mécanisme quand il y en avait plusieurs (jeton plutôt que session, `404` plutôt que `403`) ;
- **où dans le code**, un fichier et une fonction, jamais un dossier ;
- **comment on le vérifie**, la pièce : un identifiant de test, une commande et sa sortie, une requête et sa réponse, un extrait de configuration, une ligne de journal ;
- **la limite connue**, ce que le mécanisme ne couvre pas, et il y a toujours quelque chose.

Trois règles rendent le registre utilisable plutôt que décoratif. Une ligne dont la colonne 5 est vide ne vaut pas une demi-preuve : c'est une absence, et elle ne crédite aucun point. Une preuve se recopie telle qu'elle est sortie : une sortie attendue écrite à la main n'est pas une preuve, et un rapport qui en contient une se lit comme un rapport faux, même quand le code est juste. Une preuve ne contient ni mot de passe, ni jeton, ni secret, ni donnée personnelle : une telle pièce est retirée du rapport, et la ligne qu'elle portait n'est pas créditée.

Le registre compte au moins une ligne par mécanisme de la partie III, et il porte une ligne que les autres rendus oublient : celle du mécanisme d'identité que vous n'avez pas retenu, avec la raison du choix et le cas où l'autre mécanisme serait meilleur.

### C. Le schéma de protection des données

`preuves/fiche-protection-donnees.md` porte deux tableaux.

Le premier décrit ce que l'application fait de chaque donnée. Une ligne par colonne du modèle, six colonnes de fiche.

| Donnée | Finalité | Durée | Qui la lit | Transmise à | Ce qui la supprime |
| --- | --- | --- | --- | --- | --- |

Le second inventorie les clés et dit, pour chacune, ce qu'elle protège, où elle vit, comment elle tourne et ce qui se perd si elle disparaît. La clé de chiffrement porte une version, et l'enveloppe rangée en base porte le numéro de cette version : c'est ce qui permet de changer de clé sans perdre les données déjà écrites.

Trois contrôles se rejouent sur cette fiche, et chacun la relie au code. Chaque colonne du modèle y figure, et chaque ligne de la fiche correspond à une colonne. Chaque durée a une requête ou une commande qui l'applique. Chaque mention de chiffrement ou de masquage a un chiffreur ou un filtre dans le code, et un test qui échoue sans lui. Une mention sans code est une croyance, et une croyance ne survit pas à la première relecture qui ouvre le fichier.

### D. La note de synthèse

`NOTE-DE-SYNTHESE.md`, une page, quatre paragraphes, et rien de plus.

Le premier dit ce que le dépôt fait maintenant, en trois lignes, pour quelqu'un qui ne l'a pas vu grandir. Le deuxième dit ce qui est protégé et ce qui reste ouvert, avec la raison de chaque ouverture : c'est le paragraphe qui rend le rendu honnête, et celui qu'on lit en premier. Le troisième argumente un choix, le plus discutable de votre travail, et le confronte à l'alternative que vous avez écartée. Le quatrième dit ce que vous feriez ensuite, et ce que vous avez laissé en l'état.

Une note qui ne nomme aucune limite de son propre rendu ne peut pas créditer le recul critique, quelle que soit sa qualité rédactionnelle.

### E. Le contrat du rendu, en cases à cocher

**Démarrage et contrat.**

- [ ] Les cinq gestes de la partie IV.A s'exécutent dans l'ordre depuis un clone neuf, et `/docs` liste les routes avec leur schéma de sécurité.
- [ ] L'application refuse de démarrer quand la clé de signature ou la clé de chiffrement manque, et le message nomme la variable absente.
- [ ] Les six routes du socle gardent leur chemin et leurs codes de succès, et leurs refus portent l'enveloppe et les codes du tableau de la partie I.B.
- [ ] `demandeur` ne figure plus dans le corps de `POST /reservations`, et la colonne est écrite par le serveur avec l'identité du porteur.

**Mots de passe.**

- [ ] La colonne du mot de passe ne contient que des empreintes `$2b$`, et deux comptes au même mot de passe portent deux empreintes différentes.
- [ ] Le coût du hachage est une valeur de la configuration, et sa mesure est dans le rapport.
- [ ] Un compte inconnu et un mot de passe faux rendent le même corps et une durée comparable, et un test le vérifie.
- [ ] Aucun mot de passe ne figure dans une réponse, un journal ou un message d'erreur.

**Jetons.**

- [ ] La paire de clés est produite par le script du dépôt, `git ls-files` ne la liste pas, et `.gitignore` exclut le dossier.
- [ ] Le décodage impose la constante d'algorithme, l'émetteur, l'audience, et la présence de `exp`, `iat`, `aud`, `iss` et `sub`.
- [ ] Un jeton signé d'une autre clé, un jeton expiré et un jeton destiné à une autre audience rendent `401` `acces_refuse`, chacun par un test nommé.
- [ ] Le jeton ne porte ni courriel, ni nom, ni rôle, et le rôle se lit en base à chaque requête.

**Autorisation.**

- [ ] Chaque route protégée déclare la dépendance d'identité, et une route ajoutée sans elle fait échouer le test de matrice.
- [ ] Chaque case du tableau de la partie III.C, tirets exclus, est couverte par une assertion dont l'identifiant nomme la case.
- [ ] La réservation d'un autre compte rend `404` `introuvable`, et le choix du code est écrit dans le registre.
- [ ] Le filtrage se fait dans la requête, et aucune route ne charge une ligne d'autrui pour la refuser après coup.

**Données et secrets.**

- [ ] La colonne du téléphone ne contient pas le numéro en clair, et une clé erronée fait échouer la lecture.
- [ ] Aucune route de liste ne rend le téléphone, et trois lecteurs seulement le reçoivent.
- [ ] `.env.example` porte les noms et des valeurs vides, et copié en `.env` il ne permet pas de démarrer.
- [ ] Aucun secret ne figure dans le dépôt ni dans l'historique, et `git ls-files` ne liste ni `.env`, ni clé.
- [ ] `GET /moi/donnees` rend les données du seul appelant, `DELETE /moi` efface et dit ce qui subsiste, et la purge applique la durée de la fiche.

**Observabilité, registre, note.**

- [ ] Une recherche sur une trace réelle ne trouve ni mot de passe, ni jeton, ni courriel, ni nom, ni numéro.
- [ ] Un refus laisse une ligne qui porte l'acteur, le motif et l'identifiant de corrélation.
- [ ] Le registre porte une ligne par mécanisme, six colonnes remplies, aucune preuve manquante, et la ligne du mécanisme non retenu.
- [ ] La note de synthèse tient sur une page, argumente un choix et nomme une limite.

### F. Le tag et le dépôt du rendu

Le tag `tp-05` se pose sur le dernier commit, et sur lui seul : c'est l'état qu'un relecteur clone, et un tag posé au milieu du travail ferait partir la suite d'un état qui n'a jamais tourné.

```bash
git tag -a tp-05 -m "Durcissement de l'API de réservation"
git push origin main --tags
```

Le rendu est le lien du dépôt, à l'état de ce tag. Un dépôt qui ne se clone pas, ou qui ne démarre pas sans vous, n'est pas rendu : il est annoncé.

<a id="tp-05-v-le-barème-et-lauto-évaluation"></a>

## V. Le barème et l'auto-évaluation

### A. Le barème sur 20

Douze items notés, sur vingt points, et trois items demandés sans être notés. Chaque item nomme le chapitre dont il applique la matière et la pièce qui le montre : c'est cette pièce qui décide, pas la déclaration de l'auteur. La fiche de traitement n'est comptée qu'une fois, à l'item 12 ; aucune autre ligne ne la note.

| # | Ce qui est vérifié | Critère | Chapitre | Points | Preuve observable | Hors barème |
| --- | --- | --- | --- | ---: | --- | --- |
| 1 | L'application démarre depuis un clone neuf, et refuse de démarrer quand un réglage obligatoire manque, en nommant la variable absente | Fonctionnement | 09 | 2 | les cinq sorties de la partie IV.A dans l'ordre, puis la sortie du démarrage sans clé de signature | - |
| 2 | Les six routes du socle répondent aux codes du contrat, refus compris, et les deux routes de droits existent | Fonctionnement | 05 | 2 | une campagne d'appels qui montre `introuvable`, `salle_indisponible`, `capacite_depassee`, `annulation_tardive`, `quota_atteint` et `acces_refuse` | - |
| 3 | La suite s'exécute depuis la racine et son compte de tests est lisible | Contrôles | 05 | 2 | la sortie de `python -m pytest`, recopiée avec son compte et sa durée | - |
| 4 | Chaque mécanisme a son test de refus, et ce test passe au rouge quand le mécanisme est retiré | Contrôles | 02, 04, 05, 08 | 2 | les identifiants des tests de refus, et deux sorties rouges obtenues en retirant un contrôle | - |
| 5 | L'empreinte est seule en base, le sel est tiré par compte, le coût est réglé en configuration et mesuré | Sécurité | 02 | 2 | une requête sur la colonne de la base, deux comptes au même mot de passe, la mesure du coût | - |
| 6 | Le jeton est validé sur une liste fermée d'algorithmes, l'émetteur, l'audience et l'expiration, et les trois refus sont effectifs | Sécurité | 04 | 2 | un test par refus, avec l'exception que la bibliothèque lève et le statut rendu | - |
| 7 | La matrice est appliquée case par case, le refus est décidé côté serveur, le filtrage se fait dans la requête | Sécurité | 05 | 2 | la sortie de la campagne de matrice, une assertion par case, et le fichier de la dépendance | - |
| 8 | Aucun secret, aucun mot de passe, aucun jeton et aucune donnée personnelle dans une trace réelle | Observabilité | 01, 10 | 1 | la recherche lancée sur le journal produit, son résultat vide, et la liste des champs écrits | - |
| 9 | Un refus laisse une ligne qui porte l'acteur, le motif et l'identifiant de corrélation | Observabilité | 01 | 1 | l'extrait de journal obtenu en provoquant un refus `403` | - |
| 10 | Le registre est complet, une ligne par mécanisme, six colonnes remplies, et il porte la ligne du mécanisme d'identité non retenu | Recul critique | 03 | 2 | le tableau lui-même, aucune cellule vide dans la colonne de la preuve | - |
| 11 | La note de synthèse argumente un choix, le confronte à l'alternative écartée et nomme une limite de son propre rendu | Recul critique | 03 | 1 | la page elle-même, et le paragraphe qui nomme la limite | - |
| 12 | La fiche nomme chaque colonne avec sa finalité et sa durée, `DELETE /moi` efface réellement, et la réponse nomme ce qui survit à l'effacement, sauvegardes, journaux et toute copie hors de portée | Recul critique | 08, 10 | 1 | la fiche, l'appel d'effacement avec son corps, puis la requête qui ne trouve plus la ligne et la sortie de la purge | - |
| 13 | Le jeu de trois jetons est produit et validé localement, et le `sub` relie le compte | - | 06, 07 | 0 | la sortie du script de production et de validation, et la ligne du registre | hors barème |
| 14 | Une route de rafraîchissement, avec sa durée, son audience et sa rotation | - | 04 | 0 | l'appel et sa réponse, et le test du jeton de rafraîchissement périmé | hors barème |
| 15 | L'exécution en conteneur, si le poste le permet | - | 09 | 0 | l'image construite et une route qui répond depuis le conteneur | hors barème |
| **Total** | | | | **20** | | |

Les lignes 13 à 15 sont demandées et ne sont pas notées : ni points, ni appréciation, ni pénalité. Elles n'entrent dans aucun des douze items, et un rendu qui les omet n'y perd rien.

Quatre règles d'application.

1. **Éliminatoire, sans note.** Un mot de passe en clair en base, un jeton accepté sans vérification de signature, une route de gestion ouverte à un rôle non administrateur, une clé privée versionnée. Le rendu est renvoyé une fois, sans consommer la seconde passe. Les quatre défauts disent la même chose : le mécanisme est absent, et les autres items ne mesurent plus rien.
2. **Aucun point partiel sur une pièce non vérifiable.** Une cellule vide dans la colonne de la preuve n'est pas une demi-preuve, c'est une absence.
3. **Une preuve qui contient un secret n'est pas une preuve.** Elle est retirée du rapport, et la ligne qu'elle portait n'est pas créditée.
4. **Une seconde passe porte sur les seuls items non crédités**, avec le registre mis à jour. Elle ne rouvre pas un item déjà crédité.

### B. La grille d'auto-évaluation

Une ligne par pièce du livrable, et la preuve attendue pour chacune. Une case cochée sans sa pièce ne trompe que vous, et un relecteur la voit en une minute.

- [ ] `app/conf/reglages.py` : preuve, la sortie du démarrage sans clé, et le message qui nomme la variable manquante.
- [ ] `scripts/generer-cles.py` et `cles/` : preuve, la sortie du script, et `git ls-files` qui ne liste aucune clé.
- [ ] `app/securite/mots_de_passe.py` : preuve, deux empreintes différentes pour le même mot de passe, et la mesure du coût.
- [ ] La route de connexion : preuve, deux réponses identiques pour un compte inconnu et un mot de passe faux, et leurs durées.
- [ ] `app/securite/jetons.py` : preuve, les trois tests de refus, avec le statut et l'exception levée.
- [ ] `app/securite/chiffrement.py` : preuve, le numéro absent de la colonne en clair, et la lecture qui échoue avec une autre clé.
- [ ] `app/routers/reservations.py` : preuve, le corps de requête sans `demandeur`, et la colonne remplie par le serveur.
- [ ] La dépendance d'autorisation : preuve, la sortie de la campagne de matrice et son compte d'assertions.
- [ ] `app/routers/comptes.py` : preuve, `GET /moi/donnees` pour deux comptes, et le corps de `DELETE /moi`.
- [ ] La commande de purge : preuve, sa sortie sur une base qui porte une réservation plus ancienne que la durée.
- [ ] `preuves/journal.jsonl` : preuve, une ligne de refus avec ses trois champs, et la recherche qui ne trouve aucune donnée personnelle.
- [ ] `preuves/rapport-de-preuves.md` : preuve, le tableau rempli et la sortie des trois constats d'avant le travail.
- [ ] `preuves/fiche-protection-donnees.md` : preuve, une ligne par colonne du modèle, et l'inventaire des clés.
- [ ] `NOTE-DE-SYNTHESE.md` : preuve, la page elle-même, et le paragraphe qui nomme une limite.
- [ ] `tests/securite/` : preuve, la sortie de la campagne, puis un rouge obtenu en retirant un contrôle au hasard.
- [ ] Le pipeline : preuve, la sortie du run vert, ou celle des trois contrôles lancés sur le poste quand le réseau manque.
- [ ] Le tag `tp-05` : preuve, `git tag -n` le montre sur le dernier commit.
- [ ] Le dépôt : preuve, un clone neuf qui se lance, et `git ls-files` sans `.env`, sans clé, sans fichier de base.

---

[← Chapitre précédent](10-protection-donnees.md) · [Sommaire](Readme.md) · [Chapitre suivant →](A-Glossaire-et-ressources.md)
