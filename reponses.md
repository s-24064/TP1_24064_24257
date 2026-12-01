<<<<<<< HEAD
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
=======
# TP1 — SOAP et WSDL : réponses

SupNum · Architecture SOA & Web Services · 2026–2027

Résultats relevés avec Metro (jaxws-rt 4.0.2), serveur sur `http://localhost:8080/bib/EmpruntService`, requêtes envoyées avec curl.

---

## Partie A — Code-first

### Étape 1 — Créer et lancer le service

**1. Quelle annotation fait de `EmpruntService` un service web ? Laquelle fait de `LivreIndisponibleException` une erreur du contrat ?**

- `@WebService` (jakarta.jws) sur la classe `EmpruntService` en fait un service web.
- `@WebFault(name = "LivreIndisponible", targetNamespace = "http://supnum.mr/bib")` sur `LivreIndisponibleException` en fait une faute déclarée dans le contrat. Comme `emprunterLivre` déclare `throws LivreIndisponibleException`, le WSDL contient un `<fault>` pour cette opération.

**2. Pourquoi les classes de données doivent-elles avoir un constructeur vide ?**

JAXB transforme le XML en objets Java. Il crée d'abord l'objet avec le constructeur sans argument, puis remplit ses champs. Sans ce constructeur, JAXB ne peut pas instancier `Emprunt` ou `LivreIndisponibleInfo`.

### Étape 2 — Lire le WSDL généré

**1. URL du service, opérations et messages**

- URL : `http://localhost:8080/bib/EmpruntService` (`soap:address` de `service/port EmpruntPort`).
- `emprunterLivre` : entrée `emprunterLivre` (`idAdherent`, `isbn`), sortie `emprunterLivreResponse` (`emprunt` avec `numero`, `dateRetour`), faute `LivreIndisponibleException` (élément `LivreIndisponible`).
- `rendreLivre` : entrée `rendreLivre` (`numeroEmprunt`), sortie `rendreLivreResponse` (`penalite`).

**2. Style, use et version de SOAP**

`style="document"`, `use="literal"`. C'est du SOAP 1.1 : le binding utilise `http://schemas.xmlsoap.org/wsdl/soap/` avec `transport="http://schemas.xmlsoap.org/soap/http"`.

**3. Types XSD de `isbn` et `dateRetour`. La règle de l'ISBN apparaît-elle ?**

Les deux sont `xs:string` (avec `minOccurs="0"`), car ce sont des `String` en Java. La règle de format de l'ISBN n'apparaît pas : elle n'existe que dans le code Java (`Pattern`). Un client ne peut pas la connaître en lisant le contrat.

**4. Les paramètres portent-ils un préfixe d'espace de noms ?**

Non. Seul l'élément d'opération est qualifié (`<bib:emprunterLivre>`). Les enfants `<idAdherent>` et `<isbn>` sont sans espace de noms : le schéma généré n'a pas `elementFormDefault="qualified"`.

**5. Où voit-on HTTP, XML, SOAP dans l'onglet Raw ? Rôle de chacun et du WSDL**

- **HTTP** : la ligne `POST /bib/EmpruntService HTTP/1.1` et les en-têtes (`Host`, `Content-Type: text/xml`, `SOAPAction`) ; dans la réponse, `HTTP/1.1 200 OK` ou `500`. HTTP transporte la requête et la réponse.
- **XML** : le corps du message (balises, espaces de noms). XML est le format des données.
- **SOAP** : la structure `Envelope` / `Header` / `Body` (/ `Fault`) dans le XML. SOAP définit l'enveloppe et les règles de traitement et d'erreur.
- **WSDL** : il ne circule pas dans l'appel ; c'est le contrat qui décrit où appeler (`service`), comment emballer (`binding`), quelles opérations (`portType`) et quelles données (`message`, `types`). SoapUI s'en sert pour générer la requête.

### Étape 3 — Envoyer des messages SOAP

Fichier `xml/01-emprunter.xml` → **HTTP/1.1 200** :

```xml
<ns2:emprunterLivreResponse xmlns:ns2="http://supnum.mr/bib">
  <emprunt><numero>E-2026-0812</numero><dateRetour>2026-12-10</dateRetour></emprunt>
</ns2:emprunterLivreResponse>
```

**1. Pourquoi POST, même pour lire une information ?**

Avec le binding SOAP/HTTP, l'appel est une enveloppe XML placée dans le corps de la requête HTTP ; il faut donc une méthode qui transporte un corps : POST. L'opération appelée est désignée par le contenu du Body, pas par la méthode HTTP. Seul le WSDL se lit en GET (`?wsdl`).

