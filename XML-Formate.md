SmallTime benutzt keine Datenbank (alles wird lokal gespeichert). Perfekt für ein Offline Programm.

Viele Dateien sind jedoch im TXT-Format und für die Weiterentwicklung ist dies sehr unpraktisch.
So hab ich ein XML_FileHandle hinzugefügt, damit die TXT-Dateien sehr einfach in XML um konvertiert werden können.

## USERS
Users.txt sah so aus:
```` 
Pfad;Name;Passwort;RFID
administrator;admin;323232...;
````

**Um auf eine Variable zuzugreifen, schreibt man: ````$users->_array[3][1]```` (Benutzer 3, Name)**

Neu wird es in eine XML Datei gepackt und pro Element gibt es dann verschiedene Attribute:
````
<xml>
<users>
  <user pfad="administrator" name="admin" Passwort="32323232...." rfid="" />
</users>
</xml>
````
Dank diesem System, kann es fast gleich wie eine Text-Datei eingelesen werden und hat der Vorteil, dass es erweitert werden kann.

**Um auf eine Variable zuzugreifen, schreibt man: ````$users->_array[3]['name']```` (Benutzer 3, Name)**

