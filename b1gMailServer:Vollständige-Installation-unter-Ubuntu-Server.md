Die folgende Seite beschreibt, wie man b1gMailServer und b1gMail auf empfohlene Art und Weise auf einem dedizierten Ubuntu-Server installiert. Im Beispiel wird Ubuntu Server 16.04 in Minimalvariante verwendet auf einer Hetzner-Cloud-Instanz.

# Schritt 1: Domain/DNS vorbereiten 

Falls noch nicht geschehen, muss die Domain vorbereitet werden. Es handelt sich hier nur um Empfehlungen.

1. Domain so konfigurieren, dass A-Records für _domain.xy._, _mail.domain.xy._ und _www.domain.xy._ auf den Server zeigen.
1. MX-Record anlegen, falls noch nicht vorhanden: _domain.xy. IN MX 10 mail.domain.xy._
1. Reverse-DNS des Servers beim Server-Provider einstellen auf _mail.domain.xy_

# Schritt 2: Server vorbereiten 

Im Folgenden werden benötigte Pakete auf dem Server installiert.

1. Deutsches locale aktivieren:
   1. Datei _/etc/locale.gen_ mit einem Texteditor öffnen
   1. Zeilen 
   ```
   # de_DE ISO-8859-1
   # de_DE.UTF-8 UTF-8
   ```
   suchen und das Kommentarzeichen _#_ entfernen
   1. Locales neu generieren:
   `locale-gen`
1. Apache, PHP, MySQL, xinetd und Tools installieren:
   ```
   apt-get update
   apt-get install apache2 libapache2-mod-php php-mysqli php-gd php-xml \
         php-intl php-sqlite3 php-pdo-sqlite php-opcache php-mbstring \
         php-iconv php-bz2 php-cli mysql-server xinetd zip unzip</pre>Auf Anfrage ein Root-Passwort für MySQL vergeben und merken (wird später benötigt).
   ```
1. Sicherstellen, dass Dienste automatisch starten:
   ```
   systemctl enable xinetd
   systemctl enable apache2
   systemctl enable mysql
   ```
1. Apache einmalig neu starten um sicherzustellen, dass alle PHP-Module geladen sind:
`systemctl restart apache2`

Zwischen-Check: Auf http://(server-ip)/ sollte man nun die Ubuntu Default Page sehen können.

# Schritt 3: MySQL vorbereiten 

Im Folgenden werden Nutzer und Datenbank für b1gMail angelegt.

1. MySQL-Konsole aufrufen: `mysql -uroot -p`.   
   Auf Anfrage das MySQL-Root-Passwort eingeben.
1. b1gMail-Datenbank erstellen: `CREATE DATABASE b1gmail;`  
1. b1gMail-User anlegen und Rechte zuteilen: `GRANT ALL ON b1gmail.* TO b1gmail@localhost IDENTIFIED BY 'password';`.  
   Dabei _password_ durch ein selbst gewähltes Passwort (z.B. zufällig generiert) ersetzen und das Passwort merken.
1. Rechte anwenden und MySQL-Konsole beenden:
```
FLUSH PRIVILEGES;
quit;
```

# Schritt 4: b1gMail installieren 

Im Folgenden wird das b1gMail-Web-Interface installiert.

1. Apache-Default-Seite entfernen: `rm /var/www/html/index.html`
1. b1gMail herunterladen, entpacken und den Inhalt des _upload_-Ordners den Server nach _/var/www/html/_ kopieren.
1. Rechte setzen: `chown -R www-data:www-data /var/www/html/*`
1. Im Web-Browser http://(server-ip)/ bzw. http://(server-domain)/ aufrufen. Man sollte nun den b1gMail-Installationsassistenten sehen. Den Anweisungen folgen, dabei folgendes beachten:
   * MySQL-Login: Server _localhost_, User _b1gmail_, Datenbank _b1gmail_, Passwort wie im _GRANT ALL ..._-Befehl oben festgelegt)
   * Empfangs-Methode: b1gMailServer oder Pipe-/Transportmap-Gateway
   * Versand-Methode: SMTP, SMTP-Server: _localhost_
1. Nach fertiggestellter Installation sollte man b1gMail und den Admin-Bereich aufrufen können.
1. _setup_-Ordner entfernen: `rm -r /var/www/html/setup/`

# Schritt 5: b1gMailServer Admin-Plugin installieren 

