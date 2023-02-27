# Datenausleitung und Datenaufbereitung

## Datenausleitung aus Data Warehouse-Datenbank

Im ersten Teil des Skripts [Data_Analysis.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Data_Analysis.ipynb) ([Direktlink Google Colab](https://colab.research.google.com/drive/183bHht6WuwqKJTgEl2U4F0ys4JkRzK9v)) werden die für die spätere [Datenanalyse](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Analyseergebnisse) benötigten Daten aus der Data Warehouse-Datenbank [DWH_breast_cancer.db](https://drive.google.com/file/d/1l-HcqCezubHnR737DkbiRzdHanP7_g_D) ausgeleitet und in ein für die Datenanalyse geeignetes Format aufbereitet. 

Zunächst wurden die für die Datenanalyse benötigten Daten per SQL Abfragen aus der Data Warehouse-Datenbank extrahiert und als Panda.Dataframes abgespeichert. Dabei werden zwei Abfragen verwendet

* [extract_costs](https://vscode.dev/github.com/Fuenfgeld/DMA2023TeamA/blob/724ae23d0a13d26aad5cb1e7567cd2c50f76973f/Code/Data_Analysis.ipynb#C12:L2-L28) zur Erstellung des DataFrames [data_costs](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Analyse/dwh_data_costs.csv) mit Daten zu den Behandlungskosten pro Fall und Patient. Diese enthält hauptsächlich Informationen aus der zentralen Faktentabelle [F_encounter_costs](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Faktentabelle-%22F_encounter_costs%22) sowie für die Analyse relevante Informationen aus den Dimensionstabellen [D_patients](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_patients%22) (Geschlecht und ethnischer Hintergrund der Patienten), [D_payers](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_payers%22) (Name der zahlenden Versicherung) und [D_snomedct](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_snomedct%22) (SnomedCT Term der Diagnose). 

* [extract_diagnoses](https://vscode.dev/github.com/Fuenfgeld/DMA2023TeamA/blob/724ae23d0a13d26aad5cb1e7567cd2c50f76973f/Code/Data_Analysis.ipynb#C18:L2-L13) zur Erstellung des DataFrames [data_diagnoses](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Analyse/dwh_data_diagnoses.csv) mit Informationen zur Diagnoseart. Pro Patient aus der Dimensionstabelle [D_patients](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_patients%22) enthält dieses DataFrame die Information, ob dieser Brustkrebs hat (`breast_cancer`), eine andere Diagnose (`other`) oder keine Diagnose (`none`), als Gruppierungsfaktor für die spätere Analyse. Die entsprechenden Informationen zu den Diagnosen werden der zentralen Faktentabelle [F_encounter_costs](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Faktentabelle-%22F_encounter_costs%22) entnommen (Spalte `con_code`).

## Initiale EDA und Datenaufbereitung

Eine [initiale EDA](https://vscode.dev/github.com/Fuenfgeld/DMA2023TeamA/blob/724ae23d0a13d26aad5cb1e7567cd2c50f76973f/Code/Data_Analysis.ipynb#C22) der ausgeleiteten Tabelle [data_costs](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Analyse/dwh_data_costs.csv) ergab, dass durch die vorangegangen Verknüpfungen in Bezug auf die einzelnen Kostenposten (encounters, procedures, medications) doppelte Werte vorhanden sind. Diese Duplikate ergeben sich aus der Struktur der zugrundeliegenden Data Warehouse-Tabelle [F_encounter_costs](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Faktentabelle-%22F_encounter_costs%22), dürfen jedoch in der Datenanalyse jeweils nur einmal berücksichtigt werden. 

Daher wurde die ausgeleitete Tabelle mithilfe von Python und der [Python Pandas Library](https://pandas.pydata.org/) im Skript [Data_Analysis.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Data_Analysis.ipynb) ([Direktlink Google Colab](https://colab.research.google.com/drive/183bHht6WuwqKJTgEl2U4F0ys4JkRzK9v)) aufbereitet, um alle für die Analyse benötigten Daten in einem geeigneten Format bereitzustellen:

* eine Zeile pro Patient mit aggregierten Daten zu den Behandlungskosten
* Informationen zur Diagnose des Patienten (breast_cancer, other, none)
* Gesamtkosten für alle Fälle des Patienten (ohne Duplikate) sowie Erstattungen durch die Versicherung und Anzahl der Fälle
* Gesamtkosten für alle Prozeduren des Patienten (ohne Duplikate) und Anzahl der Prozeduren
* Gesamtkosten für alle Medikationen des Patienten (ohne Duplikate), sowie Erstattungen durch die Versicherung und Anzahl der Medikationen und Gesamtzahl der Ausgaben

1. Zunächst wurden für die einzelnen Kostenposten (encounters, procedures, medications) jeweils alle vorhandenen Daten aus dem DataFrame extrahiert in separate DataFrames: 

* [encounters](https://vscode.dev/github.com/Fuenfgeld/DMA2023TeamA/blob/724ae23d0a13d26aad5cb1e7567cd2c50f76973f/Code/Data_Analysis.ipynb#C30:L2): Spalten `PATIENT`, `ENC_ID`, `ENC_BASE_COST`, `ENC_PAYER_COVERAGE`
* [procedures](https://vscode.dev/github.com/Fuenfgeld/DMA2023TeamA/blob/724ae23d0a13d26aad5cb1e7567cd2c50f76973f/Code/Data_Analysis.ipynb#C35:L2): Spalten `PATIENT`, `ENC_ID`, `PRO_CODE`, `PRO_BASE_COST`
* [medications](https://vscode.dev/github.com/Fuenfgeld/DMA2023TeamA/blob/724ae23d0a13d26aad5cb1e7567cd2c50f76973f/Code/Data_Analysis.ipynb#C40:L2): Spalten `PATIENT`, `ENC_ID`, `MED_CODE`, `MED_BASE_COST`, `MED_DISPENSES`, `MED_TOTAL_COST`, `MED_PAYER_COVERAGE`

2. Aus den erstellten DataFrames wurden im nächsten Schritt jeweils Duplikate (doppelt enthaltene Zeilen) gelöscht: `data_nodups = data.drop_duplicates()`

3. Dann wurden die DataFrames nach Patienten gruppiert: `data_grouped = data_nodups.groupby(by="PATIENT")`

4. Die jeweils enthaltenen Kosten pro Patient wurden mithilfe des gruppierten DataFrames aufsummiert: `data_final = data_grouped[["COST"]].sum(min_count=1)`

5. Zusätzlich wurde eine Spalte ergänzt um die Gesamtzahl der pro Patient enthaltenen Fälle, Prozeduren oder Kosten zu berechnen: `data_final["NUMBER_X"] = data_grouped[["COST"]].count()`

6. Aus den in der Tabelle [data_costs](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Analyse/dwh_data_costs.csv) enthaltenen patientenbezogenen Daten sowie der ausgeleiteten Tabelle [data_diagnoses](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Analyse/dwh_data_diagnoses.csv) wurde über die Patienten-ID ein DataFrame [patient_information](https://vscode.dev/github.com/Fuenfgeld/DMA2023TeamA/blob/724ae23d0a13d26aad5cb1e7567cd2c50f76973f/Code/Data_Analysis.ipynb#C45:L1-L10) erstellt.

7. Diese Tabellen  wurden im letzten Schritt über die Patienten-ID [kombiniert](https://vscode.dev/github.com/Fuenfgeld/DMA2023TeamA/blob/724ae23d0a13d26aad5cb1e7567cd2c50f76973f/Code/Data_Analysis.ipynb#C48:L2-L6), um die Analysetabelle [patient_data](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Analyse/analysis_raw_data.csv) zu erstellen.

## Verifizierung der Daten per Checksummen

Die ausgeleitete Tabelle [data_costs](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Analyse/dwh_data_costs.csv) sowie die Analysetabelle [patient_data](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Analyse/analysis_raw_data.csv) wurden im Skript [Data_Analysis.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Data_Analysis.ipynb) ([Direktlink Google Colab](https://colab.research.google.com/drive/183bHht6WuwqKJTgEl2U4F0ys4JkRzK9v)) mittels Checksum-Analyse verifiziert. Ziel hierbei ist es zu überprüfen, dass bei einer erneuten Durchführung des Skripts die gleiche Datengrundlage verwendet wird wie im Rahmen des Projekts. Dies trägt dazu bei die Reproduzierbarkeit der Analysen sicherzustellen. 

Für jede Zeile des jeweiligen DataFrames wurde mithilfe der [hash_pandas_object](https://pandas.pydata.org/docs/reference/api/pandas.util.hash_pandas_object.html) Methode ein Hashwert erstellt, wobei die pseudonymisierte Patienten-ID ignoriert wurde. Aus den resultierenden Hashwerten wurde die Summe gebildet als sogenannte Checksumme. Diese sollte für ein gegebenes DataFrame ohne Änderungen immer identisch sein. Der zu erwartende Wert für die Tabellen [data_costs](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Analyse/dwh_data_costs.csv) und [patient_data](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Analyse/analysis_raw_data.csv) wurden im Skript hinterlegt und überprüft.
