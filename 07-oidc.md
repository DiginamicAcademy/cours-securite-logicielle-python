[← Chapitre précédent](06-oauth2.md) · [Sommaire](Readme.md) · [Chapitre suivant →](08-chiffrement-donnees.md)

# 07 - OpenID Connect : lire les notions et un jeu de jetons

## Objectifs

Le chapitre précédent a déroulé une délégation d'autorisation : l'application obtient un jeton qui lui permet d'agir sur une ressource, sans jamais voir le mot de passe de la personne. Ce jeton ne dit pas qui est cette personne, et c'est précisément la question qu'OAuth 2.0 (Open Authorization 2.0) laisse ouverte. OIDC (OpenID Connect) y répond en ajoutant un objet à valider, un vocabulaire et deux documents que l'application lit au lieu de les supposer.

Aucun fournisseur d'identité n'est déployé : les jetons de ce chapitre sont produits localement, avec une paire de clés de labo, et toutes les valeurs sont manifestement factices.

À l'issue de ce chapitre, vous serez capable de :

- expliquer ce qu'OIDC ajoute à OAuth 2.0, et ce qu'il laisse à la charge de l'application ;
- trouver l'émetteur et la clé publique dans un document de découverte ;
- distinguer jeton d'accès, jeton d'identité et jeton de rafraîchissement dans un jeu fourni ;
- valider un jeton d'identité sur sa signature, son émetteur, son audience et son expiration ;
- relier un claim stable à un compte local sans recopier les claims.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

Les sorties citées dans ce chapitre ont été obtenues avec PyJWT 2.15.1 et cryptography 51.0.1 sous Python 3.13.5. Les messages d'exception appartiennent à ces versions, et une version différente peut les formuler autrement.

## Sommaire

