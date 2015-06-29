# ALKIS-Recherche für [Polymap4](http://github.com/Polymap4) #

## Oberfläche ##

Die Oberfläche ist **einfach** und **konzentriert** auf den Umgang mit den eigentlichen Daten. Auf der Startseite kann nach der Anmeldung die Suche entweder im **Volltext** oder **Formular** durchgeführt werden. Die Ergebnisse werden sofort als Tabelle angezeigt. Die Details für ein Flurstück werden auf der nächsten Seite angezeigt. Alle Informationen auf einer Seite, die Daten der einzelnen Besitzer können **aufgeklappt** werden. Wenn genügend Platz auf dem Bildschirm vorhanden ist, dann wird die Detailansicht **neben** der Ergebnistabelle angezeigt. Die Suche bleibt dadurch weiterhin sichtbar und bedienbar! Auf **mobilen Endgeräten** wird, wie gewohnt, jeweils nur eine Seite angezeigt.

## Volltextsuche ##

Die Volltextsuche wird über das **Suchfeld** oben rechts bedient. Im Volltext-Index werden die Inhalte praktisch aller Felder eines Flurstückes erfasst, inklusive Zahlen. Groß/Kleinschreibung wird nicht unterschieden. Man kann also einfach "lostippen". Wenn ein Wortanfang in der Datenbank gefunden wird, dann werden **Vorschläge für mögliche Vervollständigungen** des angefangen Wortes angezeigt. Zur Auswahl eines Vorschlages können einfach die Cursor-Tasten benutzt werden. Die Auswahl wird mit Enter bestätigt. Danach startet die Suche. Um die Ergebnismenge weiter einzuschränken, kann einfach das nächste Wort eingegeben werden. Auch dieses wird automatisch vervollständigt. Die **Reihenfolge** der Worte ist egal. Die **Anzahl der gefundenen Ergebnisse** wird oben im Titel der Seite angezeigt.

Die **Vervollständigung** startet nach ca. 1 Sekunde. Man muss darauf nicht warten. Wenn man die Schreibweise des Wortes genau kennt, dann kann man die Suche auch **direkt mit Enter starten**. Worte müssen aber **vollständig** geschrieben werden. Teilworte werden nicht gefunden. Wenn man sich bei der Schreibweise nicht sicher ist, dann kann die Vervollständigung zu Hilfe genommmen werden, da hier nur die erlaubten Worte angezeigt werden.

Alle Zeichenketten werden in Worte **"zerhackt"**. So wird die Gemeinde "Zahna-Elster" in die Worte "Zahna" und "Elster" gertrennt. Dadurch kann auch einzeln nach "Elster" gesucht werden. Dasselbe trifft auch für Straßennamen und zusammengesetzte Firmen und Nachnamen zu.

#### Beispiele für Suchanfragen:####

Die folgenden Suchanfragen sind möglich:

  * Jana Elster
  * Jana Zahna Elster
  * Zahna Elster Jana

Die erste Suche liefert dabei ein paar Treffer mehr, da "Elster" auch einzeln (ohne Zahna) auftritt. Bei der praktische Bedienung würde man dann die Suche weiter einschränken.

## Suchformular ##

Im Suchformular können Zeichketten getrennt in den **einzelnen Felder** eines Flurstückes gesucht werden. Das Suchformular wird durch den entsprechenden Knopf oben links **eingeblendet**. Da die Suche hier nicht im Volltextindex erfolgt ist die Bedienung nicht ganz so komfortabel. **Groß/Kleinschreibung** muss beachtet werden. Eine automatische Vervollständigung erfolgt nicht. die eingegebene Zeichen kette muss exakt so in den Daten vorhanden sein, dabei werden Wortgrenzen nicht beachtet.

## Suchergebnisse ##

Es werden nicht mehr als 1000 Ergebnisse einer Suche angezeigt (>=1000). Die Ergebnistabelle kann nach Gemarkung und Zähler/Nenner sortiert werden.
 
## Konfiguration ##

#### Startparameter ####

  * -D*org.polymap.alkis.maxResults* (1000): Anzahl der maximal gelieferten Ergebnisse einer Suche
  * -D*org.polymap.alkis.threads* (8): Anzahl der Threads bei der Aktualisierung des Volltextindex
  * -D*org.polymap.alkis.sleepMillis* (100): Wartezeit für den Thread-Pool bei der Aktualisierung des Volltextindex