**2. Le bloc `jeton` du Header a-t-il empêché le traitement ?**

Non, la réponse est 200. Le bloc n'a pas `mustUnderstand="1"` : un nœud SOAP peut ignorer un bloc d'en-tête qu'il ne connaît pas. Aucun code du service ne lit `jeton`.

**3. Que répond le service au message SOAP 1.2 ?**

HTTP **500** avec une Fault SOAP 1.1 :

```
faultcode   : S:VersionMismatch
faultstring : Impossible de créer le message SOAP. Attente de Envelope dans l'espace de noms
              http://schemas.xmlsoap.org/soap/envelope/, mais http://www.w3.org/2003/05/soap-envelope obtenu
```

Le binding lu à l'étape 2 est SOAP 1.1 : le service n'accepte que l'enveloppe `http://schemas.xmlsoap.org/soap/envelope/`. Une autre version d'enveloppe donne `VersionMismatch`, et la Fault est renvoyée en 1.1.

**4. Les cinq erreurs et leur correction**

| # | Erreur | Correction |
|---|--------|-----------|
| 1 | `<soap:envelope>` en minuscule (ne correspond pas à `</soap:Envelope>`) | `<soap:Envelope>` |
| 2 | `xmlns:bib="http://supnum.mr/bibliotheque"` | `xmlns:bib="http://supnum.mr/bib"` |
| 3 | `<bib:numero>` : mauvais nom et qualifié | `<numeroEmprunt>` sans préfixe |
| 4 | `</rendreLivre>` ne ferme pas `<bib:rendreLivre>` | `</bib:rendreLivre>` |
| 5 | `soap:Header` placé après `soap:Body` | `soap:Header` avant `soap:Body` |

Message corrigé (réponse **200**, `<penalite>0</penalite>`) :

```xml
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
               xmlns:bib="http://supnum.mr/bib">
  <soap:Header><bib:jeton>abc123</bib:jeton></soap:Header>
  <soap:Body>
    <bib:rendreLivre>
      <numeroEmprunt>E-2026-0812</numeroEmprunt>
    </bib:rendreLivre>
  </soap:Body>
</soap:Envelope>
```

Comportement observé de chaque erreur :

