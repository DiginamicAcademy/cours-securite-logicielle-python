[← Chapitre précédent](10-protection-donnees.md) · [Sommaire](Readme.md) · [Chapitre suivant →](11-TP-05-durcissement.md)

# A - Glossaire et ressources

> **Nature :** annexe de référence · **Usage :** tout au long du cours

Les termes sont définis ici dans le sens que leur donne ce module. Le chapitre
entre parenthèses est celui qui les travaille.

## Glossaire

- **ABAC** (Attribute-Based Access Control) : décision d'accès calculée sur des attributs, ceux de la personne, de la ressource et du contexte, par comparaison d'ensembles. Il prend le relais du RBAC quand un rôle ne suffit plus à trancher. *(chapitre 05)*
- **Anonymisation** : transformation qui coupe le lien entre une donnée et une personne, y compris par recoupement avec d'autres colonnes. Le cours la distingue de la pseudonymisation, et montre qu'elle se prouve sur le jeu de données plutôt qu'elle ne se déclare. *(chapitre 10)*
- **Argon2id** : fonction de dérivation lente prévue pour les mots de passe, que la RFC 9106 (Request for Comments) désigne comme sa variante principale. Le cours retient bcrypt et la nomme comme l'autre choix acceptable. *(chapitre 02)*
- **Authentification** : vérification d'une preuve présentée, à un instant donné, qui répond à la question "prouvez-le". Elle se distingue de l'identification, qui reçoit un identifiant non vérifié, et de l'autorisation, qui décide à chaque appel. *(chapitre 01)*
- **Autorisation** : décision d'accorder ou de refuser une action sur une ressource précise, prise côté serveur à chaque appel, parce que le droit peut changer entre deux appels quand la preuve, elle, a déjà été vérifiée. *(chapitre 01)*
- **bcrypt** : fonction de hachage lente prévue pour les mots de passe ; son empreinte porte l'algorithme, le coût et le sel, si bien que la vérification se fait par la bibliothèque sans que l'application recompose jamais un sel. *(chapitre 02)*
- **Bourrage d'identifiants** (*credential stuffing*) : campagne qui essaie un seul couple courriel et mot de passe par compte, avec des couples venus d'un autre service où ils ont déjà fuité. Il se distingue de la force brute par la cadence et par le nombre de comptes touchés. *(chapitre 01)*
- **Chiffrement authentifié** : chiffrement qui rend une valeur illisible et refuse une valeur modifiée, donc confidentialité et intégrité d'un seul geste. Avec données associées, il authentifie en plus des métadonnées laissées en clair, et le couple porte le nom d'AEAD (*Authenticated Encryption with Associated Data*). *(chapitre 08)*
- **Chiffrement symétrique et asymétrique** : le symétrique emploie une seule clé, la même pour chiffrer et pour déchiffrer ; l'asymétrique emploie une paire, une clé publique et une clé privée. L'asymétrie résout le partage de la clé et sert aussi à signer, au prix de clés bien plus longues et de calculs plus coûteux. *(chapitre 08)*
- **Claim** : affirmation portée par un jeton, que le code lit pour décider d'un accès. Un claim que personne ne vérifie est un commentaire ; ceux qui portent une décision sont `iss`, `sub`, `aud`, `exp`, `iat` et `jti`. *(chapitre 04)*
- **Coffre de secrets** (*secret vault*) : service dont le métier est de rendre un secret à qui y a droit, de noter qui l'a lu et de le remplacer. Il apporte les trois choses qu'un fichier ne donne pas, l'accès nominatif et révocable, le journal d'audit et la rotation centralisée, au prix d'un service de plus et d'un mode de panne supplémentaire. *(chapitre 09)*
- **Contrôle au niveau objet** (*object-level authorization*) : vérification que la ligne visée appartient bien à celui qui la demande, faite en filtrant la requête et non en retirant une ligne après lecture. C'est là que se logent les fuites qui survivent à un contrôle de route correct. *(chapitre 05)*
- **Coût de hachage** (*work factor*) : paramètre qui règle le temps d'une vérification, donc le nombre d'essais qu'un attaquant muni de la base peut se payer. Il se règle par la mesure sur la machine de l'application, jamais en recopiant une valeur lue ailleurs. *(chapitre 02)*
- **CSRF** (Cross-Site Request Forgery) : attaque où un site tiers fait envoyer par le navigateur de la victime une requête que l'application accepte parce que le cookie l'accompagne. `SameSite` en ferme une partie, et le risque naît du cookie : un jeton transmis en en-tête ne se joint pas de lui-même. *(chapitre 03)*
- **Donnée personnelle** : donnée qui se rattache à une personne identifiée ou identifiable, seule ou par recoupement avec d'autres. Le cours montre qu'un jeu pseudonymisé en reste un, et que retirer la donnée du modèle ne la retire ni des journaux ni des sauvegardes. *(chapitre 10)*
- **Durée de conservation** (*retention period*) : temps pendant lequel une catégorie de données est gardée, fixé par sa finalité et tenu par un mécanisme de purge ou de rotation. Une durée sans mécanisme reste une intention. *(chapitre 10)*
- **Énumération de comptes** (*account enumeration*) : découverte des comptes qui existent, par tout ce qu'une route ajoute à un verdict binaire, code de statut, texte, en-tête ou durée. La réponse uniforme sur tous les chemins la ferme, et le journal garde la raison du refus pour qui a le droit de la lire. *(chapitre 01)*
- **Facteur d'authentification** (*authentication factor*) : famille de preuve, connaissance, possession ou être. Deux preuves de la même famille ne font pas deux facteurs, et un second facteur ne répare pas un premier facteur faible ; le code à usage unique dérivé du temps, dit TOTP (*Time-based One-Time Password*), appartient à la possession. *(chapitre 01)*
- **Fiche de traitement** : tableau qui dit, pour chaque donnée, sa finalité, sa durée et ce qui la supprime, sur le modèle du registre des traitements. Elle ne vaut que si un relecteur peut la contredire. *(chapitre 10)*
- **Fixation de session** (*session fixation*) : attaque où l'attaquant fait recevoir à la victime un identifiant de session qu'il connaît déjà, puis le présente une fois qu'elle s'est connectée. La correction tient dans la route de connexion, qui doit créer un identifiant neuf au lieu de garder celui qu'on lui présente. *(chapitre 03)*
- **Hameçonnage** (*phishing*) : obtention d'une preuve en trompant la personne, comptée parmi les risques de la famille connaissance avec la réutilisation et la fuite d'un autre service. *(chapitre 01)*
- **Jeton d'accès** (*access token*) : jeton à durée courte que le client présente à l'API à chaque appel, et qui suffit à devenir le porteur. Ce qui borne son usage se décide à l'émission : sa durée, son identifiant et le chiffrement du transport. *(chapitre 04)*
- **Jeton d'identité** (*ID token*) : JWT signé par le fournisseur, destiné au client et non à l'API, qui porte l'identité sous forme de claims normalisés. Il se valide sur la signature, l'émetteur, l'audience et l'expiration. *(chapitre 07)*
- **Jeton de rafraîchissement** (*refresh token*) : jeton de durée longue qui sert à obtenir un nouvel accès et ne se présente pas à l'API. Sa présentation deux fois signale une copie, et la réponse raisonnable est de révoquer la famille entière. *(chapitre 04)*
- **JWKS** (JSON Web Key Set) : ensemble de clés publiques publié par l'émetteur, chacune désignée par un `kid`, qui permet de vérifier une signature sans partager de secret. Une rotation de clés se lit dans ce document, à l'adresse `jwks_uri`, et une clé `kid` inconnue doit déclencher une relecture. *(chapitre 07)*
- **JWT** (JSON Web Token) : jeton en trois segments, en-tête, charge utile et signature, séparés par des points et encodés en base64url, la variante d'encodage qui remplace les deux caractères réservés. L'encodage n'est pas un chiffrement : tout le monde lit la charge, seuls les détenteurs de la clé peuvent signer. *(chapitre 04)*
- **Matrice de droits** (*permission matrix*) : tableau des rôles et des routes, chaque case portant le code attendu, écrit avant le code et testé case par case. Elle sert de spécification, et un compte de cases vérifiable dit si les tests la couvrent. *(chapitre 05)*
- **Minimisation** (*data minimisation*) : ne collecter que ce qui a une finalité nommée, et retirer le champ qui n'en a aucune. C'est le seul geste de sécurité qui réduise la surface au lieu de la défendre. *(chapitre 10)*
- **Nonce** : nombre employé une seule fois sous une clé donnée, tiré à chaque écriture, rangé en clair à côté du chiffre dans la même enveloppe, et retrouvé au déchiffrement. Sa valeur n'a pas besoin d'être secrète ; ce qui compte est qu'elle ne se répète jamais sous la même clé. *(chapitre 08)*
- **OAuth2** (OAuth 2.0) : protocole de délégation d'une autorisation, décrit par la RFC 6749, à quatre rôles, le client, la personne, le serveur d'autorisation et le serveur de ressource. Il dit ce qu'un client peut faire, pas qui est la personne. *(chapitre 06)*
- **OIDC** (OpenID Connect) : couche d'identité posée sur OAuth2, qui ajoute le jeton d'identité, le document de découverte et la publication des clés. Il répond à la question qu'OAuth2 laisse ouverte, sans le remplacer. *(chapitre 07)*
- **PKCE** (Proof Key for Code Exchange) : protection du flux par code, décrite par la RFC 7636, où le client envoie le défi d'un vérificateur à l'aller et le vérificateur au retour. Qui intercepte le code ne peut plus l'échanger. *(chapitre 06)*
- **Portée** (*scope*) : liste de mots séparés par des espaces qui nomme ce qu'un jeton autorise ; le client la demande, le serveur d'autorisation peut la réduire, et le jeton rendu porte la portée réellement accordée. Ce n'est pas un rôle, et les deux ne se remplacent pas. *(chapitre 06)*
- **Propriétaire** (*owner*) : la personne à qui une ligne appartient, troisième niveau de décision avec le rôle et la permission. Un rôle qui se comporte différemment selon le propriétaire de la ligne occupe deux cases de la matrice. *(chapitre 05)*
- **Pseudonymisation** (*pseudonymisation*) : remplacement d'un identifiant direct, un nom par exemple, par une valeur tenue par une clé. Elle protège d'un export lu sans la clé, et ne protège pas du recoupement avec les autres colonnes. *(chapitre 10)*
- **RBAC** (Role-Based Access Control) : décision d'accès fondée sur le rôle, lisible et facile à écrire tant que la règle ne dépend que de lui. Il atteint sa limite dès qu'une décision dépend de la ligne elle-même. *(chapitre 05)*
- **Rejeu** (*replay*) : usage d'une preuve déjà capturée, présentée à nouveau par quelqu'un qui n'a rien deviné. Dans une API sans session, ce qui le borne se décide à l'émission, par la durée de vie, l'identifiant du jeton et le chiffrement du transport. *(chapitre 01)*
- **Révocation** : retrait d'un jeton avant son expiration, par une liste de `jti`, par une version de compte ou par l'identifiant du jeton. Sur un jeton sans état, elle coûte une lecture par requête et ne vaut que jusqu'à la date d'expiration. *(chapitre 04)*
- **Rotation de clé** (*key rotation*) : remplacement d'une clé sans réécrire les données déjà chiffrées, en gardant l'ancienne version le temps de la transition puis en la retirant. Une rotation ne répare rien : elle limite la portée d'une fuite, elle ne l'annule pas. *(chapitre 08)*
- **Sel** (*salt*) : valeur tirée au hasard pour chaque écriture et rangée dans l'empreinte elle-même, si bien que deux comptes de même mot de passe donnent deux empreintes. Ce n'est pas un secret, et le ranger dans une colonne voisine est une erreur. *(chapitre 02)*
- **Session** : état d'authentification tenu côté serveur, désigné par un identifiant opaque rangé dans un cookie. Elle se crée à la connexion, s'expire, et la déconnexion doit la détruire. *(chapitre 03)*
- **Signature** : valeur calculée avec une clé privée et vérifiée par la clé publique correspondante, qui établit l'origine et l'intégrité. Elle ne cache rien : signé n'est pas chiffré. *(chapitre 04)*
- **TLS** (Transport Layer Security) : chiffrement du transport, qui ferme l'écoute passive sur le réseau et empêche de lire un cookie ou un jeton au passage. Il ne protège ni la donnée au repos, ni la sauvegarde, ni le poste où elle est lue. *(chapitre 08)*

