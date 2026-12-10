[← Chapitre précédent](05-autorisation.md) · [Sommaire](Readme.md) · [Chapitre suivant →](07-oidc.md)

# 06 - OAuth2 : déléguer sans partager le mot de passe

## Objectifs

Le chapitre précédent a posé la décision d'accès côté serveur, sur des comptes que l'application
connaît et des rôles qu'elle attribue. Il reste le cas où elle ne veut pas les connaître : un
autre service détient l'identité, et l'application doit agir pour le compte de la personne sans
jamais recevoir son mot de passe. OAuth2 (Open Authorization 2) organise ce transfert de droits,
et son nom dit aussi ce qu'il ne fait pas.

À l'issue de ce chapitre, vous serez capable de :

- nommer les quatre rôles du protocole et dire ce qui circule entre eux ;
- dérouler le flux par code avec PKCE (Proof Key for Code Exchange) dans l'ordre, et nommer ce que chaque paramètre empêche ;
- choisir entre flux par code et client credentials selon le client qui appelle ;
- expliquer ce qu'une portée autorise et ce qu'elle ne limite pas ;
- dire ce qu'OAuth2 ne dit pas de l'identité, et quel protocole répond à cette question.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

La seule sortie de programme citée dans ce chapitre a été obtenue avec Python 3.13.5 et la
bibliothèque standard, modules `hashlib` et `base64`. Le calcul qu'elle montre est fixé par une
norme, pas par une implémentation : une autre version de Python rend la même valeur.

## Sommaire

