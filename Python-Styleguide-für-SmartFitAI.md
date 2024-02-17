## Einführung
Der SmartFitAI Python Styleguide soll eine konsistente Codebasis und eine leicht verständliche Schreibweise des Codes gewährleisten. Wir halten uns größtenteils an [PEP 8](https://www.python.org/dev/peps/pep-0008/), den Python Styleguide, und ergänzen ihn um einige projektspezifische Regeln.

## Code-Layout

### Einrückung
Verwende 4 Leerzeichen pro Einrückungsebene.

### Zeilenlänge
Halte deine Zeilen auf maximal 79 Zeichen begrenzt, um die Lesbarkeit zu erhöhen und den Code in zwei Seiten nebeneinander auf einem Standardbildschirm anzeigen zu können.

### Importe
Importe sollten immer am Anfang der Datei stehen, in einzelnen Zeilen und gruppiert in folgender Reihenfolge:

1. Standardbibliotheken
2. Drittanbieter-Bibliotheken
3. Lokale Anwendungs-/Bibliotheks-spezifische Importe

Innerhalb jeder Gruppe sollten die Importe alphabetisch sortiert werden.

## Whitespace in Ausdrücken und Anweisungen

Vermeide unnötige Leerzeichen in den folgenden Situationen:

- Unmittelbar innerhalb von Klammern, Klammern oder Klammern.
- Unmittelbar vor einem Komma, Semikolon oder Doppelpunkt.
- Mehr als ein Leerzeichen um einen Zuweisungsoperator (oder ein anderes), um die Priorität zu setzen.

## Kommentare

Kommentare sollten klar, präzise und hilfreich sein. Sie sind in Englisch zu schreiben und sollten dazu dienen, den Code zu klären, indem sie Absichten, Komplexität oder wichtige Details erklären.

- **Blockkommentare**: Nutze Blockkommentare für Erklärungen von Codeblöcken und mehrzeilige Beschreibungen. Sie sollten mit einem `#` und einem einzelnen Leerzeichen beginnen.
- **Inline-Kommentare**: Benutze sie sparsam und nur, wenn sie den Code klarer machen.

## Benennungskonventionen

- **Klassen**: CamelCase mit der ersten Großbuchstaben, z.B. `MyClass`.
- **Funktionen**: Kleinbuchstaben mit Wörtern durch Unterstriche getrennt, z.B. `my_function`.
- **Variablen**: Kleinbuchstaben mit Wörtern durch Unterstriche getrennt, z.B. `my_variable`.
- **Konstanten**: Großbuchstaben mit Wörtern durch Unterstriche getrennt, z.B. `MY_CONSTANT`.

## Programmierempfehlungen

- "Flat is better than nested": Vermeide zu tief geschachtelten Code, wenn eine flachere Alternative existiert.
- "Sparse is better than dense": Vermeide das Zusammendrängen von Code; lass Raum für das Auge zum Lesen und das Gehirn zum Verstehen.
- Verwende List Comprehensions und Generator Expressions für einfache Fälle.
- Code sollte selbsterklärend sein, wenn möglich. Großzügiges Kommentieren ist erwünscht, wenn es zur Klarheit beiträgt.

## Git Commit-Nachrichten

- Benutze die Gegenwart, nicht die Vergangenheit (z.B. "Add feature" nicht "Added feature").
- Die erste Zeile sollte nicht länger als 50 Zeichen sein und das Wichtigste über den Commit aussagen.
- Füge eine detaillierte Beschreibung im Body des Commits hinzu, wenn notwendig.