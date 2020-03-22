# Account Management API
## Registrierung eines Händlers
Um einen Händler zu registrieren, muss eine Anfrage an `/register/dealer` gesendet werden. Dabei ist zu beachten, dass der Body die Informationen zum Händler im JSON Format beinhalten muss:

```json
	{
	"ownerName":"Alex",
	"shopName":"KritikoKebab",
	"email":"test-email@gmail.com",
	"password":"password",
	"address": 
	         {
		"street":"Musterstraße",
		"houseNumber":"1",
		"postalCode":"28357",
		"city":"Bremen"
	        }
        }
 ```

Wichtig hierbei ist, dass sowohl `ownerName`, `shopName` als auch `email` einzigartig zu wählen sind. Ansonsten können folgende Fehler auftauchen:

 1. `This shop name already exists!` ist ein Fehler mit dem HTTP Status `CONFLICT` und tritt auf, sobald der `shopName` bereits in der Datenbank vorhanden ist.
 2. `This username already exists!` ist ein Fehler mit dem HTTP Status `CONFLICT` und tritt auf, sobald dieser `username` bereits in der Datenbank vorhanden ist.
 3. `This email is already taken!`Fehler mit dem HTTP Status `CONFLICT` und tritt auf, sobald die angegebene `email` bereits in der Datenbank vorhanden ist.

Wird keiner dieser Fehler geworfen, so wird das übergebene Objekt in der Datenbank abgelegt und der Händler wurde gespeichert. Als Antwort gibt der Server im Kopf einen Authentifizierungsschlüssel zurück, der im JWT Format angelegt ist und somit die Informationen zum bereits übergebenen `dealer`-Objekt beinhaltet. Der Körper der Nachricht beinhaltet `Successfully logged in`.

## Registrierung eines Kunden
Um einen Kunden zu registrieren, muss eine Anfrage an `/register/customer` gesendet werden. Dabei ist zu beachten, dass der Körper die Informationen zum Kunden im JSON Format beinhalten muss:

```json
	{
	"name":"Alex",
	"email":"test-email@gmail.com",
	"password":"password",
	"address": 
	        {
		"street":"Musterstraße",
		"houseNumber":"1",
		"postalCode":"28357",
		"city":"Bremen"
	        }
        }
 ```

Wichtig hierbei ist, dass sowohl `name` als auch `email` einzigartig zu wählen sind. Ansonsten können folgende Fehler auftauchen:

 1. `This username already exists!` ist ein Fehler mit dem HTTP Status `CONFLICT` und tritt auf, sobald dieser `username` bereits in der Datenbank vorhanden ist.
 2. `This email is already taken!`Fehler mit dem HTTP Status `CONFLICT` und tritt auf, sobald die angegebene `email` bereits in der Datenbank vorhanden ist.

Wird keiner dieser Fehler geworfen, so wird das übergebene Objekt in der Datenbank abgelegt und der Kunde wurde gespeichert. Als Antwort gibt der Server im Kopf einen Authentifizierungsschlüssel zurück, der im JWT Format angelegt ist und somit die Informationen zum bereits übergebenen `customer`-Objekt beinhaltet. Der Körper der Nachricht beinhaltet `Successfully logged in`.

## Einloggen eines Nutzers
Um einen Nutzer (Händler oder Kunden) anzumelden, werden drei verschiedene Daten in Form eines JSON Objektes `TokenRequest` benötigt:

```json
   { 
  "username": "Nutzername", 
  "password": "password", 
  "type": DEALER
  }
```
Der `username` ist der angegebene Nutzername des jeweiligen Nutzers.
Das `password` ist das angegebene Passwort des jeweiligen Nutzers.
Der `type` ist entweder `DEALER` oder `CUSTOMER`, je nachdem welche Art von Konto der Nutzer aufrufen will. Dies ist sehr wichtig zu spezifizieren, da entweder ein `Dealer` oder ein `Customer` Objekt zurückgegeben wird.

Es können bei dieser Anmeldung nur ein Fehler auftreten:
Der Fehler `Invalid credentials! Please enter the correct username and password` hat den HTTP Status `CONFLICT` und tritt auf, sobald entweder kein Nutzer mit dem angegeben `username` gefunden werden konnte, oder das `password` vom gefunden Nutzer nicht mit dem übergebenen Passwort der `TokenRequest` übereinstimmt. Dies ist der Fall, um zu gewährleisten, dass der jetzige Nutzer nicht einsehen kann, wo genau nun sein Fehler liegt und um ihm somit das Hacken von Accounts zu erschweren.

Wird kein Fehler geworfen, so wird eine Antwort vom Server zurückgeschickt. Im Kopf der Antwort befindet sich der Authentifizierungsschlüssel, der im JWT Format angelegt ist und somit die Informationen zum gewünschten Objekt beinhaltet (Je nachdem welcher `type` angegeben wurde). Der Körper der Nachricht beinhaltet `Successfully logged in`.