1. b1gMailServer im Kundencenter herunterladen (i.d.R. Linux, x86_64) und entpacken.
1. In den b1gMail-Adminbereich einloggen.
1. Nach _Plugins_ - _Plugins_ wechseln und Tab _Installieren_ auswählen.
1. b1gMailServer-Admin-Plugin (.bmplugin-Datei aus heruntergeladenem b1gMailServer-ZIP-Archiv) auswählen und _Installieren_ klicken, dann mit _Installieren_ bestätigen.

Zwischen-Check: Menüpunkt _Plugins_ - _b1gMailServer_ sollte nun sichtbar sein.

# Schritt 6: b1gMailServer installieren 

1. .run-Datei aus entpacktem b1gMailServer-ZIP-Archiv auf den Server kopieren, z.B. nach _/root_.
1. Datei ausführbar machen und starten:
```
chmod +x /root/b1gmailserver-*.run
/root/b1gmailserver-*.run
```
1. Sprachauswahl mit Enter-Taste quittieren.
1. Nun sieht man eine Meldung mit HTTP-Adresse zum Setup sowie Logininformationen. Die angegeben HTTP-Adresse aufrufen und mit den Zugangsdaten legitimieren.
1. Setup-Anweisungen folgen:
   1. Häkchen bei allen Komponenten gesetzt lassen und Standard-Einstellungen für Interface und Port belassen. _Verfügbar_-Spalte sollte nur grüne Häkchen enthalten. Weiter.
   1. MySQL-Login eingeben: Server _localhost_, User _b1gmail_, Datenbank _b1gmail_, Passwort wie bei b1gMail-Setup, Socket-Pfad leeer lassen. Weiter.
   1. Benutzer-Name und Gruppe sollte automatisch erkannt worden sein (jeweils _www-data_). Weiter.
   1. Zusammenfassung mit _Installieren_ bestätigen.
1. Nach erfolgter Installation xinetd neu starten: `systemctl restart xinetd`

Zwischen-Check: Im Adminbereich unter _Plugins_ - _b1gMailServer_ sollte nun ein grünes Häkchen beim Warteschleifen-Dienst stehen.

# Schritt 7: Empfohlene Einstellungen 

* _Einstellungen_ - _Allgemein_: _Hostname_ prüfen und ggf. korrigieren. Der hier angegebene Hostname sollte dringend dem Reverse-DNS-Hostnamen des Servers entsprechen und eindeutig zurück auf die Server-IP auflösen. In unserem Beispiel wäre das _mail.domain.xy_. Nach Änderung den Warteschleifendienst neu starten:
`/etc/init.d/bms-queue restart`
* _Benutzer & Gruppen_ - _Gruppen_: Standard-Gruppe editieren und POP3, IMAP und SMTP nach Belieben aktivieren
* _Einstellungen_ - _Toolbox_: Toolbox-Version erstellen und freigeben. (Falls gewünscht.)
* _Plugins_ - _b1gMailServer_ - _SMTP_ - _Verbindungs-Verzögerung_: 1 Sekunde.

# Kurz-Test 

* Mails von außen (z.B. Google Mail) an b1gMail-Accounts sollten eingehen.
* Mails von innen nach innen (b1gMail-Account an b1gMail-Account) sollten korrekt versendet werden und eingehen.
* Mails von innen nach außen (b1gMail-Account an z.B. Google Mail) sollten korrekt versendet werden und eingehen.
* Falls in den Gruppeneinstellungen erlaubt, sollten IMAP/POP3/SMTP mit externem Mail-Client funktionieren.

# Weiterführendes (optional) 

* Anleitung zur optionalen Aktivierung des [[TLS-Supports|b1gMailServer:TLS-Konfiguration]] zum verschlüsseltem Zugriff per POP3/IMAP/SMTP
* Anleitung zur optionalen Aktivierung von [[DNSSEC/DANE|b1gMailServer:DNSSEC/DANE]]
* Anleitung zur optionalen Einrichtung von [[Autodiscover und Autoconfig|b1gMailServer:Autodiscover_und_Autoconfig]] zur vereinfachten Einrichtung von E-Mail-Accounts in Clients wie Outlook und Thunderbird
* Anleitung zur optionalen Integration von [[OpenDKIM|b1gMailServer:OpenDKIM-Integration]] zwecks Aktivierung von DKIM-Support
* Anleitung zur optionalen Integration von Anti-Virus-Software: [[BitDefender Security for Mail Servers|b1gMailServer:BitDefender-Integration]]