- Erreurs 1 et 4 : XML invalide → Fault `Client` (« balise XML inattendue ; attendue : …Envelope, obtenue : …envelope »).
- Erreur 2 : Fault `Client` « Méthode de répartition introuvable pour {http://supnum.mr/bibliotheque}rendreLivre ».
- **Erreurs silencieuses :**
  - **Erreur 5 (Header après Body)** : réponse 200, aucune erreur. Metro lit le Body, trouve l'opération et ne vérifie pas l'ordre des éléments de l'enveloppe.
  - **Erreur 3 (`bib:numero`)** : le service ne valide pas le message selon le schéma, donc l'élément inconnu est ignoré et `numeroEmprunt` vaut `null`. Avant l'étape 4, `rendreLivre` renvoyait toujours `0` : réponse 200, sans erreur. Depuis l'étape 4, on obtient la Fault `Client` « Numéro d'emprunt inconnu : null ».

### Étape 4 — Provoquer et construire des Faults

**1. Cas 1 et 2 : faultcode, faultstring, code HTTP**

| Cas | faultcode | faultstring | HTTP |
|-----|-----------|-------------|------|
| ISBN `978-2-10` | `S:Client` | `ISBN mal formé : 978-2-10` | 500 |
| ISBN `978-2-10-074444-4` | `S:Server` | `Livre indisponible` | 500 |

Le numéro invalide de `rendreLivre` (étape 4.4, `INCONNU`) donne : `S:Client`, `Numéro d'emprunt inconnu : INCONNU`, HTTP 500.

**2. Que contient `<detail>` dans le cas 2 ? Où est-ce décrit dans le WSDL ?**

```xml
<detail>
  <ns2:LivreIndisponible xmlns:ns2="http://supnum.mr/bib">
    <isbn>978-2-10-074444-4</isbn>
    <retourPrevu>2026-12-02</retourPrevu>
  </ns2:LivreIndisponible>
</detail>
```

Dans le WSDL : l'opération `emprunterLivre` du `portType` déclare `<fault message="tns:LivreIndisponibleException">` ; ce message a une partie `element="tns:LivreIndisponible"`. Cet élément est défini dans le schéma (`?xsd=1`) avec le type `livreIndisponibleInfo` (`isbn`, `retourPrevu`).

**3. Quel code JAX-WS a-t-il choisi pour le livre indisponible ? Client ou serveur ? Votre choix ?**

JAX-WS a choisi `Server`, car c'est le code par défaut pour une exception métier (`@WebFault`). Ce n'est pourtant pas une panne du serveur : la requête est bien formée, mais le livre n'est pas disponible. C'est un refus métier lié à la demande du client. J'aurais choisi `Client` : renvoyer la même requête tout de suite échouera de la même façon.

**4. `mustUnderstand="1"` et `"0"`**

- `"1"` : HTTP 500, `faultcode S:MustUnderstand`, `faultstring MustUnderstand headers:[{http://supnum.mr/bib}jeton] are not understood`. Le service ne sait pas traiter `jeton`, il doit donc refuser le message avant d'exécuter l'opération.
- `"0"` : le bloc est facultatif et ignoré ; le traitement continue normalement (l'opération `emprunterLivre` s'exécute, comme sans l'attribut).

**5. Différence entre la Fault 1.2 (`03-fault-sender-12.xml`) et les Faults 1.1 reçues**

| SOAP 1.1 (reçue) | SOAP 1.2 (écrite) |
|------------------|-------------------|
| Espace de noms `http://schemas.xmlsoap.org/soap/envelope/` | `http://www.w3.org/2003/05/soap-envelope` |
| `<faultcode>` texte simple | `<soap:Code><soap:Value>` (sous-codes possibles) |
| `Client` / `Server` | `Sender` / `Receiver` |
| `<faultstring>` sans langue | `<soap:Reason><soap:Text xml:lang="fr">` (plusieurs langues possibles) |
| `<detail>` non qualifié | `<soap:Detail>` qualifié |
| Éléments enfants non qualifiés | Éléments enfants qualifiés `soap:` |

---

## Partie B — Contract-first

### Étape 5 — Générer le code depuis le WSDL

**1. Opération, message de fault et action SOAP**

- Opération : `emprunterLivre` (portType `EmpruntPortType`).
- Message de fault : `bib:LivreIndisponibleFault` (fault `LivreIndisponible`, élément `bib:LivreIndisponible`).
- Action SOAP : `soapAction="http://supnum.mr/bib/emprunterLivre"`, donc l'en-tête `SOAPAction: "http://supnum.mr/bib/emprunterLivre"`.

**2. Signature de `emprunterLivre` dans `EmpruntPortType`**

```java
@WebMethod(action = "http://supnum.mr/bib/emprunterLivre")
@WebResult(name = "emprunt", targetNamespace = "http://supnum.mr/bib")
public EmpruntType emprunterLivre(
    @WebParam(name = "idAdherent", targetNamespace = "http://supnum.mr/bib") String idAdherent,
    @WebParam(name = "isbn", targetNamespace = "http://supnum.mr/bib") String isbn)
    throws LivreIndisponibleFault;
```

**3. Type Java généré pour `dateRetour`. Comparaison avec la partie A**

`javax.xml.datatype.XMLGregorianCalendar`, annoté `@XmlSchemaType(name = "date")`, car le WSDL déclare `xs:date`. Dans la partie A, c'était un `String`, devenu `xs:string` dans le WSDL généré.

**4. Nom de la classe d'exception générée et origine du nom**

`LivreIndisponibleFault`. Le nom vient du `wsdl:message name="LivreIndisponibleFault"` utilisé par le `wsdl:fault` de l'opération. Son contenu (`getFaultInfo()`) est de type `LivreIndisponible`, généré à partir de l'élément XSD `LivreIndisponible`.

Fichiers générés dans `target/generated-sources/wsimport/mr/supnum/bib/contrat/` : `EmpruntPortType`, `EmpruntService`, `EmpruntType`, `EmprunterLivre`, `EmprunterLivreResponse`, `LivreIndisponible`, `LivreIndisponibleFault`, `ObjectFactory`, `package-info`.

### Étape 6 — Implémenter et comparer

**1. Le WSDL publié est-il celui fourni ? Contient-il le motif de l'ISBN et `xs:date` ?**

Oui. Metro publie le fichier fourni (préfixes `wsdl:`/`bib:` d'origine, `EmpruntSoapBinding`, `EmpruntPortType`), seule l'adresse `soap:address` est mise à jour. On y retrouve `<xs:pattern value="97[89]-\d-\d{2,5}-\d{2,6}-\d"/>` et `type="xs:date"` pour `dateRetour` et `retourPrevu`.

**2. Avez-vous dû modifier `01-emprunter.xml` ? Pourquoi ?**

Oui. Le schéma déclare `elementFormDefault="qualified"` : les paramètres doivent être dans l'espace de noms `http://supnum.mr/bib`. Il faut écrire :

```xml
<bib:emprunterLivre>
  <bib:idAdherent>A-117</bib:idAdherent>
  <bib:isbn>978-2-07-036822-8</bib:isbn>
</bib:emprunterLivre>
```

Avec le fichier de la partie A (paramètres sans préfixe) :
- sans `@SchemaValidation` : les paramètres sont ignorés, `isbn` vaut `null` → Fault `Server` « Cannot invoke "String.equals(Object)" because "isbn" is null » ;
- avec `@SchemaValidation` : Fault `Client` « cvc-complex-type.2.4.a: Invalid content was found starting with element 'idAdherent'. One of '{"http://supnum.mr/bib":idAdherent}' is expected. »

On envoie aussi l'en-tête `SOAPAction: "http://supnum.mr/bib/emprunterLivre"`. Avec la version corrigée : HTTP 200, `E-2026-0812`. Avec l'ISBN `978-2-10-074444-4` : HTTP 500, `S:Server`, « Livre indisponible », detail `<LivreIndisponible xmlns="http://supnum.mr/bib"><isbn>978-2-10-074444-4</isbn><retourPrevu>2026-12-02</retourPrevu></LivreIndisponible>`.

**3. ISBN `978-2-10` sans et avec `@SchemaValidation`**

- **Sans** : il n'est pas refusé. HTTP 200 et un emprunt `E-2026-0812` est créé : le motif est dans le WSDL, mais Metro ne valide pas les messages par défaut, et l'implémentation ne vérifie pas le format.
- **Avec** : il est refusé avant d'arriver au code. HTTP 500, Fault :

```
faultcode   : S:Client
faultstring : org.xml.sax.SAXParseException; cvc-pattern-valid: Value '978-2-10' is not facet-valid
              with respect to pattern '97[89]-\d-\d{2,5}-\d{2,6}-\d' for type 'IsbnType'.
```

**4. Retirer `wsdlLocation` : qu'est-ce qui change dans le WSDL publié ?**

Metro ne publie plus le fichier fourni : il régénère un WSDL à partir des classes Java (comme en code-first).
- Le schéma est déplacé dans un fichier séparé (`<xsd:import … schemaLocation="…?xsd=1"/>`).
- **Le motif de l'ISBN disparaît** : `isbn` devient `xs:string`, et le type `IsbnType` n'existe plus.
- `xs:date` est conservé (grâce à `@XmlSchemaType` sur `XMLGregorianCalendar`), ainsi que `elementFormDefault="qualified"`.
- Les noms changent : message d'entrée `emprunterLivre` au lieu de `emprunterLivreRequest`, binding `EmpruntPortBinding` au lieu de `EmpruntSoapBinding`, fault nommée `LivreIndisponibleFault` au lieu de `LivreIndisponible`, et ajout d'actions `wsam:Action`.

Le contrat publié n'est donc plus exactement celui fourni aux clients.

---

## Conclusion — Choisir et rendre

**1. Deux différences observées entre le WSDL de la partie A et celui de la partie B**

1. **Types** : en A, `isbn` et `dateRetour` sont `xs:string` sans contrainte ; en B, `isbn` est `IsbnType` avec `xs:pattern` et `dateRetour` est `xs:date`.
2. **Qualification** : en A, les paramètres ne sont pas qualifiés (`<isbn>`) ; en B, `elementFormDefault="qualified"` impose `<bib:isbn>`.

Autres différences : `soapAction=""` en A contre `http://supnum.mr/bib/emprunterLivre` en B ; schéma importé (`?xsd=1`) en A contre schéma intégré en B ; deux opérations en A, une seule en B.

**2. Si on renomme `dateRetour` dans le code, quel contrat change ? Quel risque pour les clients ?**

Le projet **code-first (A)** : le WSDL est régénéré à partir de la classe, et l'élément `dateRetour` change de nom sans que personne ne modifie le contrat volontairement. Les clients générés à partir de l'ancien WSDL ne trouvent plus l'élément (valeur `null` ou erreur de désérialisation) : le contrat est rompu sans prévenir.
En **contract-first (B)**, le WSDL ne change pas ; le code doit suivre le contrat.

**3. Quelle approche pour le service Paiement ? Pour un prototype de deux jours ?**

- **Paiement**, appelé par Scolarité (.NET), Bibliothèque (PHP) et le portail (Node.js) : **contract-first**. Plusieurs équipes et langages partagent le contrat ; il doit être stable, écrit et versionné indépendamment du code Java, et chaque équipe génère son client à partir du même WSDL.
- **Prototype interne de deux jours** : **code-first**. C'est plus rapide, il n'y a qu'un consommateur, et le WSDL généré suffit. Il faudra figer le WSDL si le prototype part en production.
>>>>>>> 78d177ccaac139cb1390466ca88410ebefbf2094
