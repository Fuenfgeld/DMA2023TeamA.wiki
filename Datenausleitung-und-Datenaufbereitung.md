# Datenausleitung und Datenaufbereitung

## Datenausleitung aus Data Warehouse-Datenbank

Im ersten Teil des Skripts [Data_Analysis.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Data_Analysis.ipynb) ([Direktlink Google Colab](https://drive.google.com/file/d/1F0DytIrP1wFyX_VWXLF6XbpN0koFkzN4)) werden die für die spätere [Datenanalyse](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Forschungsergebnisse) benötigten Daten aus der Data Warehouse-Datenbank [DWH_breast_cancer.db](https://drive.google.com/file/d/1l-HcqCezubHnR737DkbiRzdHanP7_g_D) ausgeleitet und in ein für die Datenanalyse geeignetes Format aufbereitet. 

Zunächst wurden die für die Datenanalyse benötigten Daten per SQL Abfragen aus der Data Warehouse-Datenbank extrahiert und als Panda.Dataframes abgespeichert. Dabei werden zwei Abfragen verwendet

* [extract_costs](https://colab.research.google.com/drive/1F0DytIrP1wFyX_VWXLF6XbpN0koFkzN4#scrollTo=_Gygq5PcjHty&line=2&uniqifier=1) zur Erstellung des DataFrames [data_costs](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Analyse/dwh_data_costs.csv) mit Daten zu den Behandlungskosten pro Fall und Patient. Diese enthält hauptsächlich Informationen aus der zentralen Faktentabelle [F_encounter_costs](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Faktentabelle-%22F_encounter_costs%22) sowie für die Analyse relevante Informationen aus den Dimensionstabellen [D_patients](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_patients%22) (Geschlecht und ethnischer Hintergrund der Patienten), [D_payers](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_payers%22) (Name der zahlenden Versicherung) und [D_snomedct](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_snomedct%22) (SnomedCT Term der Diagnose). 

* [extract_diagnoses](https://colab.research.google.com/drive/1F0DytIrP1wFyX_VWXLF6XbpN0koFkzN4#scrollTo=8EtFTg8qorq2&line=1&uniqifier=1) zur Erstellung des DataFrames [data_diagnoses](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Analyse/dwh_data_diagnoses.csv) mit Informationen zur Diagnoseart. Pro Patient enthält dieses DataFrame die Information, ob dieser Brustkrebs hat (`breast_cancer`), eine andere Diagnose (`other`) oder keine Diagnose (`none`), als Gruppierungsfaktor für die spätere Analyse. 

## Initiale EDA und Datenaufbereitung

Eine initiale EDA der ausgeleiteten Tabelle [data_costs](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Analyse/dwh_data_costs.csv) ergab, dass in Bezug auf die einzelnen Kostenposten (encounters, procedures, medications) doppelte Werte vorhanden sind. Diese Duplikate ergeben sich aus der Struktur der zugrundeliegenden Data Warehouse-Tabelle [F_encounter_costs](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Faktentabelle-%22F_encounter_costs%22), dürfen jedoch in der Datenanalyse jeweils nur einmal berücksichtigt werden. 

Daher wurde die ausgeleitete Tabelle mithilfe von Python und der Pandas Library im Skript [Data_Analysis.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Data_Analysis.ipynb) ([Direktlink Google Colab](https://drive.google.com/file/d/1F0DytIrP1wFyX_VWXLF6XbpN0koFkzN4)) aufbereitet, um alle für die Analyse benötigten Daten in einem geeigneten Format bereitzustellen:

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

Dann wurden die DataFrames nach Patienten gruppiert und die enthaltenen Kosten pro Patient aufsummiert. Zusätzlich wurde eine Spalte ergänzt um die Gesamtzahl der pro Patient enthaltenen Fälle, Prozeduren oder Kosten zu berechnen. 

Diese Tabellen sowie die ausgeleitete Tabelle [data_diagnoses](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Analyse/dwh_data_diagnoses.csv) wurden im letzten Schritt über die Patienten-ID [kombiniert](https://colab.research.google.com/drive/1F0DytIrP1wFyX_VWXLF6XbpN0koFkzN4#scrollTo=tFbj_52otajK&line=2&uniqifier=1) um die Analysetabelle [patient_data](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Analyse/analysis_raw_data.csv) zu erstellen 

## Verifizierung der Daten per Checksummen

Die ausgeleitete Tabelle [data_costs](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Analyse/dwh_data_costs.csv) sowie die Analysetabelle [patient_data](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Analyse/analysis_raw_data.csv) wurden im Skript [Data_Analysis.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Data_Analysis.ipynb) ([Direktlink Google Colab](https://drive.google.com/file/d/1F0DytIrP1wFyX_VWXLF6XbpN0koFkzN4)) mittels Checksum-Analyse verifiziert. Ziel hierbei ist es zu überprüfen, dass bei einer erneuten Durchführung des Skripts die gleiche Datengrundlage verwendet wird wie im Rahmen des Projekts, und somit die Reproduzierbarkeit der Analysen sicherzustellen. 

Für jede Zeile des jeweiligen Dataframes wurde mithilfe der [hash_pandas_object](https://pandas.pydata.org/docs/reference/api/pandas.util.hash_pandas_object.html) Methode ein Hashwert erstellt, wobei die pseudonymisierte Patienten-ID ignoriert wurde. Aus den resultierenden Hashwerten wurde die Summe gebildet als sogenannte Checksumme. Diese sollte für ein gegebenes Dataframe immer identisch sein. Der zu erwartende Wert für die Tabellen [data_costs](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Analyse/dwh_data_costs.csv) und [patient_data](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Analyse/analysis_raw_data.csv) wurden im Skript hinterlegt und überprüft.
