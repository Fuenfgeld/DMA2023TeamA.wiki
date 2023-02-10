# Datenausleitung und Datenaufbereitung

## Datenausleitung aus Data Warehouse-Datenbank

Im ersten Teil des Skripts [Data_Analysis.ipynb]() werden die für die spätere [Datenanalyse]() benötigten Daten aus der Data Warehouse-Datenbank ausgeleitet und in ein für die Datenanalyse geeignetes Format aufbereitet. 

Zunächst wurden die für die Datenanalyse benötigten Daten per SQL Abfragen aus der Data Warehouse-Datenbank ausgeleitet und als Panda.Dataframes abgespeichert. Dabei werden zwei Abfragen verwendet

* [extract_costs](https://github.com/Fuenfgeld/DMA2023TeamA/blob/df1791d7aa64a661932e5e92d16a1535f9d9b587/Code/Data_Analysis.ipynb#L2) zur Erstellung des DataFrames [data_costs]() mit Daten zu den Behandlungskosten pro Fall und Patient. Diese enthält hauptsächlich Informationen aus der zentralen Faktentabelle [F_encounter_costs](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Faktentabelle-%22F_encounter_costs%22) sowie für die Analyse relevante Informationen aus den Dimensionstabellen [D_patients](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_patients%22) (Geschlecht und ethnischer Hintergrund der Patienten), [D_payers](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_payers%22) (Name der zahlenden Versicherung) und [D_snomedct](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_snomedct%22) (SnomedCT Term der Diagnose). 

* [extract_diagnoses](https://github.com/Fuenfgeld/DMA2023TeamA/blob/df1791d7aa64a661932e5e92d16a1535f9d9b587/Code/Data_Analysis.ipynb#L2) zur Erstellung des DataFrames [data_diagnoses]() mit Informationen zur Diagnoseart. Pro Patient enthält dieses DataFrame die Information, ob dieser Brustkrebs hat (`breast_cancer`), eine andere Diagnose (`other`) oder keine Diagnose (`none`), als Gruppierungsfaktor für die spätere Analyse. 

_ToDo: Verweis auf erstellte Tabellen - csv Dateien_

## Initiale EDA und Datenaufbereitung

Eine initiale EDA der ausgeleiteten Tabelle [data_costs]() ergab, dass in Bezug auf die einzelnen Kostenposten (encounters, procedures, medications) doppelte Werte vorhanden sind. Diese Duplikate ergeben sich aus der Struktur der zugrundeliegenden Data Warehouse-Tabelle [F_encounter_costs](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Faktentabelle-%22F_encounter_costs%22), dürfen jedoch in der Datenanalyse jeweils nur einmal berücksichtigt werden. 

_ToDo: Beispiel ergänzen_

Daher wurde die ausgeleitete Tabelle mithilfe von Python und der Pandas Library aufbereitet, um alle für die Analyse benötigten Daten in einem geeigneten Format bereitzustellen:

* eine Zeile pro Patient mit aggregierten Daten zu den Behandlungskosten
* Informationen zur Diagnose des Patienten (breast_cancer, other, none)
* Gesamtkosten für alle Fälle des Patienten (ohne Duplikate) sowie Erstattungen durch die Versicherung und Anzahl der Fälle
* Gesamtkosten für alle Prozeduren des Patienten (ohne Duplikate) und Anzahl der Prozeduren
* Gesamtkosten für alle Medikationen des Patienten (ohne Duplikate), sowie Erstattungen durch die Versicherung und Anzahl der Medikationen und Gesamtzahl der Ausgaben

Zunächst wurden für die einzelnen Kostenposten (encounters, procedures, medications) jeweils alle vorhandenen Daten aus dem DataFrame extrahiert in separate DataFrames: 

* encounters: Spalten `PATIENT`, `ENC_ID`, `ENC_BASE_COST`, `ENC_PAYER_COVERAGE`
* procedures: Spalten `PATIENT`, `ENC_ID`, `PRO_CODE`, `PRO_BASE_COST`
* data_costs: Spalten `PATIENT`, `ENC_ID`, `MED_CODE`, `MED_BASE_COST`, `MED_DISPENSES`, `MED_TOTAL_COST`, `MED_PAYER_COVERAGE`

Aus den erstellten DataFrames wurden im nächsten Schritt jeweils Duplikate (doppelt enthaltene Zeilen) gelöscht. 

_ToDo: Beispielcode ergänzen_

Dann wurden die DataFrames nach Patienten gruppiert und die enthaltenen Kosten pro Patient aufsummiert. Zusätzlich wurde eine Spalte ergänzt um die Gesamtzahl der pro Patient enthaltenen Fälle, Prozeduren oder Kosten zu berechnen. 

Diese Tabellen sowie die ausgeleitete Tabelle [data_diagnoses]() wurden im letzten Schritt über die Patienten-ID [kombiniert](https://github.com/Fuenfgeld/DMA2023TeamA/blob/df1791d7aa64a661932e5e92d16a1535f9d9b587/Code/Data_Analysis.ipynb#L1-L7) um die Analysetabelle [patient_data]() zu erstellen 