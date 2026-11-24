TP1
Réponses — Partie A : Code-first
Projet : emprunt-codefirst
Service : EmpruntService
Adresse du service : http://localhost:8080/bib/EmpruntService
Adresse du WSDL : http://localhost:8080/bib/EmpruntService?wsdl
Étape 1 — Créer et lancer le service
1. Quelle annotation fait de EmpruntService un service web ? Quelle annotation fait de LivreIndisponibleException une erreur déclarée dans le contrat ?
L’annotation @WebService indique que la classe EmpruntService est un service web. Elle permet à JAX-WS de publier ses méthodes comme des opérations SOAP.

L’annotation @WebFault indique que LivreIndisponibleException est une erreur métier déclarée dans le contrat du service.
2. Pourquoi les classes de données doivent-elles avoir un constructeur vide ?
JAXB utilise le constructeur vide pour créer un objet Java lorsqu’il reçoit des données XML. Il peut ensuite remplir les champs de cet objet avec les valeurs reçues.
Étape 2 — Lire le WSDL généré
1. Quelle est l’URL du service ? Quelles sont les deux opérations et leurs messages d’entrée et de sortie ?
L’adresse du service est :

http://localhost:8080/bib/EmpruntService

Les deux opérations sont :
Opération	Paramètres d’entrée	Réponse
emprunterLivre	idAdherent, isbn	emprunt, avec numero et dateRetour
rendreLivre	numeroEmprunt	penalite


L’opération emprunterLivre peut aussi renvoyer l’erreur métier LivreIndisponible.
2. Quel style et quel use le binding déclare-t-il ? Est-ce du SOAP 1.1 ou 1.2 ?
Le binding utilise le style document et le mode literal : c’est donc document/literal.

Il s’agit de SOAP 1.1. On le reconnaît à l’espace de noms :

http://schemas.xmlsoap.org/wsdl/soap/

Le test avec une enveloppe SOAP 1.2 a renvoyé HTTP 415 — Unsupported Media Type, car notre endpoint est configuré pour SOAP 1.1.
3. Quel type XSD a été généré pour isbn et pour dateRetour ? La règle de format de l’ISBN apparaît-elle ?
Dans notre code Java, isbn et dateRetour sont déclarés comme String. Leur type XSD est donc xs:string.

La règle de format de l’ISBN est écrite dans le code Java avec Pattern. JAX-WS ne transforme pas automatiquement cette expression régulière en restriction XSD. La vérification est donc faite dans la méthode emprunterLivre.
4. Dans la requête SoapUI, les paramètres idAdherent et isbn portent-ils un préfixe d’espace de noms ?
Il faut respecter la forme affichée dans la requête générée par SoapUI. Dans notre contrat, les paramètres sont des éléments de la requête emprunterLivre. Un préfixe n’est pas obligatoire en XML : l’important est que l’espace de noms de chaque élément corresponde à celui attendu par le WSDL et le schéma XSD.
5. Dans l’onglet Raw, où voyez-vous HTTP, XML, SOAP ? Quel rôle joue chacun de ces standards, et quel rôle joue le WSDL ?
- HTTP apparaît dans la ligne POST et dans les en-têtes. Il assure le transport de la requête entre le client et le serveur.
- XML est le format utilisé pour écrire les données de la requête et de la réponse.
- SOAP définit la structure du message XML avec Envelope, Header, Body et éventuellement Fault.
- WSDL décrit le service : ses opérations, leurs paramètres, leurs réponses, les types de données et l’adresse à appeler.
Étape 3 — Envoyer des messages SOAP
1. Pourquoi la requête utilise-t-elle POST, même pour lire une information ?
Un appel SOAP envoie une enveloppe XML dans le corps de la requête HTTP. La méthode POST permet de transmettre cette enveloppe au serveur pour exécuter l’opération demandée. C’est pourquoi SOAP utilise POST, même lorsque l’opération consiste à lire une information.
2. Le bloc jeton du Header a-t-il empêché le traitement ? Pourquoi ?
Non, dans notre test, le bloc jeton n’a pas empêché le traitement. Le serveur ne vérifie pas automatiquement tous les blocs placés dans le Header.

