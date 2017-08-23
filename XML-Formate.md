SmallTime benutzt keine Datenbank (alles wird lokal gespeichert). Perfekt für ein Offline Programm.

Viele Dateien sind jedoch im TXT-Format und für die Weiterentwicklung ist dies sehr unpraktisch.
So hab ich ein XML_FileHandle hinzugefügt, damit die TXT-Dateien sehr einfach in XML um konvertiert werden können.

## USERS
Users.txt sah so aus:
```` 
Pfad;Name;Passwort;RFID
administrator;admin;323232...;
````

**Um auf eine Variable zuzugreifen, schreibt man: ````$_users->_array[3][1]```` (Benutzer 3, Name)**

Neu wird es in eine XML Datei gepackt und pro Element gibt es dann verschiedene Attribute:
````
<xml>
<users>
  <user id="1" pfad="administrator" name="admin" Passwort="32323232...." rfid="" />
</users>
</xml>
````
Dank diesem System, kann es fast gleich wie eine Text-Datei eingelesen werden und hat der Vorteil, dass es einfacher erweitert werden kann.

**Um auf eine Variable zuzugreifen, schreibt man: ````$_users->_array[3]['name']```` (Benutzer mit id 3, Name)**

## GROUP
group.txt sah so aus:
```` 
1;Administratoren;1
2;Mitarbeiter;1
````

**Um auf eine Variable zuzugreifen, schreibt man: ````$_group->_array[0][1]```` (Gruppe 0, Name)**

Neu wird es in eine XML Datei gepackt und pro Element gibt es dann verschiedene Attribute:
````
<xml>
<groups>
  <group id="1" name="Administrator" mitglieder="1"/>
</groups>
</xml>
````
Dank diesem System, kann es fast gleich wie eine Text-Datei eingelesen werden und hat der Vorteil, dass es einfacher erweitert werden kann.

**Um auf eine Variable zuzugreifen, schreibt man: ````$_groups->_array[1]['name']```` (Gruppe mit id 1, Name)**

## SETTINGS
settings.txt sah so aus:
```` 
Title der Webseite#SMALL - Time, Zeiterfassung / Digitale Stempeluhr#Title der Webseite
meta:Author#IT-Master GmbH#Author der Webseite
meta:Editor#editor#Editor
Landeseinstellung (Bundes - Feiertag)#1#Landeseinstellung f&uuml;r den Bundes - Feiertag
````

**Um auf eine Variable zuzugreifen, schreibt man: ````$_settings->_array[3][1]```` (Setting 3, Wert)**

Neu wird es in eine XML Datei gepackt und pro Element gibt es dann verschiedene Attribute:
````
<xml>
<settings>
  <setting id="Title der Webseite" type="text" value="SMALL - Time, Zeiterfassung / Digitale Stempeluhr" beschreibung="Title der Webseite"/>
 <setting id="meta:Author" type="text" value="IT-Master GmbH" beschreibung="Author der Webseite"/>
 <setting id="meta:Editor" type="text" value="editor" beschreibung="Editor"/>
 <setting id="Landeseinstellung (Bundes - Feiertag)" type="option" value="0" options="Switzerland,Germany,Austria,Lichtenstein" beschreibung="Landeseinstellung für den Bundes - Feiertag"/>
</settings>
</xml>
````
Dank diesem System, kann es fast gleich wie eine Text-Datei eingelesen werden und hat der Vorteil, dass es einfacher erweitert werden kann.
Mit dem Attribut type gibt man an ob es eine Auswahlliste mit index 0 ist oder ein Text.

**Um auf eine Variable zuzugreifen, schreibt man: ````$_settings->_array['Landeseinstellung (Bundes - Feiertag)']['value']```` (Einstellung 'Landeseinstellung', Wert)**


