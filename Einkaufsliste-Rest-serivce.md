# Einkaufsliste Rest-service
## Post
### Hinzufügen eines neuen List Eintrages
URL: /Tessa/rs/shoppinglist<br>
Aufbau des mit zugebenden Eintrages: `{ "name":"Apfel", "stueck":1, "permanent":true}`
## Put
### Anzahl eines Eintrages erhöhen
URL: /Tessa/rs/shoppinglist/{id}/increase<br>
Beispiel: /Tessa/rs/shoppinglist/1/increase<br><br>
Rückgabe: `{ "id":1, "name":"Apfel", "barcode":0, "stueck":2, "date":null, "permanent"=false}`
### Anzahl eines Eintrages veringern
URL: /Tessa/rs/shoppinglist/{id}/decrease<br>
Beispiel: /Tessa/rs/shoppinglist/1/decrease<br><br>
Rückgabe: `{ "id":1, "name":"Apfel", "barcode":0, "stueck":1, "date":null, "permanent"=false}`
## Get
### Liste aller Einträge
URL: /Tessa/rs/shoppinglist<br><br>
Rückgabe: `[{"id":1, "name":"Apfel", "barcode":0, "stueck":1, "date":null, "permanent"=false}]`
### Einen Eintrag über die ID
URL: /Tessa/rs/shoppinglist/{id} <br>
Beispiel: /Tessa/rs/shoppinglist/1<br><br>
Rückgabe: `{"id":1, "name":"Apfel", "barcode":0, "stueck":1, "date":null, "permanent"=false}`
## Delete
### Löschen eines Eintrages
URL: /Tessa/rs/shoppinglist/{id}<br>
Beispiel: /Tessa/rs/shoppinglist/1