- [I. Une couche d'identité posée sur OAuth2](#07-i-une-couche-didentité-posée-sur-oauth2)
- [II. Le document de découverte](#07-ii-le-document-de-découverte)
- [III. Trois jetons dans un jeu fourni](#07-iii-trois-jetons-dans-un-jeu-fourni)
- [IV. Valider un jeton d'identité](#07-iv-valider-un-jeton-didentité)
- [V. Relier les claims à un compte local](#07-v-relier-les-claims-à-un-compte-local)
- [Exercices](#07-exercices)

<a id="07-i-une-couche-didentité-posée-sur-oauth2"></a>

## I. Une couche d'identité posée sur OAuth2

OAuth 2.0 répond à une question d'accès : ce client peut-il faire ceci sur cette ressource, au nom de cette personne, et pour combien de temps. Il ne répond pas à la question de l'identité, et ce silence n'est pas un oubli : le protocole a été écrit pour déléguer un droit, pas pour certifier une personne.

### A. Ce qu'OAuth 2.0 laisse ouvert

Un jeton d'accès est un titre de capacité. Il dit ce que son porteur peut faire, pas qui il est. L'API (interface de programmation d'application) de réservation qui reçoit un jeton valide sait qu'on l'autorise à lire des réservations ; elle ne sait pas si le demandeur s'appelle Camille ou Alex, et elle n'a pas besoin de le savoir pour exécuter la requête.

L'application, elle, a besoin de ce nom pour composer un écran. Avant OIDC, chaque intégrateur inventait donc sa propre route, un `/me` ou un `/userinfo` maison, avec ses claims et ses conventions. Le résultat fonctionnait à l'intérieur d'un fournisseur et ne se transposait pas au suivant, ce qui rendait chaque migration coûteuse.

La conséquence est visible dans le code : sans couche d'identité, l'application appelle une API pour apprendre qui vient de se connecter, et cette réponse n'est pas signée. Un intermédiaire qui répond à la place du fournisseur obtient le même effet, sans laisser de trace dans la signature puisqu'il n'y en a pas.

La nuance compte, et elle est souvent mal énoncée : l'appel se fait en TLS (Transport Layer Security), donc le transport est protégé, mais une réponse non signée ne se distingue pas d'une réponse signée quand l'intermédiaire termine le TLS à sa place. Ce n'est pas le chiffrement qui manque, c'est la preuve d'origine attachée au message.

### B. Ce qu'OIDC ajoute, et ce qu'il réutilise

OIDC se présente comme une couche d'identité posée sur OAuth 2.0, et non comme un protocole concurrent. Le flux reste celui du chapitre précédent ; la réponse du point de terminaison de jeton gagne un objet, le jeton d'identité, et l'intégration gagne trois documents publiés par le fournisseur.

| Ce qu'OAuth 2.0 fournit déjà | Ce qu'OIDC ajoute |
| --- | --- |
| le flux par code, le code intermédiaire | le scope `openid`, qui déclenche tout le reste |
| le jeton d'accès et sa portée | le jeton d'identité, signé, destiné au client |
| le jeton de rafraîchissement | des claims normalisés : `sub`, `email`, `email_verified` |
| le point de terminaison de jeton | un document de découverte, une publication de clés |
| les protections `state` et PKCE (Proof Key for Code Exchange) | un point de terminaison UserInfo, une règle de validation |

Trois conséquences pour qui reprend une intégration existante. Le scope demandé change : sans `openid`, la réponse ne contient aucun jeton d'identité, et le reste du chapitre n'a plus d'objet. Le nombre d'objets à vérifier passe de un à deux, avec des destinataires différents, ce qui est la source de la confusion traitée en section III. Et l'application cesse de dépendre d'une route maison pour connaître la personne, ce qui rend l'intégration transposable d'un fournisseur à l'autre.

Le scope commande le contenu de la réponse, et c'est le premier réglage à vérifier dans une intégration qui ne reçoit presque rien. `openid` seul rend un jeton d'identité réduit à son squelette : `iss`, `sub`, `aud`, `exp`, `iat`. `profile` y ajoute les claims d'état civil, `email` les claims d'adresse. Un écran qui affiche un bonjour sans nom n'a pas un problème de validation, il a un scope incomplet.

Une question revient souvent à ce point : jeton d'identité ou UserInfo ? Le jeton arrive avec la réponse d'authentification, il est signé, et il porte ce que le scope a demandé. Le point de terminaison UserInfo sert à rafraîchir un profil plus tard, avec le jeton d'accès pour seul justificatif. Un écran de connexion lit le premier ; une page de profil relit le second.

Deux mots du vocabulaire reviennent dans toutes les consoles et dans la spécification, et les confondre coûte du temps. Le fournisseur est l'OpenID Provider, celui qui authentifie et qui signe ; votre application est la Relying Party, celle qui s'appuie sur cette authentification. La personne, elle, est l'End-User dans les textes normatifs. Un réglage cherché sous le mot client chez un fournisseur se trouve souvent sous application, et l'inverse est vrai aussi.

<a id="07-ii-le-document-de-découverte"></a>

## II. Le document de découverte

Une intégration OIDC a besoin de trois adresses, et aucune ne devrait être recopiée depuis un billet de blog. Le fournisseur les publie dans un document JSON (JavaScript Object Notation) stable, à une adresse que la spécification fixe.

### A. Une adresse connue d'avance

Le document vit sous `/.well-known/openid-configuration`, à la racine de l'émetteur. Un fournisseur réel en publie une vingtaine de clés, qui couvrent les adresses, les portées, les algorithmes, les types de réponse et les modes de sujet. Sept suffisent ici : celles qui changent quelque chose pour le code qui suit. Une clé absente de cet exemple se lit sur le fournisseur, pas dans un cours.

```json
{
  "issuer": "https://fournisseur.exemple.test",
  "authorization_endpoint": "https://fournisseur.exemple.test/authorize",
  "token_endpoint": "https://fournisseur.exemple.test/token",
  "userinfo_endpoint": "https://fournisseur.exemple.test/userinfo",
  "jwks_uri": "https://fournisseur.exemple.test/jwks.json",
  "scopes_supported": ["openid", "profile", "email"],
  "id_token_signing_alg_values_supported": ["RS256"]
}
```

`issuer` est la chaîne exacte que porteront les jetons. `jwks_uri` désigne le document qui publie les clés publiques de signature. `id_token_signing_alg_values_supported` énumère les algorithmes que le fournisseur sait employer pour signer : c'est une information sur lui, pas une autorisation pour vous, et la section IV explique ce qu'on en fait.

| Clé | Ce qu'elle remplace dans le code |
| --- | --- |
| `authorization_endpoint` | l'adresse de redirection écrite à la main |
| `token_endpoint` | l'adresse d'échange du code contre des jetons |
| `userinfo_endpoint` | la route maison qui rendait un profil |
| `jwks_uri` | la clé publique copiée dans un fichier de configuration |
| `scopes_supported` | la liste des portées devinées par essai |

Lire le document plutôt que les supposer, c'est la différence entre une intégration qui survit à un changement d'hébergement et une intégration qui tombe un lundi matin. Le corollaire est une contrainte de cache : ce document change rarement, se relit au démarrage ou à intervalle long, et jamais à chaque requête entrante.

L'adresse du document se déduit de l'émetteur, elle ne se devine pas. Un fournisseur qui héberge plusieurs organisations sous des chemins différents publie un document par chemin, et l'émetteur porte alors ce chemin. C'est la raison pour laquelle vous écrivez l'émetteur que l'on vous a donné, avec son chemin, et non un domaine nu supposé commun.

Une dernière lecture utile porte sur les algorithmes. Le document annonce ceux que le fournisseur sait employer pour signer ; votre code, lui, n'en accepte qu'un ou deux. Si les deux ensembles ne se rencontrent pas, l'intégration échouera au premier jeton sur un refus d'algorithme. La réponse n'est pas d'élargir votre liste pour faire passer le message : c'est de constater l'incompatibilité, et d'en parler à qui administre le fournisseur.

### B. Ce que le document ne prouve pas

Le document est public, servi en HTTPS (HyperText Transfer Protocol Secure), et n'importe qui peut en publier un. Le lire ne prouve donc rien sur la confiance à lui accorder : il est un index, pas une preuve. Ce qui établit la confiance est en amont, dans l'enregistrement du client chez le fournisseur, où vous avez déclaré une adresse de retour et reçu un identifiant, et dans la relation que ce geste crée entre deux organisations.

La comparaison qui compte est celle de l'émetteur. Vous détenez une valeur de référence, obtenue hors de la réponse HTTP, et tout jeton dont le `iss` s'en écarte est refusé, quand bien même sa signature serait parfaite.

> ⚠️ L'émetteur se compare, il ne se découvre pas. Une application qui prend l'émetteur dans le jeton reçu, puis va chercher les clés à l'adresse que ce même jeton suggère, accepte n'importe quel fournisseur qui se présente. La valeur de référence vient de la configuration, pas du message.

Un détail qui coûte des heures : `issuer` se compare caractère par caractère, barre oblique finale comprise. `https://fournisseur.exemple.test` et `https://fournisseur.exemple.test/` sont deux chaînes différentes, et l'une des deux seulement est celle que le fournisseur inscrit dans ses jetons.

La comparaison elle-même se méfie des raccourcis. Un test de préfixe, du genre "l'émetteur commence par le domaine attendu", accepte une chaîne construite pour le tromper, où le domaine attendu n'est que le début d'un autre. La comparaison porte sur la chaîne entière : quand on passe `issuer=`, la bibliothèque compare le claim à la valeur attendue et refuse à la moindre différence, ce que le cinquième refus mesuré illustre.

Le vrai ancrage de confiance est l'enregistrement lui-même. En déclarant une adresse de retour exacte, vous avez limité les endroits où le fournisseur acceptera de renvoyer un code, ce qui est la protection qui compte pendant une redirection. En recevant un identifiant de client, vous avez accepté d'être connu de lui. Rien de tout cela ne se lit dans le document de découverte, et c'est pourquoi lire le document ne suffit jamais à décider qu'un fournisseur est le bon.

<a id="07-iii-trois-jetons-dans-un-jeu-fourni"></a>

## III. Trois jetons dans un jeu fourni

La réponse du point de terminaison de jeton peut porter trois objets, et ils n'ont ni le même destinataire ni la même durée de vie. Les confondre est le défaut d'intégration le plus répandu, et il ne se voit pas dans un test de bout en bout qui passe : tout fonctionne, jusqu'au jour où un jeton sert à ce pour quoi il n'a pas été émis.

Le jeu de ce chapitre est produit par un script local, avec une paire de clés RSA de 2048 bits générée à l'exécution. Aucune clé n'est versionnée, aucun jeton n'est réutilisable ailleurs, tous les identifiants sont factices.

### A. Jeton d'identité : claims et public

Le jeton d'identité est un JWT (JSON Web Token) signé en RS256 : une signature asymétrique bâtie sur RSA (Rivest, Shamir, Adleman) et sur SHA-256 (Secure Hash Algorithm). La clé privée signe, la clé publique vérifie, et le fournisseur est seul à détenir la première. Son en-tête, mesuré, porte l'algorithme et l'identifiant de la clé employée, qui sert à choisir la bonne clé dans la publication.

```json
{"alg": "RS256", "typ": "JWT", "kid": "labo-2027-01"}
```

Sa charge utile, mesurée sur le jeu, porte les claims suivants. `exp` et `iat` sont des secondes depuis l'époque Unix, et leurs valeurs dépendent de l'heure de génération.

| Claim | Valeur du jeu | Ce qu'il établit |
| --- | --- | --- |
| `iss` | `https://fournisseur.exemple.test` | qui a émis le jeton |
| `sub` | `u-8f3a21` | qui est la personne, chez cet émetteur |
| `aud` | `api-reservation-labo` | à qui le jeton est destiné, ici le client |
| `exp` | `1796891131` | instant après lequel il ne vaut plus rien |
| `iat` | `1796890831` | instant d'émission |
| `auth_time` | `1796890819` | quand la personne s'est réellement authentifiée |
| `nonce` | `n-4c1d9e` | valeur que le client avait envoyée avant la redirection |
| `email` | `camille.dupont@exemple.test` | claim de profil, présent par le scope demandé |
| `email_verified` | `true` | ce que le fournisseur affirme de cette adresse |

Le point qui décide de tout est `aud`. Il contient l'identifiant du client, `api-reservation-labo`, et non celui de l'API. Le jeton d'identité est destiné à l'application qui a initié la connexion, parce que c'est elle qui a besoin de savoir qui vient d'arriver. Une API de réservation qui accepterait ce jeton en porteur accepterait un titre émis pour un autre destinataire, et la vérification d'audience, correctement faite, le lui refuse : c'est le premier refus mesuré en section IV.

Deux claims facultatifs complètent ce tableau dans une intégration réelle, et leur absence du jeu n'est pas un oubli. `at_hash` lie le jeton d'accès au jeton d'identité quand les deux sont émis ensemble, et il n'apparaît que dans certains flux. `azp` désigne la partie à qui le jeton a été délivré lorsque `aud` énumère plusieurs destinataires ; il devient obligatoire dès que l'audience est une liste.

`nonce` remplit un autre rôle. Le client tire une valeur imprévisible avant la redirection, la retrouve dans le jeton et compare. PKCE protégeait l'échange du code contre son interception ; le `nonce`, lui, ferme le rejeu d'une réponse d'authentification capturée, parce qu'une réponse rejouée porte l'ancien `nonce` et ne correspond plus à la demande en cours. Les deux protections sont indépendantes, et aucune ne remplace l'autre.

Le lien entre la portée demandée et les claims reçus explique la plupart des surprises d'une première intégration.

| Portée demandée | Ce qu'elle ajoute au jeton d'identité |
| --- | --- |
| `openid` | le jeton lui-même, réduit à `iss`, `sub`, `aud`, `exp`, `iat` |
| `profile` | les claims d'état civil, dont le nom affichable |
| `email` | `email` et `email_verified` |
| `address` | le claim d'adresse, sous forme structurée |
| `phone` | le numéro et son état de vérification |

`auth_time` prend son sens avec `max_age`. Quand l'application exige une authentification récente, elle envoie cet âge maximal dans sa demande, et le fournisseur réauthentifie la personne si son authentification est plus ancienne. Un `auth_time` trop vieux pour la règle de l'application devient alors un motif de refus, et c'est le seul moyen d'obtenir ce comportement sans redemander un mot de passe à chaque action sensible.

Un dernier point sur `sub`, qui répond à une question fréquente : la même personne peut avoir deux `sub` différents chez le même fournisseur, un par client, quand celui-ci publie des identifiants par paire. C'est un choix de confidentialité, qui empêche deux applications de recouper leurs utilisateurs. La conséquence est nette : un `sub` ne se transmet pas d'une de vos applications à l'autre comme une clé, et la clé reste le couple (émetteur, sub) tel que votre client l'a reçu.

Régénérer le jeu tient en une poignée de lignes, extraites du script, et c'est ce qui rend
l'exercice reproductible sans réseau. Un extrait qui ne porte pas ses imports ne se rejoue pas :
les voici, avec la dérivation du PEM privé que le script fait ailleurs. `ISSUER` vaut
`https://fournisseur.exemple.test`, `CLIENT_ID` vaut `tableau-de-bord-labo`, et `maintenant` et
`expire` sont deux horodatages entiers pris au moment du calcul.

```python
import jwt
from cryptography.hazmat.primitives import serialization
from cryptography.hazmat.primitives.asymmetric import rsa

cle = rsa.generate_private_key(public_exponent=65537, key_size=2048)
pem_prive = cle.private_bytes(
    serialization.Encoding.PEM,
    serialization.PrivateFormat.PKCS8,
    serialization.NoEncryption(),
).decode()
entete = {"alg": "RS256", "typ": "JWT", "kid": "labo-2027-01"}
jeton_identite = jwt.encode(
    {"iss": ISSUER, "sub": "u-8f3a21", "aud": CLIENT_ID,
     "exp": expire, "iat": maintenant, "nonce": "n-4c1d9e"},
    pem_prive, algorithm="RS256", headers=entete,
)
```

La clé privée ne quitte pas la mémoire du processus, la clé publique part dans le JWKS. Un jeu régénéré change de clé tout en gardant le même `kid` : une clé conservée en cache sans être confrontée à son identifiant rend alors un `InvalidSignatureError` qui n'a rien d'une attaque, et qui se diagnostique en relisant le JWKS.

### B. Jeton d'accès et jeton de rafraîchissement

Le jeton d'accès du jeu est lui aussi un JWT, signé par la même clé, mais son audience change tout.

```json
{"iss": "https://fournisseur.exemple.test", "sub": "u-8f3a21",
 "aud": "api-reservation", "exp": 1796890891, "iat": 1796890831,
 "scope": "reservations:lire reservations:ecrire"}
```

Le jeton de rafraîchissement, lui, est une chaîne opaque de 33 caractères, sans segment et sans claim lisible : `rt_` suivi de valeurs tirées au hasard. Ce n'est pas un oubli de formatage mais un choix : rien n'y est destiné au client, donc rien n'a besoin d'y être lisible.

| | Jeton d'accès | Jeton d'identité | Jeton de rafraîchissement |
| --- | --- | --- | --- |
| Destinataire | l'API de ressource | le client | le point de terminaison de jeton |
| Présenté par | le client, à chaque appel | jamais présenté à une API | le client, pour renouveler |
| Durée de vie | courte | très courte | longue |
| Lisible par le client | pas nécessairement | oui, et c'est voulu | non |
| Ce qu'on y cherche | une portée, une décision d'accès | une identité | rien, on l'échange |

![Les trois jetons du jeu côte à côte, avec leur destinataire et leurs claims visibles. Ce qui change : l'audience décide de l'usage, et présenter un jeton d'identité à une API est un refus, pas une maladresse.](assets/svg/trois-jetons.svg)

Le corps de la réponse porte ces objets sous trois clés : `access_token`, `id_token`, `refresh_token`, accompagnés de `token_type` et de `expires_in`. `token_type` vaut `Bearer` dans le cas courant, et c'est la valeur à employer dans l'en-tête d'autorisation. `expires_in` compte en secondes à partir de maintenant, alors que `exp` est une date absolue : confondre les deux fait accepter un jeton longtemps après sa fin.

L'API, de son côté, valide ce qu'elle reçoit sans jamais faire confiance au client. Si le jeton est un JWT, elle vérifie la signature, l'émetteur et son propre identifiant en audience, exactement comme la section IV le fait pour le jeton d'identité, mais avec une autre valeur attendue. Si le jeton est opaque, elle interroge le point de terminaison d'introspection du fournisseur, qui lui rend l'état du jeton et sa portée. Dans les deux cas, ce que l'API en tire est une décision d'accès, jamais un profil.

Le jeton d'accès du jeu, décodé avec sa propre audience pour valeur attendue, rend le même `sub` que le jeton d'identité, et c'est ce qui permet à l'API d'attribuer une réservation à la bonne personne sans jamais recevoir le jeton d'identité.

```python
charge = jwt.decode(
    jeton_acces, cle_publique, algorithms=["RS256"], audience="api-reservation"
)
charge["sub"]   # 'u-8f3a21', la même personne que dans le jeton d'identité
```

> ⚠️ Un jeton d'accès n'est pas une pièce d'identité. Il peut être opaque, et le décoder n'est alors pas un droit mais une chance. Même quand il est un JWT, ses claims disent ce que l'API doit autoriser, pas qui est la personne : le `sub` y figure pour que l'API sache de qui on parle, pas pour que le client s'en serve comme d'un profil.

Le jeton de rafraîchissement mérite une règle de plus, souvent absente des premières implémentations : il se renouvelle à chaque usage. Un jeton de rafraîchissement employé deux fois signale une copie en circulation, et la réponse raisonnable est de révoquer la famille entière plutôt que de servir la seconde demande. Sans cette rotation, un jeton dérobé reste utile jusqu'à sa date d'expiration, c'est-à-dire longtemps.

Il est également lié au client qui l'a obtenu : un jeton délivré à une application ne sert pas à une autre, et le fournisseur refuse l'échange s'il ne reconnaît pas le demandeur. Cette liaison explique pourquoi le jeton n'a pas besoin de porter un identifiant lisible : le fournisseur sait à qui il l'a remis, et le secret tient dans la chaîne elle-même.

Son emplacement découle du même raisonnement. Pour une application web servie par un serveur, le jeton de rafraîchissement n'a rien à faire dans le navigateur : il reste côté serveur, associé à la session locale. Le placer dans un stockage lu par le script de la page revient à le rendre accessible à la première faille d'injection de script, et sa durée de vie longue rend cette faille durable.

<a id="07-iv-valider-un-jeton-didentité"></a>

## IV. Valider un jeton d'identité

Valider, ici, n'est pas décoder. Décoder est une opération de lecture que n'importe qui fait sans clé ; valider est une suite de refus, et l'ordre dans lequel ils s'enchaînent n'est pas indifférent : on refuse d'abord ce qui est faux, ensuite ce qui est vrai mais destiné à quelqu'un d'autre, enfin ce qui est vrai mais périmé.

### A. Signature par JWKS, émetteur, audience, expiration

Le document de découverte donne `jwks_uri`, qui publie un JWKS (JSON Web Key Set) : la ou les clés publiques du fournisseur, chacune avec un identifiant `kid`. Voici la publication du jeu, tronquée sur le module de la clé.

```json
{
  "keys": [
    {
      "kty": "RSA",
      "kid": "labo-2027-01",
      "use": "sig",
      "alg": "RS256",
      "n": "4orXdVx2EtqNShCz1YP-c0qe...",
      "e": "AQAB"
    }
  ]
}
```

La clé à employer se choisit par le `kid` de l'en-tête, jamais par essai successif sur toutes les clés publiées. Le module `n` et l'exposant `e` suffisent à reconstruire la clé publique, et le PEM (Privacy-Enhanced Mail, l'encodage textuel des clés) de l'appel ci-dessous en est la forme reconstruite.

```python
import jwt

charge = jwt.decode(
    jeton_identite,
    cle_publique,                      # PEM lue dans le JWKS, sélectionnée par kid
    algorithms=["RS256"],
    audience="api-reservation-labo",
    issuer="https://fournisseur.exemple.test",
    options={"require": ["iss", "sub", "aud", "exp", "iat"]},
)
```

Trois paramètres font le travail, et aucun n'est décoratif. `algorithms` est une liste fermée décidée par l'appelant : elle n'est jamais déduite de l'en-tête reçu, sans quoi un jeton choisirait lui-même la règle qui le vérifie. `audience` et `issuer` nomment les deux valeurs attendues, celles de votre configuration. `require` impose la présence des claims sans lesquels la décision n'a pas de sens.

Les cinq refus du jeu, mesurés, se lisent dans le tableau suivant.

| Ce qu'on présente | Exception obtenue | Message rendu |
| --- | --- | --- |
| jeton dont l'audience est celle de l'API | `jwt.InvalidAudienceError` | `Audience doesn't match` |
| jeton expiré depuis 30 secondes | `jwt.ExpiredSignatureError` | `Signature has expired` |
| jeton signé par une autre clé | `jwt.InvalidSignatureError` | `Signature verification failed` |
| liste d'algorithmes ne contenant pas `RS256` | `jwt.InvalidAlgorithmError` | `The specified alg value is not allowed` |
| émetteur différent de la référence | `jwt.InvalidIssuerError` | `Invalid issuer` |

Le quatrième cas vaut d'être regardé de près : l'en-tête du jeton annonce `RS256`, et l'appel qui impose `["ES256"]` s'arrête sur `InvalidAlgorithmError` sans avoir lu la charge utile. Un jeton ne négocie pas son algorithme ; il le propose, et le vérificateur décide. Cette liste fermée écarte aussi une famille de défauts connus, où un vérificateur trop permissif laisse le message reçu choisir sa famille d'algorithme. Le raisonnement à retenir est court : le vérificateur sait ce que signe son fournisseur, et il l'écrit noir sur blanc ; il ne demande jamais au message comment le vérifier.

Deux comportements de la bibliothèque, mesurés et contre-intuitifs. Omettre `audience=` ne fait pas passer un jeton émis pour un autre destinataire : la version employée refuse alors avec `Invalid audience`, alors que d'autres versions se contentent de ne pas vérifier. Et un jeton dépourvu de `exp` est accepté par défaut, charges rendues `["aud", "iat", "iss", "sub"]` ; c'est `options={"require": [...]}` qui le refuse, avec `jwt.MissingRequiredClaimError: Token is missing the "exp" claim`. Un jeton sans date d'expiration n'est donc pas un cas théorique, et c'est la liste des claims exigés qui ferme la porte.

Une tolérance d'horloge reste nécessaire, et elle se règle plutôt qu'elle ne s'espère : les deux machines qui comparent des dates ne sont jamais parfaitement d'accord, et un décalage de quelques secondes suffit à refuser un jeton valide. La bibliothèque accepte un décalage explicite, `leeway`, exprimé en secondes. Le poser à une valeur courte, une minute au plus, absorbe la dérive ; le poser à une heure revient à rallonger toutes les durées de vie de la même quantité.

Reste la rotation des clés. Un fournisseur sérieux change sa paire de temps en temps et publie les deux clés pendant la transition. Une clé `kid` inconnue doit déclencher une relecture du JWKS, une seule fois, puis un refus : relire à chaque requête portant un `kid` inconnu transforme un jeton malformé en tempête de requêtes sortantes.

Un `kid` absent de l'en-tête n'est pas une erreur en soi : certains fournisseurs n'en publient pas. La règle qui tient est alors de n'accepter cette absence que si le JWKS ne publie qu'une clé, et de refuser dans tous les autres cas. Essayer les clés l'une après l'autre jusqu'à ce que l'une vérifie est un raccourci qui fonctionne, et qui accepte un jeton dont plus personne ne sait quelle clé l'a signé.

Ce que l'on fait du résultat compte autant que la vérification. La charge rendue sert à ouvrir une session locale et à décider d'un affichage ; elle ne se conserve pas comme justificatif, et elle ne se recopie pas telle quelle dans un cookie. Le jeton d'identité est un message reçu une fois, pas un état à garder.

Une dernière règle de placement : cette validation se fait côté serveur. Un contrôle exécuté dans la page renseigne l'affichage, il ne protège rien, puisque la page appartient à celui qui l'exécute et que la clé publique ne prouve pas l'identité de qui la détient.

### B. Ce qu'on ne peut pas vérifier sans le fournisseur

Une validation correcte établit que le jeton a été signé par le fournisseur, qu'il est destiné à votre client, qu'il vient du bon émetteur et qu'il n'est pas périmé. Elle n'établit pas tout, et le taire serait la faute la plus coûteuse de ce chapitre.

Vous ne pouvez pas vérifier que la personne s'est réellement authentifiée : vous déléguez ce jugement, et vous faites confiance au fournisseur pour l'avoir rendu. Vous ne pouvez pas vérifier que le compte existe encore chez lui, ni qu'il n'a pas été suspendu depuis l'émission. Vous ne pouvez pas révoquer un jeton d'identité déjà émis : il n'existe pas de point de terminaison standard pour cela, et la déconnexion rétroactive prend la forme d'un canal arrière que les deux côtés doivent implémenter.

| Ce que la validation établit | Ce qu'elle n'établit pas |
| --- | --- |
| le jeton vient de l'émetteur attendu | que la personne s'est authentifiée à cet instant |
| il est destiné à votre client | que son compte est encore actif |
| il n'a pas été modifié en route | qu'il peut encore être révoqué |
| il n'est pas périmé | que ses claims de profil sont à jour |

Un cas particulier mérite sa ligne : le fournisseur peut rendre un jeton d'identité sans un claim demandé, parce que la personne a refusé de le partager ou parce que la portée n'a pas été accordée. Le code qui lit `email` sans se demander s'il est là lève alors une exception au milieu d'une connexion ou, pire, retombe sur une valeur par défaut et fabrique une identité approximative. Un claim de profil absent se traite comme un écran dégradé, jamais comme une valeur de repli.

La révocation mérite sa phrase, parce que les trois objets ne se comportent pas de la même façon. Un jeton d'accès s'éteint par sa durée de vie courte et, au besoin, par un appel au point de terminaison de révocation. Un jeton de rafraîchissement se révoque de la même manière, et c'est lui qui compte, puisque sa durée est longue. Un jeton d'identité, lui, est déjà consommé quand vous le validez : le révoquer n'aurait pas de sens, et c'est pourquoi la déconnexion rétroactive se traite au niveau de la session du fournisseur, pas de ce jeton.

Une variante mérite d'être nommée, parce qu'elle change le code : un jeton d'identité peut être chiffré en plus d'être signé, et il se présente alors sous une forme qui ne se décode pas. Le chiffrement protège le contenu des regards, la signature garantit l'origine, et ce sont deux opérations distinctes. Le jeu de ce chapitre ne produit que des jetons signés, lisibles par quiconque les intercepte ; une intégration qui reçoit un jeton illisible n'a pas un défaut de vérification, elle a une étape de déchiffrement à faire avec sa propre clé privée.

La rotation des clés elle-même suppose de joindre `jwks_uri`. Hors ligne, vous gardez les clés en cache, et la fraîcheur de ce cache est une décision de votre application, pas une propriété du protocole.

Le coût de tout cela est faible et local : la seule étape qui sort du processus est la lecture du JWKS, les quatre vérifications se font sur des chaînes et des dates. C'est pourquoi la validation d'un jeton d'identité n'a pas à être différée, et pourquoi un cache de clés trop court transforme chaque connexion en appel sortant.

> ℹ️ Une vérification partielle se déclare. Dans le jeu de ce chapitre, la paire de clés est produite par un script : la signature se vérifie, et rien ne prouve qu'une authentification a eu lieu. C'est exactement la situation d'une intégration réelle, où la preuve d'authentification est apportée par un tiers que vous ne contrôlez pas. Le savoir et l'écrire dans le registre vaut mieux que de le découvrir en audit.

Enfin, le jeton d'identité ne dit rien de vos autorisations. Il porte une identité, pas un rôle applicatif : les droits restent chez vous, dans votre base, et se décident côté serveur. Un claim `role` ajouté par un fournisseur serait une donnée à vérifier comme les autres, jamais une permission accordée.

Le reste appartient à l'API de réservation : une dépendance qui exige un rôle, une autre qui vérifie que la personne est bien le demandeur de la réservation qu'elle annule, et un refus par défaut quand aucune des deux ne conclut. Le jeton identifie ; il n'autorise rien à lui seul.

<a id="07-v-relier-les-claims-à-un-compte-local"></a>

## V. Relier les claims à un compte local

Une fois le jeton validé, l'application dispose d'un `sub`, d'une adresse et d'un drapeau de vérification. Ce qu'elle en stocke décide de sa capacité à survivre à un changement d'adresse chez le fournisseur, et c'est une décision de conception, pas un détail de schéma.

### A. sub comme clé stable

`sub` est un identifiant opaque, sensible à la casse, unique et jamais réattribué chez un émetteur donné. Deux précisions comptent. Opaque : sa forme ne porte aucun sens, et rien n'autorise à en extraire quoi que ce soit. Local à l'émetteur : le `sub` d'une personne chez un fournisseur n'a aucun rapport avec son `sub` chez un autre, donc la clé n'est pas `sub` seul, mais le couple `(émetteur, sub)`.

L'adresse électronique, elle, ne convient pas comme clé. Elle change, et l'application qui s'y est accrochée perd le lien avec le compte existant. Elle peut aussi être réattribuée, et l'application fusionne alors deux personnes sous une même ligne. Le drapeau `email_verified` dit que le fournisseur a contrôlé l'adresse à un instant donné, pas qu'elle désigne encore la même personne aujourd'hui.

| Ce qu'on prend pour clé | Ce qui tient | Ce qui casse |
| --- | --- | --- |
| `email` | la lecture rapide | un changement d'adresse, une réattribution |
| `sub` seul | la lecture rapide | deux fournisseurs, deux personnes confondues |
| `(fournisseur, sub)` | le cycle de vie complet | rien, à condition de le contraindre en base |

Le traitement d'une connexion suit alors cinq étapes, dans cet ordre.

1. valider le jeton comme en section IV ;
2. chercher une ligne sur le couple (émetteur, sub) ;
3. si elle manque, la créer avec ce couple et une adresse d'affichage ;
4. si elle existe, mettre à jour l'adresse d'affichage et rien d'autre ;
5. décider des rôles locaux, qui ne viennent jamais du jeton.

Le modèle local qui en découle, vérifié à l'exécution, tient en une table et une contrainte.

```python
from datetime import datetime, timezone

from sqlalchemy import UniqueConstraint
from sqlmodel import Field, SQLModel


class CompteLocal(SQLModel, table=True):
    __tablename__ = "compte_local"
    __table_args__ = (
        UniqueConstraint("fournisseur", "sub", name="uq_compte_fournisseur_sub"),
    )

    id: int | None = Field(default=None, primary_key=True)
    fournisseur: str = Field(index=True)
    sub: str = Field(index=True)
    email_affiche: str
    cree_le: datetime = Field(default_factory=lambda: datetime.now(timezone.utc))
```

Le jeu rend trois sorties, recopiées telles qu'obtenues : `compte retrouve par (fournisseur, sub) : 1 camille.dupont@exemple.test`, puis, après changement d'adresse chez le fournisseur, `apres changement d'adresse, meme compte : 1 c.dupont@exemple.test`, et enfin la tentative de doubler le couple rend `IntegrityError : UNIQUE constraint failed: compte_local.fournisseur, compte_local.sub`. Le compte survit donc à ce que l'adresse ne supporte pas.

Le nom `email_affiche` n'est pas un hasard : ce champ sert à écrire un nom à l'écran, et il sera faux dès le prochain changement d'adresse. Le remettre à jour est une tâche de synchronisation, jamais une condition d'accès.

Le point de terminaison UserInfo se valide aussi, et c'est l'oubli classique de la deuxième étape. Sa réponse est du JSON, pas un jeton signé : ce qui la rend fiable est le jeton d'accès qui l'accompagne, et le seul contrôle qui la rattache à la personne est l'égalité du `sub` qu'elle rend avec celui du jeton d'identité déjà validé. Un profil dont le `sub` diffère est un profil qu'on n'a pas demandé.

Ce que l'application fait ensuite de cette identité ne dépend plus d'OIDC. Elle ouvre sa propre session, avec le mécanisme du chapitre sur les sessions ou un jeton qu'elle signe elle-même, et elle n'a plus besoin des jetons du fournisseur pour servir ses routes. Le jeton d'accès du fournisseur ne devient pas le vôtre : les garder confondus rend toute déconnexion locale incomplète, et fait dépendre chaque appel de la disponibilité d'un tiers.

Une conséquence est souvent découverte en production : détruire la session locale ne déconnecte pas la personne de son fournisseur. Le navigateur garde le cookie de session du fournisseur, et la connexion suivante se fait sans mot de passe, ce qui est le comportement attendu d'un fournisseur d'identité et surprend qui teste une déconnexion. La déconnexion complète demande un appel au point de terminaison de déconnexion du fournisseur, avec l'adresse de retour déclarée à l'enregistrement.

La contrepartie de cette clé stable tient en une phrase : le jour où la personne quitte l'organisation, la ligne locale est ce qui reste. Supprimer le compte local efface le lien vers le fournisseur sans toucher au compte chez lui, et c'est le geste attendu quand la base ne conserve rien d'autre que le couple, une adresse d'affichage et une date de création.

Que faire si le fournisseur ne répond pas ? La réponse est de refuser la connexion, pas d'ouvrir une session de secours. Une application qui, en cas d'indisponibilité, accepte une identité non vérifiée transforme une panne en brèche, et il suffit alors de provoquer la panne. Les sessions déjà ouvertes continuent de fonctionner, ce qui distingue une dégradation d'une ouverture.

Deux règles de prudence terminent ce chapitre, et elles se paient cher quand on les ignore. Ne recopiez pas les claims de profil dans votre base : gardez ce qui sert, et redemandez le reste au point de terminaison UserInfo le jour où l'écran en a besoin. Et ne reliez jamais un compte existant à une identité fédérée sur la seule égalité d'adresse : une adresse non vérifiée chez le fournisseur suffirait alors à prendre la main sur un compte local, parce que la preuve apportée par les deux côtés n'est pas la même. La liaison légitime suppose que la personne se soit d'abord authentifiée sur le compte local qu'elle revendique.

<a id="07-exercices"></a>

## Exercices

### Exercice 15 - Classer trois jetons et nommer leur usage

Un jeu de trois objets accompagne ce chapitre, produit localement. Les voici décrits par ce qu'ils contiennent, et non par leur forme brute.

- **A** : JWT signé en `RS256`, en-tête `{"alg": "RS256", "typ": "JWT", "kid": "labo-2027-01"}`, charge utile portant `aud` valant `api-reservation-labo`, `sub` `u-8f3a21`, `iss` `https://fournisseur.exemple.test`, `nonce` `n-4c1d9e`, et une expiration à cinq minutes.
- **B** : JWT signé par la même clé, charge utile portant `aud` valant `api-reservation`, `scope` `reservations:lire reservations:ecrire`, et une expiration à soixante secondes.
- **C** : chaîne opaque de 33 caractères, préfixe `rt_`, sans segment, sans claim lisible.

1. nommez chacun des trois objets et dites à qui il est destiné ;
2. dites lequel ne doit jamais être présenté à l'API de réservation, et lequel s'y présente ;
3. dites ce que l'application fait de C, à quel point de terminaison il se présente, et ce que produit sa réutilisation ;
4. un collègue propose de lire le contenu de B pour afficher le nom de la personne connectée, et de s'en passer si le champ manque. Dites ce qui manque à B, et pourquoi A existe.

<details>
<summary>Corrigé - Exercice 15</summary>

**1. Les trois objets.**

- A est un jeton d'identité, destiné au client : son `aud` porte l'identifiant du client, `api-reservation-labo`.
- B est un jeton d'accès, destiné à l'API de ressource : son `aud` porte `api-reservation`, et son `scope` dit ce qu'il autorise.
- C est un jeton de rafraîchissement, destiné au point de terminaison de jeton du fournisseur.

**2. Ce qui se présente où.** A ne se présente jamais à l'API : son destinataire est le client, et une API qui l'accepterait accepterait un titre émis pour un autre. B est le seul des trois à se présenter à l'API de réservation, dans l'en-tête `Authorization: Bearer <jeton>`.

**3. Le jeton de rafraîchissement.** C se conserve côté client, dans un stockage que le navigateur ne lit pas quand il y en a un, et ne sort que vers le point de terminaison de jeton. Sa réutilisation doit être traitée comme un incident : un second usage du même jeton signale une copie en circulation, et la réponse est de révoquer la famille et de renvoyer la personne vers une nouvelle authentification.

**4. Lire B pour afficher un nom.** B ne porte aucun claim de profil : ni `email`, ni `name`. Il porte un `sub` et une portée, ce qui suffit à autoriser un appel, pas à composer un écran. Et cette lecture supposerait que B soit un JWT, ce que rien ne garantit : un jeton d'accès opaque est un cas normal, et il n'y a alors rien à lire. La proposition du collègue revient donc à faire dépendre l'affichage d'un détail d'implémentation du fournisseur. A existe précisément pour cela : l'application demande le scope `openid` accompagné de `profile` et `email`, le fournisseur signe un jeton destiné à elle seule, et les claims de profil arrivent dans un objet dont la signature et l'audience se vérifient.

</details>

### Exercice 16 - Valider un jeton d'identité, puis traiter une expiration

On dispose du jeton d'identité du jeu, dont les claims sont ceux de la section III, et d'une variante du même jeton dont l'expiration est dépassée de trente secondes. L'émetteur attendu est `https://fournisseur.exemple.test`, l'identifiant du client est `api-reservation-labo`, et la clé publique se lit dans le JWKS du fournisseur, sélectionnée par le `kid`.

1. écrivez l'appel de validation, en imposant l'algorithme, l'audience et l'émetteur, et en exigeant les claims `iss`, `sub`, `aud`, `exp` et `iat` ;
2. donnez l'exception obtenue pour chacun des deux jetons, avec le message rendu ;
3. dites ce que l'application doit répondre à la personne dont le jeton d'identité arrive expiré, et pourquoi ce n'est pas un `401` de l'API de réservation ;
4. expliquez ce qui se passe si l'appel omet `audience=`, puis ce qui se passe si la liste des claims exigés omet `exp`.

<details>
<summary>Corrigé - Exercice 16</summary>

**1. L'appel.**

```python
import jwt

charge = jwt.decode(
    jeton_identite,
    cle_publique,
    algorithms=["RS256"],
    audience="api-reservation-labo",
    issuer="https://fournisseur.exemple.test",
    options={"require": ["iss", "sub", "aud", "exp", "iat"]},
)
```

`cle_publique` est la clé PEM extraite du JWKS, choisie sur le `kid` de l'en-tête. La liste `algorithms` est écrite par l'appelant : elle ne se lit pas dans le jeton reçu.

**2. Les deux issues.** Le jeton nominal rend un dictionnaire, dont les claims sont ceux mesurés à la section III. Le jeton expiré rend `jwt.ExpiredSignatureError: Signature has expired`, message de la bibliothèque employée, qui parle de signature alors qu'il s'agit d'une date : c'est une formulation à connaître, pas une erreur de raisonnement à reproduire dans un rapport.

**3. La réponse à une expiration.** L'expiration se constate pendant la connexion, avant que l'application ne dispose d'une session ou d'un jeton à elle. La réponse correcte est de refuser la connexion et de renvoyer la personne vers une nouvelle demande d'authentification, avec un message qui dit que la connexion a pris trop de temps. Ce n'est pas un `401` de l'API de réservation : celle-ci n'a jamais vu ce jeton, et lui attribuer le refus enverrait chercher la cause du mauvais côté. Un jeton expiré à l'arrivée trahit en général une réponse conservée trop longtemps ou une horloge décalée, deux causes qui se diagnostiquent, pas deux erreurs d'autorisation.

**4. Les deux omissions.** Sans `audience=`, la version employée refuse avec `Invalid audience` : un jeton émis pour l'API ne passe donc pas, mais le refus vient d'une vérification implicite, et d'autres versions de la bibliothèque ne vérifient pas l'audience dans ce cas. Nommer l'audience attendue rend le contrôle explicite et indépendant de la version. Sans `exp` dans la liste exigée, un jeton dépourvu de date d'expiration est accepté, avec les seuls claims `["aud", "iat", "iss", "sub"]` : la bibliothèque vérifie une expiration quand elle est présente, elle ne l'exige pas. La liste `require` est donc ce qui transforme une vérification conditionnelle en obligation.

</details>

---

[← Chapitre précédent](06-oauth2.md) · [Sommaire](Readme.md) · [Chapitre suivant →](08-chiffrement-donnees.md)
