# PETL Tutorial

## Vorstellung ETL

Der ETL-Prozess oder auch **E**xtract-**T**ransform-**L**oad-Prozess beschreibt einen Prozess, um Daten aus mehreren Quellen in einer Zieldatenbank zusammenzuführen. Dabei wird nicht nur der Ort der Datenspeicherung vereinheitlicht, sondern potenziell auch das Datenschema angepasst, um die spätere Weiterverarbeitung zu vereinfachen.

Der Prozess besteht aus den drei Schritten:
1. Extract: Die Daten aus den ursprünglichen Quellen auslesen.
2. Transform: Die Daten in ein vorher festgelegtes Schema zu übernehmen und Daten minderer Qualität anreichern oder entfernen.
3. Load: Die Daten in die neue Datenbank einspielen.

### Der Extract Schritt

Während des Extract Schritts werden die Daten aus den ursprünglichen Quellen extrahiert. Dabei können sowohl Daten aus strukturierten Dateiformaten wie JSON und CSV ausgelesen werden, als auch Daten, die schon in einer Datenbank vorhanden sind.

### Der Transform Schritt

Der Transform Schritt besteht vorwiegend aus dem Überführen der Daten aus einem alten Schema in das Zielschema. Operationen, die hierbei in den anderen Abschlussprojekten ausgeführt wurden, sind untern anderem:
- Werte aus einer textualen Repräsentation in eine maschinenlesbare zu Überführen (z.B. ein Datum parsen)
- Daten mit weiteren Informationen anreichern (z.B. Alter aus Geburts- & Todesdatum berechnen)
- Spalten umbenennen oder löschen
- Duplikate entfernen
- Datensätze mit geringer Qualität/fehlenden Datenpunkten entfernen (z.B. Daten mit `null` Werten in kritischen Spalten)
- Gleiche Daten aus mehreren Datenquellen zusammenführen (z.B. Patienten aus verschiedenen Quellen aggregieren)
- Kodieren von Freitextwerten in standardisierte Werte (z.B. `male`/`Male` zu `M`)

### Der Load Schritt

Beim Load Schritt werden die bereinigten Daten in ein Zielsystem eingespielt.

## Die PETL Library verwenden

### Konzept

Um die PETL Library verwenden zu können, müssen die strukturierten Daten einmalig in ein Datenobjekt geladen werden. An dem Objekt kann man verschiedene Transformationen definieren, die für die Daten ausgeführt werden sollen. Diese Transformationen werden lazy ausgeführt, d.h. sie werden erst ausgeführt, wenn die Daten wirklich geschrieben oder angezeigt werden.

### Load: Daten einlesen

Die PETL Library muss einmal am Anfang eines Python Skripts importiert werden und kann dann verwendet werden. In Google Colab wird die Dependency automatisch heruntergeladen, sollte sie noch nicht vorhanden sein. Falls man eine spezielle Version nutzen möchte, muss man diese manuell herunterladen mit `!pip install <package>==<version>`.

```python
import petl
```

#### In Memory Daten einlesen:
```python
rawData  = [["foo","bar","baz"],
            ["a"  ,  1  ,  3.4],
            ["d"  ,  9  ,  8.1]]
petlObject = petl.convert(rawData)
```

#### JSON Daten einlesen:
```python
petlObject = petl.fromjson("some-file.json")
```

#### CSV Daten einlesen:
```python
petlObject = petl.fromcsv("some-file.csv")
```

#### SQLite Daten einlesen:
Zum Einlesen von SQLite Daten wird noch die sqlite-Bibliothek benötigt.
```python
import sqlite3
connection = sqlite3.connect('example.db')

petlObject = petl.fromdb(connection, 'SELECT * FROM personen')
```

### Transform: Daten transformieren

Durch einen einfachen Methodenaufruf des PETL Objekts, können Transformationen hinterlegt werden. Diese können auch direkt nacheinander aufgerufen werden.

Statt:
```python
petlObjectWithDeletedColumn = petl.cutout(petlObject, 'column-name')
finalPetlObject = petl.convert(petlObjectWithDeletedColumn, 'integer-column', int)
```
Kann auch folgendes geschrieben werden:
```python
finalPetlObject = (
    petl
      .cutout(petlObject, 'column-name')
      .convert(petlObjectWithDeletedColumn, 'integer-column', int)
)
```

#### Spalte löschen
```python
finalPetlObject = petl.cutout(petlObject, 'column-name')
```

#### Spalte hinzufügen
```python
finalPetlObject = petl.addColumn(petlObject, 'column-name', [1,2,3,4])
```

#### Daten konkatenieren
```python
firstPetlObject = petl.fromjson('first.json')
secondPetlObject = petl.fromjson('second.json')
finalPetlObject = petl.cat(firstPetlObject, secondPetlObject)
```

### Load: Daten wieder einspielen

Bevor Daten aus PETL wieder in die Datenbank eingespielt werden können, muss ein Datenbankschema für die jeweiligen Tabellen erstellt werden. Danach können die Daten mit einem Methodenaufruf wieder eingespielt werden. Hier geben wir davon aus, dass eine Tabelle mit dem Namen `tabellenname` schon erstellt wurde.

```python
import sqlite3
connection = sqlite3.connect('example.db')

petl.todb(table, connection, 'tabellenname')
```

## DataVault

tbd