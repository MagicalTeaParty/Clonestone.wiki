
Was wird benötigt?

Zunächst einmal wird ein funktionierendes MVC-Projekt benötigt. 
Dann verwenden wir Visual Studio 2015 und ein IIS-7 muss installiert sein.
ASP.Net ist ebenso Grundvoraussetzung. Frei zum Herunterladen auf->
https://www.asp.net/downloads

Der IIS wird über die Systemsteuerung unter „Programme hinzufügen“ hinzugefügt (siehe Foto)
bzw. ab Windows 8 auf „Windows Features aktivieren oder deaktivieren“.
Weiters wird mindestens das .Net in der Version 4 benötigt (höher bzw. aktuelleres ist immer besser).
Den Offlininstaller finden sie hier: https://www.microsoft.com/de-DE/download/details.aspx?id=48137

![IIS-Installation](https://cloud.githubusercontent.com/assets/19686547/20298408/069258ba-ab16-11e6-92a8-73ccb24cbd7a.png)

Dann starten wir den IIS-Manager erweitern den Punkt Server und dann auf Applikations-Pool und wählen dort den „DefaultAppPool“ aus.
Im ApplicationPool Menü, klicken wir auf DefaultAppPool und dann auf Standardeinstellungen.

![IIS-ApplicationPool](https://cloud.githubusercontent.com/assets/19686547/20298406/06911428-ab16-11e6-9f2b-c26e1548e68c.png)

Dort wählen wir unser .NET Framework aus.
![Auswahl des Frameworks]( https://cloud.githubusercontent.com/assets/19686547/20298407/069182fa-ab16-11e6-81ff-fa8a9c941065.png)

Dann starten wir Visual Studio.
Im Visual Studio laden wir unser Projekt und klicken mit einen rechtsklick auf unser Projekt und wählen den Punkt „veröffentlichen“.

Dann weiter im Menü auf Benutzerdefiniert und geben dort einen Namen an.
Jetzt in der Veröffentlichungsmethode auf Dateisystem.

Im Ziel müssen wir noch den Pfad wo unser Projekt liegen wird angeben.
Mit „Weiter“ kommen wir noch auf die Methode wie unser Projekt veröffentlich werden soll-> Final „Release“ oder eben „Debug“.
Es erscheint noch einmal eine kurze Übersicht wo man das Projekt „released“ und diese muss man bestätigen.



