Welcome to the PalMA wiki!
==========================

FAQ English
-----------

FAQ German
----------

###PalMA zeigt nur ein Fenster mit einer URL.
Dann ist eine ältere Version des Browsers `dwb` installiert.
Ein Fehler, der erst in neueren Versionen behoben ist, bewirkt,
dass eine Instanz des Programms kein zweites Fenster mit einer
neuen URL laden kann.

Abhilfe: In der Konfigurationsdatei `settings/dwb/settings` eine Zeile mit `single-instance=false` ergänzen, dann umgeht man dieses Problem und jedes Fenster nutzt eine eigene Programminstanz. 

###Wie kann man in der screensaver.php je nach palma*png unterschiedliche Positionen für den QR Code festlegen?

Die Datei `theme/ub-mannheim/lc/screensaver.php` lädt zwei Bilder im HTML-Body.
Davon ist aber nur eines sichtbar. Jedes Bild hat eine eigene Id, bei uns "Variant1" und "Variant2".
Auch der QR-Code hat eine Id "QR-Code". Damit kann man über CSS die Position festlegen:

    #Variant2 #QR-Code {
        top: 22%;
    }

Das legt die vertikale Position des QR-Codes für Bild 2 ("Variant2") fest.
Im Code sieht man, dass wir CSS für bis zu 5 Bilder schon ausprobiert hatten.
Für die Anzeige der URL wird die Position ähnlich festgelegt.

Alternativ könnte man natürlich auch das Screensaver-Bild per HTML-Code
aus einzelnen Text- und Grafikelementen aufbauen -
das erleichtert die Positionierung von QR-Code und URL sehr.
