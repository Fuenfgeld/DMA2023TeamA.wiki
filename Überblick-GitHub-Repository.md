# Einleitung

Willkommen auf der Wiki des GitHub-Repository der Gruppe A der Kurses [Datenmanagement und Archivierung im Umfeld der Forschung](https://www.master-bids.hs-mannheim.de/studienangebot/datenmanagement-und-archivierung-im-umfeld-der-forschung.html) des Masterstudienganges [Biomedizinische Informatik und Data Science](https://www.master-bids.hs-mannheim.de/) der [Hochschule Mannheim](https://www.hs-mannheim.de/) in Kooperation mit der [Graduate School Rhein-Neckar](https://gsrn.de/). 

Im Folgenden finden Sie eine Übersicht mit Kurzinformationen über den Inhalt dieses GitHub-Repositories. 

## Stammverzeichnis [DMA2023TeamA](https://github.com/Fuenfgeld/DMA2023TeamA)

Im Wurzelverzeichnis des Repository finden Sie folgende Inhalte:

* Das [License-File](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/LICENSE) mit Informationen über die verwendete Lizenz
* Das [Readme-File](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/README.md) mit essenziellen Informationen über das Projekt und Informationen für die Datennachnutzung
* Die [.gitignore](https://github.com/Fuenfgeld/DMA2023TeamA/blob/15af7d6d05c519cdff43dfee6f06454b8d237421/.gitignore)-Datei, in welcher eingetragen werden kann, welche Dateien/Verzeichnisse nicht nachverfolgt werden sollen (Im Projekt nicht im Einsatz, aber Pflichtbestandteil in jedem Repository)

## Verzeichnis [Code](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Code)

In diesem Verzeichnis finden Sie Python-Skripte, welche für die programmiertechnische Umsetzung von Arbeitsschritten im Projekt genutzt wurden.

* Das Erstellen und Füllen einer [Quelldatenbank](https://drive.google.com/file/d/1-5MLvQL65EestbJTTv_U8Sv75suGuJF-/view?usp=share_link) mit den [Rohdaten](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Daten/Quelldaten) aus dem Verzeichnis [Daten](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Daten) (Skript: [Setup_and_fill_Database](https://github.com/Fuenfgeld/DMA2023TeamA/blob/15af7d6d05c519cdff43dfee6f06454b8d237421/Code/Setup_and_fill_Database.ipynb))
* Das Extrahieren, Transformieren, Pseudonymisieren und Laden von für die Beantwortung der [Forschungsfrage](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Forschungsfrage) relevanten Daten aus der [Quelldatenbank](https://drive.google.com/file/d/1-5MLvQL65EestbJTTv_U8Sv75suGuJF-/view?usp=share_link) in ein [Data Warehouse](https://drive.google.com/file/d/1l-HcqCezubHnR737DkbiRzdHanP7_g_D/view?usp=share_link) (Skript: [ETL_Process](https://github.com/Fuenfgeld/DMA2023TeamA/blob/15af7d6d05c519cdff43dfee6f06454b8d237421/Code/ETL_Process.ipynb))
* Die eigentliche Datenanalyse (Skript [Data_Analysis](https://github.com/Fuenfgeld/DMA2023TeamA/blob/15af7d6d05c519cdff43dfee6f06454b8d237421/Code/Data_Analysis.ipynb))

Sie finden des Weiteren ein SQL-File, welches für die Erweiterung der Primärschlüssel in der Datawarehouse-Datenbank genutzt wurde ([etl_sql_entwurf](https://github.com/Fuenfgeld/DMA2023TeamA/blob/15af7d6d05c519cdff43dfee6f06454b8d237421/Code/etl_sql_entwurf.sql))

## Verzeichnis [Daten](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Daten)

In diesem Verzeichnis befinden sich Roh- und Analysendaten.


### Ordner [Quelldaten](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Daten/Quelldaten)
In diesem Unterverzeichnis finden Sie die Rohdaten, welche für die Projektausführung zur Verfügung gestellt wurden.
Welche Rohdaten für die Beantwortung der [Forschungsfrage](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Forschungsfrage) relevant waren und tatsächlich genutzt wurden, können sie dem [Datenbankschema der Quelldatenbank](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema) entnehmen. 

### Ordner [Analyse](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Daten/Analyse)
Dieses Unterverzeichnis beinhaltet die Analysendaten, welche nach Abschluss der Datenanalyse mithilfe des Skriptes [Data_Analysis](https://github.com/Fuenfgeld/DMA2023TeamA/blob/5a797a2f65d7489d338fd7ea20d7136505401b7b/Code/Data_Analysis.ipynb) generiert wurden und zur Beantwortung der [Forschungsfrage](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Forschungsfrage) relevant sind.

## Verzeichnis [Dokumentation](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Dokumentation)

Dieses Verzeichnis führt Informationsgrafiken, welche für die zusätzliche Dokumentation des Projektes in der [Wiki](https://github.com/Fuenfgeld/DMA2023TeamA/wiki), als grafisches Inlay in den [Skripten](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Code) und für das [Readme-File](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/README.md) genutzt wurden. 

Sie finden die Grafiken für:
* Das [Datenbankschema der Quelldatenbank](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema) (Grafik: [ER-Diagramm_Datenbankschema_v2](https://github.com/Fuenfgeld/DMA2023TeamA/blob/15af7d6d05c519cdff43dfee6f06454b8d237421/Dokumentation/ER-Diagramm_Datenbankschema_v2.png))
* Das [Datenbankschema der Data Warehouse-Datenbank](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema-Datawarehouse) (Grafik: [Sternschema_DWH_v3-1](https://github.com/Fuenfgeld/DMA2023TeamA/blob/15af7d6d05c519cdff43dfee6f06454b8d237421/Dokumentation/Sternschema_DWH_v3-1.png))
* Die Beschreibung des [Vorganges der Anonymisierung und Pseudonymisierung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Anonymisierung-und--Pseudonymisierung) (Grafik: [Anonymisierung_Pseudonymisierung](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Dokumentation/Anonymisierung_Pseudonymisierung.png)
* Das [Readme-File](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/README.md) (Grafik: [Readme_Figure_2](https://github.com/Fuenfgeld/DMA2023TeamA/blob/15af7d6d05c519cdff43dfee6f06454b8d237421/Dokumentation/Readme_Figure_2.png))

## Verzeichnis [Ergebnisse](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Ergebnisse)
In diesem Verzeichnis befinden sich in verschiedenen Ordnern Ergebnisse einzelner Projektaufgaben.

### Ordner [Plots_EDA](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Ergebnisse/Plots_EDA)
In diesem Verzeichnis befinden sich die Ergebnisse aus der explorativen Datenanalyse (EDA). 

### Ordner [Plots_MachineLearning](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Ergebnisse/Plots_MachineLearning)
Dieses Verzeichnis beinhaltet die Ergebnisse, in Form von Plots, aus Analysen, welche mithilfe von Machine-Learning Algorithmen im Skript [Data_Analysis](https://github.com/Fuenfgeld/DMA2023TeamA/blob/15af7d6d05c519cdff43dfee6f06454b8d237421/Code/Data_Analysis.ipynb) durchgeführt wurden. 
 



