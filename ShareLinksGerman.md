# Mehr Informationen zum Teilen von Kommentaren als Links
## Um was geht es?
Kommentare von GCComment lassen sich als Links teilen. Zum Beispiel mit ![image](https://cloud.githubusercontent.com/assets/5115160/8509068/a0ac5818-228e-11e5-96ca-bc20b5f6a8a2.png) oder ![image](https://cloud.githubusercontent.com/assets/5115160/8509070/d39e8804-228e-11e5-805b-0b348b460992.png).

Dieses Links lassen sich dann einfach weitergeben und wieder in ein GCComment importieren oder auch ohne GCComment im Browser ansehen.

## Wie sieht so ein Link aus?
[http://gcc.lukeiam.de#gcc77f77058034820de51e1](http://gcc.lukeiam.de#gcc77f77058034820de51e1)

## Wie wird ein geteilter Kommentar gespeichert?
Der Kommentar wird zu [GitHubs Gist](https://gist.github.com) Dienst hochgeladen.
Allerdings wird der Kommentar nicht öffentlich geteilt, sondern als anonymer und geheimer Gist abgelegt.
GCComment erhält dann eine zufällig generierte ID unter welcher der Gist zu finden ist und generiert daraus einen Link.

Das heißt, der Kommentar kann nur von Personen abgerufen werden, welche den Link oder die darin enthaltene ID kennen.

Allerdings kann dieser Gist nicht mehr gelöscht werden. Dies sollte beachtet werden, wenn Links weitergeben und geteilt werden.

## Warum lässt sich ein Kommentar nicht mehr löschen?
Da das Teilen bei GCComment keinen GitHub-Account benötigt, können die Kommentardaten nur als anonyme Gists abgelegt werden.
Diese können nicht gelöscht werden.

## Was ist [gcc.lukeiam.de](http://gcc.lukeiam.de) ?
Unter [gcc.lukeiam.de](http://gcc.lukeiam.de) findet sich eine Seite welche geteilte Kommentare einfach im Browser anzeigen kann (es wird kein GCComment benötigt).

## Welche Daten speichert [gcc.lukeiam.de](http://gcc.lukeiam.de) ?
[gcc.lukeiam.de](http://gcc.lukeiam.de) ist eine statische Seite und kann daher weder die Kommentare noch die Links zu diesen speichern.

## Wie kann die Webseite dann die Daten anzeigen?
Die ID des Kommentars wird als [Anker](https://de.wikipedia.org/wiki/Anker_(HTML)) übergeben und wird in der Regel nicht an den Server übermittelt. Wenn die Seite geladen ist, liest der Browser den Anker aus und lädt den benötigten Gist mit den Daten und zeigt diese dann an.