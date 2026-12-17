# 2 · Monatszahlen prüfen, bevor jemand sie interpretiert

Für den Monatsbericht kommen Zahlen aus mehreren Dateien: Umsatz, Kunden, Budget, Bilanz.
Viele Fehler stecken nicht in der Rechnung, sondern in den Dateien.

## Prompt 1 · Erst ansehen, nichts ändern

```
Sieh Dir die hochgeladenen Dateien an. Ändere und importiere noch nichts.
Für jede Datei eine Zeile: was drinsteht, welche Spalte den Kunden kennzeichnet, wie Beträge gespeichert sind, welchen Zeitraum sie abdeckt.

Such ausdrücklich nach:
- Summenzeilen mitten in den Daten
- derselben Spalte unter verschiedenen Namen
- Zahlen, die als Text gespeichert sind
- Dateien, die nicht in den Monatsbericht gehören
```

## Prompt 2 · Verknüpfen über Nummern, nie über Namen

```
Verknüpfe Kundenstamm und Umsatzdaten immer über die Kundennummer, nie über den Kundennamen. Liste doppelte und leere Kundennummern sowie Umsätze ohne Treffer im Stamm. Kläre diese Fälle vor der Auswertung.
Zähl nicht selbst: Gib mir Formeln für die Anzahl Kunden im Stamm und die Anzahl Kunden, die im Monat tatsächlich etwas gekauft haben.
Fehlt ein Wert, melde es. Füll nichts mit Null auf.
```

## Prompt 3 · Hat sich eine alte Zahl still geändert?

```
Vergleiche die Zahlen des Vormonats, die in den neuen Dateien noch einmal vorkommen, mit den Zahlen, die wir letzten Monat berichtet haben, bei gleichem Zeitraum und gleicher Definition. Fehlt der Vormonatsbericht, melde das.
Liste jede Abweichung mit beiden Werten.
Gibt es eine Abweichung, markiere das Ergebnis als offen, bis ein Mensch entschieden hat, welche Zahl gilt.
```

## Prompt 4 · Ein Prüfer, der unabhängig ist

Starte dafür einen neuen Chat und lade nur die Rohdateien hoch.

```
Prüfe als unabhängiger Prüfer. Du kennst nur die Rohdateien, keine bisherigen Auswertungen.
Ermittle den Gesamtumsatz auf einem zweiten, unabhängigen Weg. Rechne nicht selbst: Gib beide Berechnungen als Formeln für die Tabelle aus, damit ich beide Zahlen und die Differenz sehe.
Korrigier nichts still. Du berichtest an mich, nicht an den, der die Zahlen erstellt hat.
```

Eine Zahl, die sich still ändert, ist kein Datenproblem. Sie ist der Anfang eines Vertrauensproblems.
