# Überblick GitHub Repository

## Einleitung

Im Folgenden finden Sie eine Übersicht mit Kurzinformationen über den Inhalt des [GitHub-Repositories](https://github.com/Fuenfgeld/DMA2023TeamA) der Gruppe A des Moduls [Datenmanagement und Archivierung im Umfeld der Forschung](https://www.master-bids.hs-mannheim.de/studienangebot/datenmanagement-und-archivierung-im-umfeld-der-forschung.html) im Wintersemester 2022/2023 des berufsbegleitenden Masterstudiengangs [Biomedizinische Informatik und Data Science](https://www.master-bids.hs-mannheim.de/) der [Hochschule Mannheim](https://www.hs-mannheim.de/), in Kooperation mit der [Graduate School Rhein-Neckar](https://gsrn.de/) und dem [MIRACUM Konsortium](https://www.miracum.org/) der [Medizininformatik-Initative](https://www.medizininformatik-initiative.de/).

## Stammverzeichnis [DMA2023TeamA](https://github.com/Fuenfgeld/DMA2023TeamA)

Im Wurzelverzeichnis des Repositories finden Sie folgende Inhalte:

* Das [License-File](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/LICENSE) mit Informationen über die verwendete Lizenz
* Das [Readme-File](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/README.md) mit essenziellen Informationen über das Projekt und Informationen für die Datennachnutzung
* Die [.gitignore-Datei](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/.gitignore), in welcher eingetragen werden kann, welche Dateien/Verzeichnisse nicht nachverfolgt werden sollen (Im Projekt nicht im Einsatz, aber Pflichtbestandteil in jedem Repository)

## Verzeichnis [Code](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Code)

In diesem Verzeichnis finden Sie Python-Skripte in Form von Google Colab Notebooks, welche für die programmiertechnische Umsetzung von Arbeitsschritten im Projekt genutzt wurden.

* [Setup_and_fill_Database.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Setup_and_fill_Database.ipynb): Skript zum Erstellen und Füllen der Quelldatenbank [source_breast_cancer.db](https://drive.google.com/file/d/1-5MLvQL65EestbJTTv_U8Sv75suGuJF-) mit den [Quelldaten](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Daten/Quelldaten) aus dem Verzeichnis [Daten](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Daten).
* [ETL_Process.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/ETL_Process.ipynb): Skript zum Extrahieren, Transformieren, Pseudonymisieren und Laden von für die Beantwortung der [Forschungsfrage](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Forschungsfrage) relevanten Daten aus der Quelldatenbank [source_breast_cancer.db](https://drive.google.com/file/d/1-5MLvQL65EestbJTTv_U8Sv75suGuJF-) in die Data Warehouse-Datenbank [DWH_breast_cancer.db](https://drive.google.com/file/d/1l-HcqCezubHnR737DkbiRzdHanP7_g_D).
* [etl_sql_entwurf.sql](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/etl_sql_entwurf.sql): SQL-File, welches für die Entwicklung der SQL-Statements für die Erstellung und Befüllung der Data Warehouse-Datenbank genutzt wurde.
* [Data_Analysis.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Data_Analysis.ipynb): Skript zum Ausleiten und Aufbereiten der Daten aus der Data Warehouse-Datenbank [DWH_breast_cancer.db](https://drive.google.com/file/d/1l-HcqCezubHnR737DkbiRzdHanP7_g_D) sowie die eigentliche Datenanalyse.

## Verzeichnis [Daten](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Daten)

In diesem Verzeichnis befinden sich Roh- und Analysedaten.

### Ordner [Quelldaten](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Daten/Quelldaten)
In diesem Unterordner finden Sie die Rohdaten in Form von CSV-Dateien, welche für die Projektdurchführung zur Verfügung gestellt wurden. Da es sich in diesem Projekt um synthetische Daten ohne Bezug zu realen Personen handelt, können auch die Rohdaten öffentlich bereitgestellt werden. Die zugehörigen Metadaten sind im GitHub Wiki unter [Quelldatenmodell](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Quelldatenmodell) dokumentiert.

### Ordner [Analyse](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Daten/Analyse)
Dieser Unterordner beinhaltet die Daten in Form von CSV-Dateien, die mithilfe des Skripts [Data_Analysis.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Data_Analysis.ipynb) aus der Data Warehouse-Datenbank extrahiert und aufbereitet wurden und für die Datenanalyse im Rahmen des Projekts verwendet wurden. Die Dateien wurden 

* [dwh_data_costs.csv](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Analyse/dwh_data_costs.csv): extrahierte Daten zu den Behandlungskosten
* [dwh_data_diagnoses.csv](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Analyse/dwh_data_diagnoses.csv): extrahierte Daten zu den Diagnosegruppen der Patient:innen
* [analysis_raw_data.csv](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Analyse/analysis_raw_data.csv): aufbereitete extrahierte Daten, die für die Analyse verwendet wurden (Analysetabelle)
* [analysis_processed_data.csv](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Analyse/analysis_processed_data.csv): weiterverarbeitete Analysetabelle

## Verzeichnis [Dokumentation](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Dokumentation)

Dieses Verzeichnis führt Informationsgrafiken, welche für die zusätzliche Dokumentation des Projektes im [GitHub Wiki](https://github.com/Fuenfgeld/DMA2023TeamA/wiki), als grafisches Inlay in den [Skripten](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Code) und für das [Readme-File](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/README.md) genutzt wurden. 

Sie finden die Grafiken für:
* [ER-Diagramm_Datenbankschema_v2.png](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Dokumentation/ER-Diagramm_Datenbankschema_v2.png): Diagramm zum [Datenbankschema der Quelldatenbank](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema)
* [Sternschema_DWH_v3-1.png](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Dokumentation/Sternschema_DWH_v3-1.png): Digramm zum [Datenbankschema der Data Warehouse-Datenbank](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema-Datawarehouse) (frühere Versionen: [Sternschema_DWH_v2.png](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Dokumentation/Sternschema_DWH_v2.png), [Sternschema_DWH_v3.png](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Dokumentation/Sternschema_DWH_v3.png))
* [Anonymisierung_Pseudonymisierung.png](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Dokumentation/Anonymisierung_Pseudonymisierung.png): Beschreibung des [Vorganges der Anonymisierung und Pseudonymisierung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Anonymisierung-und--Pseudonymisierung)
* [Readme_Figure_v3.png](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Dokumentation/Readme_Figure_v3.png): grafisches Projektschema zur Verwendung im [Readme-File](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/README.md) (frühere Versionen: [Readme_Figure.png](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Dokumentation/Readme_Figure.png), [Readme_Figure_2.png](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Dokumentation/Readme_Figure_2.png))

## Verzeichnis [Ergebnisse](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Ergebnisse)
In diesem Verzeichnis befinden sich in verschiedenen Ordnern Ergebnisse einzelner Analyseschritte im Skript [Data_Analysis.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Data_Analysis.ipynb).

### Ordner [Plots_EDA](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Ergebnisse/Plots_EDA)
In diesem Unterordner befinden sich die Ergebnisse aus der explorativen Datenanalyse (EDA). 

### Ordner [Plots_MachineLearning](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Ergebnisse/Plots_MachineLearning)
Dieser Unterordner beinhaltet die Ergebnisse, in Form von Plots, aus Analysen, welche mithilfe von Machine-Learning Algorithmen durchgeführt wurden. 