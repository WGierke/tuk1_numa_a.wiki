## Table and Col creation und deren Verteilung
- Methode zur Datengenerierung implementieren (Anforderung: Reproduzierbar)
- --> On the fly (for the beginning): Params für die Datengenerierung und in Export festhalten

Ansprechpartner: Niklas Hoffmann

## Mehrere Cols scannen und projecten können
Ansprechpartner: Lawrence Benson

## Data plotten, konkrete Datenauswertung und Ursache der Resultate / Geforderte Benchmarks
Ansprechpartner: Willi Gierke, Robert Stark

### Local vs Remote
Minimum table setup: 100Cols, 1Mio. Entries

Sequential cols: access 1, 2, 4, 8 cols
Random rows:     access 10, 100, 1000 rows

Bonus: more table entries
Keep cache in mind (keep it big enough)