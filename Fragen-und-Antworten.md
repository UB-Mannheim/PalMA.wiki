Fragen und Antworten (deutsch)
==============================

## Wie sicher ist PalMA?

PalMA wurde für den Einsatz in einem Intranet entwickelt, nicht für Rechnernetze mit direktem Zugang aus dem Internet. Ein typisches Umfeld ist das Campus-Netzwerk einer Universität, in dem Benutzer nur nach Anmeldung (über WLAN) Zugang haben. Jede unzulässige Nutzung könnte in einem derartigen Netzwerk über Protokolldateien und IP-Adresse einer Person oder einem festen Arbeitsplatz zugeordnet werden. Trotzdem versuchen wir, PalMA möglichst sicher zu programmieren. Beispielsweise wird der direkte Zugriff auf die Datenbank oder das Upload-Verzeichnis unterbunden, wenn der Webserver so konfiguriert ist, dass er die Datei .htaccess auswertet.

## Die Desktopfreigabe nutzt nur einen kleinen Teil des PalMA-Monitors.
Die Desktopfreigabe wird zunächst mit der Originalauflösung angezeigt.
Im Extremfall eines kleinen Netbooks wären das 1024 x 600 Pixel,
was auf dem PalMA-Monitor, der in der Regel mit FullHD = 1920 x 1080
arbeitet, etwas verloren aussieht.
Noch krasser wäre der Unterschied bei einem PalMA-Monitor mit
4K-Auflösung = 3840 x 2160.

Optimal werden Notebooks mit FullHD (die es immer öfter gibt) auf einem
PalMA-Monitor mit FullHD angezeigt: beide Auflösungen sind identisch,
die Freigabe füllt also den ganzen Bildschirm.

Für alle anderen Fälle hilft die Zoomfunktion in der erweiterten
Steuerung. Damit lässt sich die Desktopfreigabe zumindest angenähert auf
die richtige Größe bringen. Allerdings werden Änderungen der Anzeige
dabei etwas verlangsamt angezeigt, da das Bild noch skaliert werden
muss. Insbesondere MAC-Benutzer mit neueren MacBooks können alternativ
die Auflösung ihres Bildschirms verändern, was auch zu besseren
Ergebnissen führt.


## Die PalMA-Station startet sporadisch nicht oder ist plötzlich nicht mehr ansprechbar.
Mit schneller Hardware (bei uns Intel NUC) kann es vorkommen, dass der normalerweise installierte N