## Ressources officielles

### Spécifications et RFC

- RFC 6749, le cadre OAuth 2.0 : <https://www.rfc-editor.org/rfc/rfc6749.html> (consulté le 10 décembre 2026)
- RFC 6750, l'usage du jeton porteur : <https://www.rfc-editor.org/rfc/rfc6750.html> (consulté le 10 décembre 2026)
- RFC 7517, JSON Web Key, qui définit le jeu de clés publié : <https://www.rfc-editor.org/rfc/rfc7517.html> (consulté le 10 décembre 2026)
- RFC 7519, JSON Web Token : <https://www.rfc-editor.org/rfc/rfc7519.html> (consulté le 10 décembre 2026)
- RFC 7636, PKCE : <https://www.rfc-editor.org/rfc/rfc7636.html> (consulté le 10 décembre 2026)
- RFC 9106, Argon2, la fonction de dérivation lente : <https://www.rfc-editor.org/rfc/rfc9106.html> (consulté le 10 décembre 2026)
- RFC 9700, bonnes pratiques de sécurité OAuth 2.0 : <https://www.rfc-editor.org/rfc/rfc9700.html> (consulté le 10 décembre 2026)
- OpenID Connect Core 1.0, le jeton d'identité et le document de découverte : <https://openid.net/specs/openid-connect-core-1_0.html> (consulté le 10 décembre 2026)