Un bloc d’en-tête inconnu peut être ignoré lorsqu’il n’est pas marqué avec soap:mustUnderstand="1".
3. Que répond le service au message SOAP 1.2 ? Expliquez avec le binding lu à l’étape 2.
Le serveur répond HTTP 415 — Unsupported Media Type. Notre WSDL annonce un binding SOAP 1.1, alors que la requête envoyée utilise l’enveloppe et le type de contenu SOAP 1.2. Les deux versions ne correspondent donc pas.
4. Listez les cinq erreurs du dernier message et leur correction. Certaines ne déclenchent aucune erreur côté serveur : lesquelles, et pourquoi ?
Les corrections à apporter au message sont :
1. Remplacer <soap:envelope> par <soap:Envelope>. Les noms XML respectent les majuscules et les minuscules.
2. Remplacer l’espace de noms http://supnum.mr/bibliotheque par http://supnum.mr/bib.
3. Remplacer le paramètre <bib:numero> par le nom attendu <numeroEmprunt>.
4. Vérifier le namespace du paramètre et écrire les éléments exactement comme dans la requête générée par SoapUI. Le préfixe bib: ne doit être utilisé que si le schéma l’attend.
5. Placer soap:Header avant soap:Body. Dans une enveloppe SOAP, le Header vient avant le Body.
Le bloc jeton peut être ignoré par le serveur s’il ne le traite pas et si mustUnderstand n’est pas égal à 1. C’est pour cela que sa présence ne provoque pas forcément une erreur.
Étape 4 — Provoquer et construire des Faults
1. Pour les cas 1 et 2, quels faultcode et faultstring recevez-vous, et quel code HTTP ?
Cas 1 — ISBN invalide : 978-2-10

Le code Java détecte que l’ISBN ne respecte pas le format attendu. Il appelle faultClient avec le message :

ISBN mal formé : 978-2-10

La Fault est créée avec le code SOAP 1.1 Client, car l’erreur vient de la valeur envoyée par le client.

Cas 2 — Livre déjà emprunté : 978-2-10-074444-4

Le service lève LivreIndisponibleException avec le message :

Livre indisponible

Cette exception contient également les informations du livre dans faultInfo.

Le code HTTP exact et le faultcode reçu pour le cas 2 doivent être relevés dans la réponse SoapUI. Il faut recopier la valeur réellement affichée, car JAX-WS construit cette Fault à partir de l’exception déclarée.
2. Dans le cas 2, que contient <detail> ? Où sa structure est-elle décrite dans le WSDL ?
Le bloc <detail> contient les informations de LivreIndisponibleInfo :
- isbn : le numéro ISBN du livre ;
- retourPrevu : la date à laquelle le livre doit être rendu.
La structure de ces informations est décrite dans le schéma XSD associé au WSDL. Elle est liée à l’exception déclarée avec @WebFault.
3. Quel code JAX-WS a-t-il choisi pour le livre indisponible ? Est-ce une erreur du client ou du serveur ? Qu’auriez-vous choisi ?
Pour connaître le code exact choisi par JAX-WS, il faut lire le champ faultcode de la réponse reçue dans SoapUI pour le deuxième cas.

Du point de vue métier, le livre est déjà emprunté. Ce n’est pas une panne du serveur : c’est une situation normale que le client doit pouvoir comprendre. Je choisirais donc une Fault métier clairement déclarée, avec les informations du livre dans detail, afin que le client puisse expliquer pourquoi l’emprunt est refusé.
4. Que se passe-t-il avec mustUnderstand="1" ? Et avec "0" ?
Avec soap:mustUnderstand="1", le serveur doit comprendre et traiter le bloc d’en-tête. S’il ne le comprend pas, il doit refuser le message et renvoyer une Fault MustUnderstand.

Avec soap:mustUnderstand="0", le serveur peut ignorer le bloc d’en-tête s’il ne sait pas le traiter. C’est également le comportement par défaut lorsque cet attribut n’est pas présent.

Le bloc jeton n’est pas automatiquement un mécanisme d’authentification : notre service doit avoir un traitement spécifique pour le vérifier.
5. Quelle différence voyez-vous entre votre Fault 1.2 et les Faults 1.1 reçues ?
La structure des Faults dépend de la version SOAP.

En SOAP 1.1, on trouve principalement :
- faultcode : le type de l’erreur ;
- faultstring : le message qui explique l’erreur ;
- detail : les informations supplémentaires.
En SOAP 1.2, la structure est différente :
- Code/Value : le code de l’erreur, par exemple soap:Sender ;
- Reason/Text : le message explicatif, avec par exemple xml:lang="fr" ;
- Detail : les informations supplémentaires.
SOAP 1.2 utilise notamment Sender et Receiver, alors que SOAP 1.1 utilise Client et Server.
Vérifications effectuées sur le projet
- mvn clean compile : BUILD SUCCESS.
- mvn clean test : BUILD SUCCESS (No tests to run).
- mvn exec:java : le serveur démarre sur http://localhost:8080/bib/EmpruntService.
- Le WSDL est accessible dans le navigateur.
- rendreLivre avec E-2026-0812 renvoie penalite = 0.
- rendreLivre avec E-2025-0812, A-2026-0812 et null renvoie une SOAP Fault avec le message Numéro inconnu.
- Le problème de création des SOAP Faults a été corrigé dans pom.xml en alignant les dépendances SAAJ et JAXB avec Metro JAX-WS 4.0.2.
À compléter après les derniers essais SoapUI : recopier les valeurs exactes de faultcode, faultstring, du code HTTP et du résultat des deux tests mustUnderstand. Il vaut mieux noter les réponses réellement reçues plutôt que d’inventer des résultats.