Die Konfigurationsdatei von b1gMailServer heißt `b1gmailserver.cfg` und ist im Verzeichnis `/opt/b1gmailserver` (Linux) bzw. im b1gMailServer-Installationsverzeichnis (Windows) zu finden.

Neben den MySQL-Zugangsdaten kann diese noch weitere Einstellungen enthalten.

# Konfigurations-Variablen 

Anbei finden Sie eine Liste möglicher Einstellungsparameter.

*    **mysql_host** (Pflichtfeld)  
Enthält den MySQL-Server-Hostnamen.
*    **mysql_user** (Pflichtfeld)  
Enthält den MySQL-Server-Benutzernamen.
*    **mysql_pass** (Pflichtfeld)  
Enthält das MySQL-Server-Passwort.
*    **mysql_db** (Pflichtfeld)  
Enthält den MySQL-Server-Datenbanknamen.
*    **mysql_sock** (optional)  
Enthält den Pfad zum MySQL-Socket.
*    **queue_dir** (optional (Linux) / Pflichtfeld (Windows))  
Enthält den Pfad zum Speicherordner für die E-Mail-Warteschlange. Muss durch den b1gMailServer-Prozess beschreibbar sein.
*    **disable_iplog** (optional)  
Kann auf "1" gesetzt werden, um jegliche IP-Logging-Funktionen zu deaktivieren. Achtung: Funktionen, welche die IP-Adresse des Users speichern müssen, z.B. Greylist, funktionieren dann nicht mehr.
*    **logfile** (optional)  
Ist diese Einstellung gesetzt, werden b1gMailServer-Log-Einträge in die angegebene Datei und nicht in der Datenbank gespeichert.
*   **user** (optional, nur Linux)  
Benutzer, unter dem die b1gMailServer-Prozesse laufen sollen.
*   **group** (optional, nur Linux)  
Gruppe, unter der die b1gMailServer-Prozesse laufen sollen.
*   **client_addr** (optional)  
IP-Adresse, die für ausgehende Verbindungen (z.B. von b1gMailServer während der E-Mail-Auslieferung angestoßene SMTP-Sitzungen) verwendet werden soll. (Sinnvoll für Server, die mehrere IP-Adressen haben.)
*   **queue_workers** (optional)  
Anzahl der Worker-Prozesse des Queue-Dienstes.