### Fiches OWASP (Open Worldwide Application Security Project)

- Authentification et facteurs, chapitre 01 : <https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html> (consulté le 10 décembre 2026)
- Authentification multifacteur, chapitre 01 : <https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html> (consulté le 10 décembre 2026)
- Stockage des mots de passe, chapitre 02 : <https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html> (consulté le 10 décembre 2026)
- Gestion de session, chapitre 03 : <https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html> (consulté le 10 décembre 2026)
- Prévention du CSRF, chapitre 03 : <https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html> (consulté le 10 décembre 2026)
- Autorisation, chapitre 05 : <https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html> (consulté le 10 décembre 2026)
- Référence directe non sûre à un objet, chapitre 05 : <https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html> (consulté le 10 décembre 2026)
- Stockage cryptographique, chapitre 08 : <https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html> (consulté le 10 décembre 2026)
- Gestion des secrets, chapitre 09 : <https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html> (consulté le 10 décembre 2026)
- Journalisation, chapitre 10 : <https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html> (consulté le 10 décembre 2026)
- Protection de la vie privée, chapitre 10 : <https://cheatsheetseries.owasp.org/cheatsheets/User_Privacy_Protection_Cheat_Sheet.html> (consulté le 10 décembre 2026)

### Données personnelles

- Guide de la sécurité des données personnelles, CNIL (Commission nationale de l'informatique et des libertés), chapitre 10 : <https://www.cnil.fr/fr/guide-de-la-securite-des-donnees-personnelles> (consulté le 10 décembre 2026)

### Bibliothèques du module

- PyJWT 2.15.1, émettre et vérifier un jeton : <https://pyjwt.readthedocs.io/en/stable/> (consulté le 10 décembre 2026)
- cryptography 51.0.1, chiffrement authentifié et gestion des clés : <https://cryptography.io/en/latest/> (consulté le 10 décembre 2026)
- pydantic-settings 2.16.4, charger et valider la configuration : <https://docs.pydantic.dev/latest/concepts/pydantic_settings/> (consulté le 10 décembre 2026)
- bcrypt 5.1.0, l'empreinte lente des mots de passe : <https://github.com/pyca/bcrypt> (consulté le 10 décembre 2026)

---

[← Chapitre précédent](10-protection-donnees.md) · [Sommaire](Readme.md) · [Chapitre suivant →](11-TP-05-durcissement.md)
