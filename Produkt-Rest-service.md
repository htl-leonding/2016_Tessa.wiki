# Produkt Rest-service
## Post
### Hinzufügen eines neuen Produktes
URL: /Tessa/rs/product <br>
Aufbau des mit zugebenden Produktes: `{ "name":"Apfel", "stueck":1, "date":"16 June, 2016"}`<br>
Datum Format: dd MMMM, yyyy <br>
Rückgabe:
`{ "id":1, "barcode":0, "name":"Apfel", "stueck":1, "tage":4}`
## Put
### Anzahl eines Produktes erhöhen
URL: /Tessa/rs/product/{id}/increase<br>
Beispiel: /Tessa/rs/product/1/increase<br><br>
Rückgabe: `{ "id":1, "barcode":0, "name":"Apfel", "stueck":2, "tage":4}`
### Anzahl eines Produktes veringern
URL: /Tessa/rs/product/{id}/decrease<br>
Beispiel: /Tessa/rs/product/1/decrease<br><br>
Rückgabe: `{ "id":1, "barcode":0, "name":"Apfel", "stueck":1, "tage":4}`
## Get
### Liste aller Produkte
URL: /Tessa/rs/product <br><br>
Rückgabe: `[{ "id":1, "barcode":0 "name":"Apfel", "stueck":1, "tage":4}]`
### Ein Produkt über die ID
URL: /Tessa/rs/product/{id} <br>
Beispiel: /Tessa/rs/product/1<br><br>
Rückgabe: `{ "id":1, "barcode":0 "name":"Apfel", "stueck":1, "tage":4}`
### Ein Produkt über den Barcode
URL: /Tessa/rs/product/barcode={barcode}<br>
Beispiel: /Tessa/rs/product/barcode=90162695<br><br>
Wenn das Produkt noch nicht Vorhanden ist in der Datenbank wird das Produkt über den Barcode gesucht.<br>
Es wird aber nicht in die Datenbank gespeichert, dass muss extra erledigt werden über einen POST Request.<br>
Rückgabe: `{ "id":0, "barcode":90162695 "name":"Red Bull", "stueck":1}`<br><br>
Wenn das Produkt in der Datenbank vorhanden ist wird die Stück anzahl um 1 erhöht und als Json Objekt zurück gegeben.<br>
Rückgabe: `{ "id":2, "barcode":90162695 "name":"Red Bull", "stueck":2, "tage":7}`<br>
## Delete
### Löschen eines Produktes
URL: /Tessa/rs/product/{id}<br>
Beispiel: /Tessa/rs/product/1