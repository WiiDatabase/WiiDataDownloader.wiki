WDD unterstützt das Setzen von Optionen. In der Pre-Alpha sind nicht viele Optionen verfügbar, aber es werden immer mehr.

Die Optionen werden in der "_Optionen.bat_" im _temp\_ Verzeichnis als einfache Variablen gespeichert und beim Start geladen (genauer: vor dem Update-Check). Die Optionen werden folgendermaßen gesetzt: "_set VARIABLE=OPTION_".

## skipchecks
Es ist möglich, die Checks (Update- + Online-Check) abzuschalten. Dies sollte aber nicht produktiv genutzt werden, da dies einige unerwünschte Nebenwirkungen mit sich bringen kann. Besonders die Download-Komponente wird oft aktualisiert und es kann bei Nicht-Aktualisierung zu Fehlern kommen. Bitte melde nur Fehler, wenn du die jeweils aktuelle Version von WDD und der Download-Komponente nutzt! Füge dazu in die Optionen.bat folgendes ein:

`set skipchecks=1`