- [I. Quatre rôles, et ce qui circule](#06-i-quatre-rôles-et-ce-qui-circule)
- [II. Le flux par code avec PKCE](#06-ii-le-flux-par-code-avec-pkce)
- [III. Le flux client credentials](#06-iii-le-flux-client-credentials)
- [IV. Portées et jeton d'accès](#06-iv-portées-et-jeton-daccès)
- [V. Ce qu'OAuth2 ne dit pas](#06-v-ce-qu-oauth2-ne-dit-pas)
- [Exercices](#06-exercices)

<a id="06-i-quatre-rôles-et-ce-qui-circule"></a>

## I. Quatre rôles, et ce qui circule

OAuth2 part d'une situation banale et répond à une question étroite : comment une application
obtient-elle, pour un temps limité et sur un périmètre nommé, le droit d'agir sur des données
qu'elle n'héberge pas, sans que la personne lui confie son mot de passe ? La réponse tient en
quatre rôles, et confondre deux d'entre eux suffit à écrire une intégration qui ne protège rien.

| Rôle | Ce qu'il possède | Dans l'application de labo |
| --- | --- | --- |
| propriétaire de la ressource | le compte et les réservations, et le droit d'en disposer | la personne qui réserve une salle |
| client | l'application qui veut agir, enregistrée auprès du serveur d'autorisation | un tableau de bord qui affiche les réservations |
| serveur d'autorisation | les comptes, l'écran de consentement, la délivrance des jetons | un service tiers, absent du parcours |
| serveur de ressource | les données protégées et la vérification du jeton | l'API de réservation elle-même |

Trois objets circulent entre ces rôles, et un seul est un secret au sens fort : le jeton d'accès,
que le client présente au serveur de ressource ; la portée, qui nomme ce que ce jeton autorise ;
et l'identifiant du client, qui désigne l'application enregistrée. Le mot de passe du propriétaire
ne circule jamais. C'est la phrase à retenir du protocole, et c'est aussi celle qu'un formulaire
maison fait semblant d'appliquer quand il collecte le mot de passe pour le renvoyer ailleurs.

Le mot client désigne l'application, jamais la personne : un même client sert des milliers de
propriétaires. Il se décline en deux formes, et cette distinction commande la suite. Un client
confidentiel garde un secret que personne d'autre ne peut lire, par exemple un service qui tourne
sur un serveur que l'on administre. Un client public ne garde rien : une application mobile, un
logiciel de bureau ou une page web se laissent lire, et le secret qu'on y placerait serait public
le jour de la publication.

Enregistrer un client, c'est déclarer quatre choses au serveur d'autorisation : un nom, la ou les
adresses de retour autorisées, les portées qu'il peut demander, et sa nature, publique ou
confidentielle. Cette déclaration est ce qui donne un sens au paramètre `client_id` : il ne prouve
rien par lui-même, il désigne une déclaration que le serveur a déjà lue. Un client enregistré avec
l'adresse `https://app.exemple.invalid/callback` ne peut pas revenir ailleurs, et c'est le serveur
d'autorisation qui le fait respecter, pas le client.

Le serveur d'autorisation reste ici une boîte noire décrite par ses messages : le parcours ne
déploie aucun fournisseur d'identité, et l'API de réservation ne tient qu'un rôle, celui de
serveur de ressource. Ce rôle suffit à changer son code, car un serveur de ressource ne lit plus
une session : il lit un jeton, et il décide seul de l'accepter.

Ce que ce rôle interdit est aussi net que ce qu'il demande. Un serveur de ressource qui accepte
un jeton sans le vérifier, ou qui fait confiance à un identifiant d'utilisateur envoyé dans le
corps de la requête à côté du jeton, n'a pas délégué l'autorisation : il l'a rendue au client.
Les vérifications de la section IV se font toutes sur le jeton, côté serveur, avant la première
ligne de code métier.

La raison de cette autonomie est mécanique. Une session se révoque en supprimant une ligne de la
table des sessions, parce que le serveur la relit à chaque requête. Un jeton, lui, ne se supprime
pas : le serveur de ressource le vérifie avec une clé et n'a personne à interroger pour savoir
s'il est encore valable. Tout ce qu'un jeton ne dit pas de lui-même, la révocation comprise, doit
donc être ajouté par un autre moyen. C'est un choix d'architecture, pas un détail
d'implémentation, et c'est lui qui décide de la durée de vie d'un jeton.

<a id="06-ii-le-flux-par-code-avec-pkce"></a>

## II. Le flux par code avec PKCE

Le protocole, décrit par RFC (Request for Comments) 6749, connaît plusieurs façons d'obtenir un
jeton, et une seule mérite d'être écrite aujourd'hui. Elle fait passer par le navigateur un code
à usage unique, puis échange ce code contre le jeton par un appel direct entre le client et le
serveur d'autorisation. Le détour semble coûteux ; il évite qu'un jeton d'accès traîne dans une
adresse web, dans l'historique d'un navigateur ou dans le journal d'un serveur intermédiaire.

### A. Les étapes, dans l'ordre

Six étapes, deux allers-retours, et trois acteurs qui se parlent deux à deux.

1. le propriétaire ouvre le client et demande la liste de ses réservations ;
2. le client renvoie le navigateur vers le serveur d'autorisation, avec son identifiant, une adresse de retour, la portée demandée, un état et un défi ;
3. le propriétaire s'authentifie auprès du serveur d'autorisation, qui n'est pas le client, et consent ;
4. le serveur d'autorisation renvoie le navigateur vers l'adresse de retour du client, avec un code et l'état reçu ;
5. le client échange le code contre un jeton, par un appel direct, en présentant le vérificateur ;
6. le client appelle le serveur de ressource avec le jeton, qui ne repasse plus par l'adresse.

![Le flux par code avec PKCE, ses deux allers-retours et le vérificateur qui ne quitte jamais le client. Ce qui change : le jeton ne passe jamais par l'adresse, et le code seul ne suffit pas à l'obtenir.](assets/svg/sequence-code-pkce.svg)

Les valeurs qui suivent sont manifestement factices, et le domaine de premier niveau `.invalid`
est réservé à cet usage : il ne résout nulle part. Aucune de ces chaînes n'ouvre quoi que ce soit.

```text
GET https://as.exemple.invalid/authorize
    ?response_type=code
    &client_id=tableau-de-bord-labo
    &redirect_uri=https%3A%2F%2Fapp.exemple.invalid%2Fcallback
    &scope=salles%3Alire%20reservations%3Aecrire
    &state=etat-factice-0001
    &code_challenge=defi-factice-0001
    &code_challenge_method=S256
```

Le serveur d'autorisation répond à l'étape 4 par une redirection vers l'adresse déclarée, et
c'est le navigateur du propriétaire qui l'exécute :

```text
HTTP/1.1 302 Found
Location: https://app.exemple.invalid/callback?code=code-factice-0001&state=etat-factice-0001
```

L'étape 5 se joue sans navigateur, sur le point d'échange du serveur d'autorisation.

```text
POST https://as.exemple.invalid/token
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code
&code=code-factice-0001
&redirect_uri=https%3A%2F%2Fapp.exemple.invalid%2Fcallback
&client_id=tableau-de-bord-labo
&code_verifier=reservation-salle-atelier-2027-01-14-aB3xK9mQ2pL7
```

Ce client est un client public : une application de navigateur ne peut garder aucun secret, donc
rien n'est à authentifier au point de jeton, et c'est PKCE qui tient ce rôle. Un client
confidentiel, celui d'un serveur qui peut garder un secret, s'authentifie au même point en
`Authorization: Basic`, comme le montre la section III. Le choix dépend du client, pas du flux :
la même route accepte l'un et exige l'autre.

Ce que le serveur rend, et qui ne contient aucun mot de passe :

```json
{
  "access_token": "jeton-factice-0001",
  "token_type": "Bearer",
  "expires_in": 3600,
  "scope": "salles:lire reservations:ecrire"
}
```

Le code de l'étape 4 est à usage unique et de durée très courte : il ne survit pas à un second
échange, et sa valeur ne dit rien des droits qu'il ouvrira. C'est ce qui le rend préférable à un
jeton dans l'adresse, dont la fuite suffirait à ouvrir l'accès pour toute sa durée de vie.

Quand l'échange échoue, le serveur ne rend pas un jeton mais une erreur nommée, et le client doit
la lire comme un refus. `invalid_grant` couvre le code inconnu, le code déjà consommé, le
vérificateur qui ne correspond pas et l'adresse de retour qui diffère de celle de l'étape 2. Un
client qui réessaie sur cette erreur transforme un refus en boucle, et une boucle sur un service
d'authentification se remarque vite dans les journaux.

Le champ `expires_in` annonce une durée de vie courte, souvent une heure, et c'est voulu : un
jeton qui fuit cesse d'être utile vite. Le flux peut rendre une seconde pièce, le jeton de
rafraîchissement, que le client garde et présente plus tard pour obtenir un nouveau jeton d'accès
sans repasser par le propriétaire. Cette pièce se conserve comme un secret, ne se place jamais
dans un navigateur, et se révoque : c'est la seule du dispositif qui survive à l'expiration de
l'accès, donc la seule qui compte vraiment en cas de fuite.

Deux paramètres de l'étape 2 méritent d'être isolés. L'adresse de retour est comparée à celle
enregistrée pour ce client, caractère par caractère : un chemin ajouté, une barre oblique finale
ou un sous-domaine de plus font échouer la demande, et RFC 9700 tranche dans ce sens parce que
les comparaisons approximatives ont servi d'entrée à des détournements réels. L'état, lui, est
une valeur que le client tire et vérifie à l'étape 4 : il attache la réponse à la demande qu'il a
lui-même émise, si bien qu'une réponse qu'il n'a pas provoquée est rejetée au lieu d'être liée à
la session en cours.

### B. Le défi et le vérificateur

PKCE (Proof Key for Code Exchange, RFC 7636) ferme la dernière porte laissée ouverte par ce
flux : celle d'un code intercepté. Le client tire un secret à usage unique, le vérificateur,
le garde chez lui, et n'envoie d'abord que son empreinte, le défi. Le serveur d'autorisation
attache le défi au code qu'il délivre. À l'échange, le client présente le vérificateur, le
serveur recalcule l'empreinte et compare : sans correspondance, aucun jeton n'est délivré.

Le vérificateur se tire au hasard, sur 43 à 128 caractères d'un alphabet non réservé, et sa
longueur fixe le nombre d'essais nécessaires à qui voudrait le deviner. Celui de l'exemple a été
choisi pour rester lisible, et le défi ci-dessous est la sortie réelle du calcul.

```text
python 3.13.5
verificateur   : reservation-salle-atelier-2027-01-14-aB3xK9mQ2pL7 (49 caracteres)
defi S256      : mf_CYAmYinvgcWV5WDrzMQKBHLVJTA7lcioYabUGbLs
```

En pratique, le vérificateur se tire d'une source d'aléa cryptographique, `secrets.token_urlsafe`
de la bibliothèque standard par exemple, jamais d'un générateur ordinaire. Une chaîne lisible
comme celle de l'exemple se devine ; c'est acceptable dans un support, jamais dans une
transaction réelle, et la différence entre les deux générateurs est exactement celle qui sépare
un exemple d'un secret.

Le vérificateur ne sert qu'une fois, comme le code qu'il accompagne. Le réutiliser d'une
transaction à l'autre ne casse rien visiblement, mais retire à PKCE sa propriété : un vérificateur
connu ou rejoué transforme le défi en formalité, et la protection devient un paramètre de plus
dans une adresse.

Ce que PKCE ferme vaut surtout pour un client public. Sur un téléphone, plusieurs applications
peuvent revendiquer la même adresse de retour, et une application malveillante installée sur
l'appareil reçoit le code à la place du client légitime. Ce code ne lui sert alors à rien : pour
l'échanger, il faudrait le vérificateur, qui n'a jamais quitté la mémoire du client.

> ⚠️ `S256`, jamais `plain`. La variante `plain` du défi est le vérificateur lui-même, si bien
> que qui intercepte le code a déjà vu de quoi l'échanger, et PKCE n'apporte plus rien. RFC 9700
> demande le flux par code avec PKCE pour tous les clients, publics comme confidentiels, avec un
> défi calculé en `S256`.

<a id="06-iii-le-flux-client-credentials"></a>

## III. Le flux client credentials

Un service n'a pas de propriétaire à faire consentir : une tâche de nuit qui consolide les
réservations, une API qui interroge une autre API, un script de supervision. Le second flux du
protocole couvre ce cas, et il tient en un appel : le client s'authentifie auprès du serveur
d'autorisation avec son identifiant et son secret, et reçoit un jeton qui ne représente aucune
personne.

```text
POST https://as.exemple.invalid/token
Authorization: Basic <identifiant et secret du client, encodés>
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials
&scope=reservations%3Alire
```

Le serveur rend alors un jeton sans propriétaire :

```json
{
  "access_token": "jeton-factice-0002",
  "token_type": "Bearer",
  "expires_in": 3600,
  "scope": "reservations:lire"
}
```

Aucun `sub`, aucun nom : le jeton dit ce que le service peut faire, et rien sur la personne pour
qui il agit. C'est aussi pourquoi ce flux n'ouvre pas de jeton de rafraîchissement dans la plupart
des implémentations : le client détient déjà de quoi en redemander un, son identifiant et son secret,
et un second secret à conserver n'ajouterait qu'une pièce à protéger.

Tout ce qui faisait la sûreté du flux précédent disparaît, et c'est logique : pas d'adresse de
retour, pas d'état, pas de code, pas de défi, aucun navigateur. Il ne reste que l'identifiant et
le secret du client, présentés sur un canal direct. Le serveur de ressource qui journalise une
action doit donc nommer le client, faute de pouvoir nommer un utilisateur, et cette trace est
souvent la seule disponible quand un incident se produit la nuit.

Un piège guette pourtant ce flux : s'en servir pour représenter une personne. Un service qui
prend son propre jeton pour agir au nom d'un utilisateur perd la trace de qui a demandé quoi, et
le journal ne nomme plus que le service. Quand une action doit être imputée à quelqu'un, c'est le
flux par code qu'il faut, même si le service est le seul à parler au serveur d'autorisation.

La contrepartie est un déplacement du risque. Le secret du client est désormais toute son
identité : qui le lit peut se faire passer pour le service jusqu'à ce qu'on le remplace. Il se
range donc là où un secret se range, jamais dans un dépôt, et il se remplace sans coupure en
acceptant l'ancien et le nouveau le temps de la bascule.

Concrètement, cela impose trois gestes. Le secret vit dans l'environnement d'exécution et pas dans
un fichier versionné. Il se remplace par une rotation en deux temps, l'ancien et le nouveau
acceptés pendant que les instances basculent. Et sa fuite se traite comme un incident, avec
révocation immédiate, parce qu'aucune signature ne distingue ensuite l'usage légitime du reste.

Deux flux du protocole d'origine ne s'écrivent plus dans une application neuve. Le flux implicite
rendait le jeton directement dans le fragment de l'adresse de retour : le jeton traversait le
navigateur, son historique et les journaux, et RFC 9700 demande aux clients de ne plus l'employer,
comme tout mode de réponse qui rend un jeton d'accès à l'étape d'autorisation. Le flux mot de
passe, où l'application collectait le mot de passe de la personne pour le présenter elle-même au
serveur d'autorisation, est interdit par le même document : il défait exactement ce que le
protocole existe pour obtenir. Un client sans personne à faire consentir prend client
credentials ; un client avec une personne à faire consentir prend le flux par code avec PKCE.

<a id="06-iv-portées-et-jeton-daccès"></a>

## IV. Portées et jeton d'accès

Une portée nomme ce qu'un jeton autorise. Elle s'écrit comme une liste de mots séparés par des
espaces, `salles:lire reservations:ecrire`, le client la demande, le serveur d'autorisation
décide de ce qu'il accorde et peut la réduire, et le jeton rendu porte la portée réellement
accordée.

### A. Portée minimale, refus par défaut

Une portée n'est pas un droit acquis : c'est une demande, à laquelle le serveur de ressource
répond par une vérification. Chaque route protégée nomme la portée qu'elle exige et refuse quand
le jeton ne la porte pas. Les noms de méthode qui suivent sont ceux du protocole HTTP (HyperText
Transfer Protocol) : `GET` lit, `POST` crée, `DELETE` supprime.

| Route | Portée exigée |
| --- | --- |
| `GET /salles` | `salles:lire` |
| `POST /salles` | `salles:ecrire` |
| `GET /salles/{id}/reservations` | `salles:lire` et `reservations:lire` |
| `POST /reservations` | `reservations:ecrire` |
| `GET /reservations/{id}` | `reservations:lire` |
| `DELETE /reservations/{id}` | `reservations:annuler` |

La portée n'est pas un rôle, et les deux ne se remplacent pas. Un rôle dit ce que la personne a
le droit de faire dans l'application ; une portée dit ce qu'une application tierce peut faire au
nom de cette personne. Un jeton qui porte `reservations:annuler`, présenté par un utilisateur
dont le rôle interdit l'annulation, doit être refusé ; un utilisateur autorisé à annuler qui
présente un jeton limité à `salles:lire` doit l'être aussi. Le serveur vérifie l'un puis l'autre,
et refuse au premier défaut.

Une portée large rend un incident plus grave, sans rien rendre plus simple. Un jeton qui porte
`reservations:ecrire` et `salles:ecrire` circule dans le même en-tête qu'un jeton limité à
`salles:lire` ; le jour où il fuit, le premier permet d'annuler les réservations d'autrui, le
second seulement de lire un catalogue de salles. La portée ne réduit pas la probabilité d'une
fuite, elle en réduit le prix.

Le serveur peut accorder moins que demandé, et le client doit lire la portée du jeton rendu
plutôt que celle qu'il a envoyée. Un client qui suppose avoir obtenu tout ce qu'il a demandé
échoue au premier appel, sur un refus qui ne dit pas d'où vient l'écart.

Le jeton se présente ensuite dans un en-tête, `Authorization: Bearer <jeton>`, selon RFC 6750. Le
mot bearer dit la règle : quiconque le détient peut s'en servir. Il n'y a pas de preuve de
possession à fournir par requête, rien qui distingue le client légitime de celui qui a recopié la
valeur. Un jeton en porteur se traite donc comme un mot de passe qui aurait une date de fin.

> ⚠️ Un jeton en porteur ne va jamais dans une adresse. Placé dans une chaîne de requête, il est
> recopié dans le journal d'accès du serveur, dans celui du mandataire, dans l'historique du
> navigateur et dans l'en-tête `Referer` des ressources voisines. Le seul transport acceptable est
> l'en-tête, sur une connexion TLS (Transport Layer Security), et un jeton qui a pu passer par une
> adresse se révoque : il ne se prie pas de disparaître.

Ce que le serveur journalise d'une requête authentifiée par jeton mérite la même attention. Le
client, la portée accordée, la route et le code rendu instruisent un incident ; la valeur du
jeton, jamais, parce qu'un journal se lit, s'exporte et se conserve bien plus longtemps que le
jeton lui-même.

Reste la vérification, qui appartient au serveur de ressource et se fait dans cet ordre : le jeton
est-il émis par qui je crois, est-il encore valide, est-il destiné à moi, et porte-t-il la portée
que cette route exige ? Un jeton d'accès OAuth2 n'est pas toujours lisible par le serveur : selon
le fournisseur, il se vérifie par sa signature ou s'introspecte auprès du serveur d'autorisation,
et la décision est la même dans les deux cas.

Le contrôle d'audience est celui que l'on oublie. Un jeton émis pour une autre API de la même
famille, signé par le même serveur d'autorisation, passe toutes les autres vérifications : il est
authentique, il n'est pas expiré, et il porte la bonne portée. Seule l'audience dit qu'il n'était
pas destiné à cette API, et c'est pourquoi elle se contrôle avant la portée, non après.

<a id="06-v-ce-qu-oauth2-ne-dit-pas"></a>

## V. Ce qu'OAuth2 ne dit pas

Le protocole organise un transfert de droits. Il ne dit rien de la personne qui les accorde, et
cette lacune n'est pas un oubli : c'est une frontière. La franchir sans le savoir produit
l'erreur la plus répandue du domaine.

### A. L'identité n'est pas son objet

Un jeton d'accès OAuth2 ne porte aucune identité normalisée. Rien n'y nomme la personne, rien n'y
est signé à son sujet, et un client qui veut afficher un prénom n'a rien de standard à lire. Ce
qu'il porte est un droit : agir sur telle ressource, avec telle portée, jusqu'à telle heure.

OIDC (OpenID Connect) ajoute cette couche, et seulement elle. Il reprend les mêmes rôles et le
même flux par code avec PKCE, et livre un second jeton, `id_token`, un JWT (JSON Web Token) signé
qui dit qui s'est authentifié : un émetteur, un `sub` stable, une audience qui est l'identifiant
du client, une date d'expiration. Il publie aussi un document de découverte, qui donne l'adresse
des clés publiques du fournisseur, et un point d'accès `userinfo` pour les claims de profil.

La conséquence pratique tient en une phrase : "se connecter avec" un fournisseur est une
opération OIDC, jamais OAuth2. Une application qui affiche un nom à partir d'un jeton d'accès
OAuth2 le devine. Et quand un tel fournisseur est en place, le compte local reste la référence :
on relie le `sub` reçu à une ligne de la table des utilisateurs, et cette clé n'est pas l'adresse
électronique, qui change.

Ce que l'application garde de la délégation reste minimal : le `sub` reçu, l'émetteur qui l'a
produit, et les dates d'émission et d'expiration du jeton d'identité. Le nom, l'adresse et le
reste du profil se redemandent au fournisseur quand un écran en a besoin, ou se recopient une
fois avec l'accord de la personne. Les recopier systématiquement revient à tenir une seconde base
d'identités que personne ne met à jour, et qui divergera au premier changement d'adresse.

Une révocation chez le fournisseur ne remonte pas toute seule : l'application apprend que l'accès
a été retiré le jour où un jeton est refusé ou expiré, jamais avant. Le compte local, lui, reste,
avec ses propres droits et sa propre politique. C'est ce qui permet à la personne de continuer à
travailler quand la délégation tombe, et c'est aussi ce qui oblige à décider une fois pour toutes
ce que vaut un compte local sans fournisseur derrière lui.

> 💡 Trois mécanismes, trois situations. Une session convient à un navigateur servi par
> l'application ; un jeton signé par elle convient à une API sans navigateur ; une délégation par
> OAuth2 avec OIDC convient quand un tiers détient déjà l'identité et que l'application préfère ne
> pas la gérer. Choisir le troisième quand le premier suffirait ajoute une dépendance externe à
> chaque connexion, sans rien protéger de plus.

Une limite, enfin, ne se corrige pas dans le code du client. Le protocole protège le propriétaire
contre un client indiscret, puisqu'aucun mot de passe ne lui est confié ; il ne protège pas
contre un client qui demande une portée large et l'obtient. Ce sont l'écran de consentement et la
politique du serveur d'autorisation qui portent cette garantie, et ni l'un ni l'autre
n'appartient à l'application que vous écrivez.

<a id="06-exercices"></a>

## Exercices

### Exercice 14 - Placer les paramètres sur la séquence, et nommer ce que chacun empêche

La séquence ci-dessous décrit le flux par code avec PKCE entre les quatre rôles, sans nommer les
paramètres de sécurité. Les valeurs citées sont celles de l'exemple de la section II, et restent
factices.

1. le propriétaire ouvre le client et demande la liste de ses réservations ;
2. le client renvoie le navigateur vers le serveur d'autorisation, avec l'identifiant du client, une adresse de retour, une portée, un état et un défi ;
3. le propriétaire s'authentifie auprès du serveur d'autorisation et consent ;
4. le serveur d'autorisation renvoie le navigateur vers l'adresse de retour, avec un code et l'état reçu ;
5. le client échange le code contre un jeton, par un appel direct ;
6. le client appelle le serveur de ressource avec le jeton.

Reprenez cette séquence et traitez les quatre points suivants.

1. pour chacun des paramètres `client_id`, `redirect_uri`, `scope`, `state`, `code_challenge`, `code_verifier` et `code`, dites à quelle étape il intervient et quelle attaque son absence rend possible ;
2. dites lequel de ces paramètres ne traverse jamais le navigateur, et pourquoi c'est ce qui compte ;
3. un second client, script de nuit sans navigateur, doit lire les réservations : dites quels paramètres disparaissent et ce qui les remplace ;
4. dites ce que le jeton obtenu ne prouve toujours pas, et quel jeton produirait cette preuve.

<details>
<summary>Corrigé - Exercice 14</summary>

**1. Les paramètres, leur étape et ce qu'ils empêchent.**

| Paramètre | Étape | Attaque que son absence rend possible |
| --- | --- | --- |
| `client_id` | 2 et 5 | une application non enregistrée obtient des jetons : le serveur d'autorisation ne sait plus à qui il les délivre, ni quelles adresses de retour sont légitimes |
| `redirect_uri` | 2, 4 et 5 | le détournement de l'adresse de retour : le code partirait vers un domaine que l'attaquant contrôle. Le serveur compare l'adresse à celle enregistrée, caractère par caractère, et refuse tout écart, chemin ajouté ou sous-domaine compris |
| `scope` | 2 et 4 | l'excès de droits : le client demanderait tout, sans que personne ne voie sur quoi il s'engage, et obtiendrait tout. Le serveur peut réduire la portée accordée, et le jeton rendu ne porte que celle-là |
| `state` | 2 et 4 | l'injection d'une réponse que le client n'a pas demandée, et son rattachement à la session d'une autre personne. Le client compare l'état reçu à celui qu'il a émis, puis abandonne en cas d'écart |
| `code_challenge` | 2 | l'usage d'un code intercepté : le serveur attache l'empreinte au code, et l'échange n'aboutit que si le vérificateur reproduit cette empreinte |
| `code_verifier` | 5 | rien à lui seul, puisqu'il ne vaut que par sa correspondance avec le défi. Il ne quitte jamais le client, et c'est pourquoi un code intercepté reste inutilisable |
| `code` | 4 et 5 | rien à lui seul non plus. À usage unique et de durée très courte, il ne sert qu'une fois, et PKCE le rend inutilisable par qui le détiendrait sans le vérificateur |

**2. Le paramètre qui ne traverse pas le navigateur.** C'est `code_verifier`. Les étapes 2 et 4
passent par le navigateur du propriétaire, donc par une zone que le client ne contrôle pas ;
l'étape 5 est un appel direct du client au serveur d'autorisation. Tout ce qui transite par le
navigateur doit être supposé observable, ce qui est précisément la raison d'être du défi : le défi
peut être vu, le vérificateur non.

**3. Le client sans navigateur.** `redirect_uri`, `state`, `code_challenge`, `code_verifier` et
`code` disparaissent, faute de navigateur et faute de code. Il reste l'échange direct, avec
`grant_type=client_credentials`, l'identifiant et le secret du client, et la portée demandée. Le
jeton rendu ne porte aucun `sub`.

**4. Ce que le jeton ne prouve pas.** Il prouve qu'une délégation a eu lieu et ce qu'elle
autorise, pas l'identité de la personne pour laquelle elle a été accordée : aucun de ses claims
n'est normalisé à ce sujet. La preuve viendrait d'un `id_token` OIDC, signé, dont l'audience est
l'identifiant du client et dont le `sub` se relie au compte local.

</details>

---

[← Chapitre précédent](05-autorisation.md) · [Sommaire](Readme.md) · [Chapitre suivant →](07-oidc.md)
