# 1 · Kartenabrechnung gegen Belege abgleichen

Lade Deine Kartenabrechnung hoch (PDF oder CSV) und, wenn Du sie schon hast, die Belege des Monats.

## Prompt 1 · Was fehlt?

```
Hier ist meine Kreditkartenabrechnung für [Monat].
Mach mir eine Tabelle mit einer Zeile je Buchung:
Datum · Händler wie auf der Karte · Betrag · Beleg in den hochgeladenen Dateien gefunden (ja/nein/unklar) · wo ich den Beleg vermutlich finde.

Regeln:
- Rechne keine Summen selbst aus. Wenn ich eine Summe brauche, schreib die Formel für die Tabelle.
- Wenn Du unsicher bist, schreib „unklar“ und warum. Rate nicht.
- Ohne hochgeladene Belege ist die Antwort „unklar“.
```

## Prompt 2 · Belege zuordnen

```
Hier sind die Belege zum selben Monat. Ordne einen Beleg nur dann einer Kartenbuchung zu, wenn Händler, Betrag, Währung und Datum eindeutig passen.

Beachte:
- Händlernamen können auf Karte und Rechnung verschieden sein. Nutze meine Anbieter-Liste (anbieter-liste.csv), wenn ich sie mitgebe.
- Manche Rechnungen tragen das Datum, an dem ich sie heruntergeladen habe, nicht das Datum der Leistung. Such das Leistungsdatum im ganzen Beleg.
- Restaurantbelege: Der Kartenbetrag kann wegen Trinkgeld höher sein. Passen Datum und Name und ist der Kartenbetrag höher, markiere es als Prüffall mit beiden Beträgen. Die Abweichung rechnet die Tabelle. Ungleiche Beträge sind nie ein sicherer Treffer.
- Ein Beleg, den Du nur über ein einzelnes Suchwort gefunden hast, gilt erst als Treffer, wenn auch Betrag oder Rechnungsnummer passen.

Mehrere passende Belege, Sammelzahlungen oder Fremdwährung: als Prüffall markieren, nicht zuordnen.

Am Ende vier Listen: zugeordnet · Prüffall · Buchung ohne Beleg · Beleg ohne Buchung.
```

## Prompt 3 · Für das Steuerbüro

```
Schreib mir eine kurze Nachricht an mein Steuerbüro: 3 bis 6 Zeilen, welche Belege fehlen und dass ich sie bis [Datum] nachreiche.
Keine Prosa, keine Erklärungen zum Vorgehen.
```

Privat oder geschäftlich entscheidest Du, nicht der Beleg. Die Nachricht schickst Du selbst.
