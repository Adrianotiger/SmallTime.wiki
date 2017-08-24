### V 0.9.016a
- Feiertage werden nicht mehr pro Benutzer eingestellt, sondern unter Einstellungen. Das Risiko, dass ein Mitarbeiter ausgeschlossen wird, reduziert sich somit. Wenn die Firma am 25.Dezember geschlossen ist, sollten alle Mitarbeiter feiern, nicht nur welche.
- [ChipDrive](http://chipdrive.de/)-Dateien können importiert werden (RFID ist die Personennummer)

### V 0.9.016b
- Rapporte wurden mit dezimale Zeiten ausgedruckt. Ist üblich, doch bei 5-10 Mitarbeiter, mögen die meisten die Uhrzeit sehen und nicht umrechnen
- Neu, kann unter Einstellungen gewählt werden, ob die Zeiten Dezimal oder im Zeit-Format dargestellt werden sollen.

### V 0.9.016c
- Hab angefangen die Dateien mit XML einzulesen und das Format so ähnlich wie Möglich am Original-Format behalten (Programmieraufwand geringer)
- Users.txt ist jetzt Users.xml, siehe [XML Formate](https://github.com/Adrianotiger/SmallTime/wiki/XML-Formate)

### V 0.9.016d
- users, group und settings sind jetzt als XML Dateien gespeichert. Neue Elemente können somit einfacher gespeichert werden.
- Falls Benutzer 2 und 3 Administratoren waren und Benutzer 3 gelöscht worden ist, ist Benutzer 4 automatisch Administrator geworden. Neu bekommt jeder Benutzer eine Eindeutige Nummer, somit bleibt ein Benutzer in seiner Gruppe wenn ein anderen Mitarbeiter gelöscht wird
- Zeit kann in Rapporte auch als Zeit-Format dargestellt werden (z.B. 15:45 anstatt 15.75)

### V 0.9.016e
- Absenzen sind jetzt Global und nicht mehr pro Benutzer (gleich wie Feiertage), kann unter "Setting" eingestellt werden
- Chipdrive import verbessert
- Kleine Verbesserungen und bugs behoben bei Einstellungen und Zeit-Formate in den Rapporte
- Erfasste Zeiten werden *auch* als XML gespeichert. Vorteil: in Zukunft können auch Projekt-Nr und weitere Infos dazu gespeichert werden.
- BUG: Falls ein aktueller Benutzer gelöscht worden ist, konnte es zu viele PHP-Warning kommen da es in der _SESSION noch vorhanden war
