# Erstellung der Quelldatenbank

## Übersicht Datenbankerstellung

In die Quelldatenbank [source_breast_cancer.db](https://drive.google.com/file/d/1jZb16iCmmo5OEnyFe3yUNiTiiKmCOKUc/) wurden mittels des bereitgestellten Python Skripts [Setup_and_fill_Database.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Setup_and_fill_Database.ipynb) ([Direktlink Google Colab](https://colab.research.google.com/drive/17IdUgHlXu3w-wavF39_HzXBNMvKY2slT)) die benötigten Datenbanktabellen erstellt und diese mit den im Projekt verwendeten [synthetischen Quelldaten](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Daten/Quelldaten) aus dem breast cancer Datensatz befüllt. 

## Verifizierung der Quelldaten per Checksummen

Die eingelesenen [Quelldaten](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Daten/Quelldaten) wurden im Rahmen des Datenimports mittels Checksum-Analyse verifiziert. Ziel hierbei ist es zu überprüfen, dass bei einer erneuten Durchführung des Skripts die gleiche Datengrundlage verwendet wird wie im Rahmen des Projekts. Dies trägt dazu bei die Reproduzierbarkeit der weiteren Datenverarbeitung und der Analyseergebnisse sicherzustellen. 

Für jede Zeile der aus den einzelnen CSV-Dateien erzeugten DataFrames wurde mithilfe der [hash_pandas_object](https://pandas.pydata.org/docs/reference/api/pandas.util.hash_pandas_object.html) Methode ein Hashwert erstellt. Aus den resultierenden Hashwerten wurde die Summe gebildet als sogenannte Checksumme. Diese sollte für ein gegebenes DataFrame ohne Änderungen immer identisch sein. Der zu erwartende Wert für die einzelnen Tabellen der Quelldatenbank wurde im Skript hinterlegt und im Rahmen des Datenimports überprüft.

## Dokumentation der Datenbanktabellen

Auf den folgenden Wiki-Pages finden Sie Informationen, wie die Tabellen erstellt wurden (in Form von SQL-CREATE-TABLE-Statements), und detaillierte Informationen zum Tabellenaufbau und den Tabelleninhalten. 

Die Informationen belaufen sich auf: 
1. Tabellenname
2. Bezeichnungen der in der Tabelle enthaltenen Spalten
3. Datentyp der Spalte
4. Informationen über den Inhalt der Spalte
5. Informationen, ob ein Index auf der Spalte gesetzt wurde
6. Eventuelle Fremdschlüsselbeziehungen
7. Abweichungen zur Synthea-Dokumentation

## Übersicht über die Tabellen und die synthetischen Daten

Hier finden Sie eine Übersicht über alle erstellten Tabellen der Quelldatenbank und die entsprechenden synthetischen Daten, welche mithilfe des Skripts [Setup_and_fill_Database.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Setup_and_fill_Database.ipynb) ([Direktlink Google Colab](https://colab.research.google.com/drive/17IdUgHlXu3w-wavF39_HzXBNMvKY2slT)) in die jeweiligen Tabellen geladen wurden.
 
| Datenbanktabelle  | Quelldaten |
| ------------- | ------------- |
| [conditions](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Conditions%22) | [conditions.csv](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Daten/Quelldaten/conditions.csv) |
| [encounters](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Encounters%22) | [encounters.csv](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Daten/Quelldaten/encounters.csv) |
| [patients](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22) | [patients.csv](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Quelldaten/patients.csv) |
| [payer_transitions](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Payer-Transitions%22) | [payer_transitions.csv](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Daten/Quelldaten/payer_transitions.csv) |
| [payers](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Payers%22) | [payers.csv](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Daten/Quelldaten/payers.csv) |
| [procedures](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Procedures%22) | [procedures.csv](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Daten/Quelldaten/procedures.csv) |
| [medications](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22medications%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) | [medications.csv](https://github.com/Fuenfgeld/DMA2023TeamA/blob/f11e3062e8dda262ffcdec7c4e8bc53152e9b834/Daten/Quelldaten/medications.csv)