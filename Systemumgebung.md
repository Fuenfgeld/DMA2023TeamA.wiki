## Vorwort

Die Arbeiten für dieses Projekt wurden in bestimmten Umgebungen, mit verschiedener Software und in der Programmiersprache [Python](https://www.python.org/) durchgeführt. Im Folgenden finden Sie eine differenzierte Auflistung und Beschreibung. 

## 1. Verwaltung der Rohdaten

### 1.1 Rohdaten

Rohdaten für das Projekt wurden im Ordner [Daten](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Daten) im GitHub Repository, sowie einem [Google Shared Drive](https://drive.google.com/drive/folders/1IvZ1BXfn_-s6OpOXp0Pn-_h6aTluPNLT?usp=share_link) gespeichert und sind frei zugänglich. Informationen über die Daten und weswegen eine öffentliche Speicherung unbedenklich ist, können dem Datenmanagementplan [Absatz 3.1.1 "Datengrundlage"](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenmanagementplan#311-datengrundlage) entnommen werden. 
Sowohl für den Google Shared Drive, als auch das GitHub Repository sind keine Versionsnummern bekannt. Die beiden Tools können kostenlos, nach Erstellung eines Accounts auf der respektiven Plattform, genutzt werden. 
Die Rohdaten werden im Skript [Setup_and_fill_Database](https://github.com/Fuenfgeld/DMA2023TeamA/blob/bd97f762f2b732088502f529def3a189b0f6f5b2/Code/Setup_and_fill_Database.ipynb) prozessiert. Dieses greift auf die Daten des [Google Shared Drive](https://drive.google.com/drive/folders/1IvZ1BXfn_-s6OpOXp0Pn-_h6aTluPNLT?usp=share_link) zu und transferiert diese in eine Datenbank. Informationen über die Python-Version des Skriptes, sowie die im Skript verwendeten Python-Pakete können Sie dem Abschnitt (TODO: Noch einfügen) entnehmen. In Abschnitt [1.2](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/_new#12-rohdaten-datenbank) finden Sie Informationen über die Rohdaten-Datenbank. 

### 1.2 Rohdaten-Datenbank

Inhalte bestimmter Rohdatentabellen (eine Auflistung der übertragenen Tabellen finden Sie [hier](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema#datenbankschema)) wurden mit dem Skript [Setup_and_fill_Database.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/bd97f762f2b732088502f529def3a189b0f6f5b2/Code/Setup_and_fill_Database.ipynb) in eine Datenbank (source_breast_cancer.db) geladen.
Die Datenbank liegt auf dem zentralen [Google Shared Drive](https://drive.google.com/drive/folders/1k5cfjGXjNHmwQkydzjTdVHoBvCniBU_W?usp=share_link). 
Als DBMS wurde [sqlite](https://www.sqlite.org/index.html) in der Version [3.40.1](https://sqlite.org/releaselog/3_40_1.html)verwendet.

### 1.3 Data Warehouse Datenbank

Zur Erstellung einer OLAP-Datenbank, in Form eines Data Warehouse, die für die Auswertung der Daten und die Beantwortung der [Forschungsfrage](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Forschungsfrage) verwendet wird, war ein ETL-Prozess, realisiert über das Skript [ETL_Process.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/bd97f762f2b732088502f529def3a189b0f6f5b2/Code/ETL_Process.ipynb) nötig. Der ETL-Prozess extrahiert Spalten (TODO: Wiki-Pages verlinken) aus der Rohdaten-Datenbank, transformiert diese (TODO: Doku der Transformation) und lädt sie in eine Data Warehouse Datenbank. Die resultierende Data Warehouse Datenbank wurde im zentralen [Google Shared Drive](https://drive.google.com/drive/folders/1k5cfjGXjNHmwQkydzjTdVHoBvCniBU_W?usp=share_link) abgelegt. Als DBMS wurde [sqlite](https://www.sqlite.org/index.html) in der Version [3.40.1](https://sqlite.org/releaselog/3_40_1.html)verwendet.

### 1.4 ER-Diagramme und Schemas

Im GitHub Repository dieses Projektes finden Sie den Ordner [Dokumentation](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Dokumentation) in welchem ER-Diagramme und Schemata zu den Datenbanken aus [1.2](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/_new#12-rohdaten-datenbank) und [1.3](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/_new#12-rohdaten-datenbank) gefunden werden können. 

## 2. Verwaltung von Skripten und Skriptprogrammierung

### 2.1 Speicherort und Versionsverwaltung

Als zentraler Speicherort für das Arbeiten, Austauschen, Versionisieren und Anpassen von Skripten wurde der Ordner [Code](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Code) im GitHub Repository dieses Projektes benutzt. Alle Änderungen an den Skripten wurden in verschiedenen [Branches](https://github.com/Fuenfgeld/DMA2023TeamA/branches) realisiert, welche in das zentrale Repository mittels [Pull Requests](https://github.com/Fuenfgeld/DMA2023TeamA/pulls) geladen wurden. 

### 2.2 Entwicklungsumgebung

Skripte wurden in der [Jupyter-Notebook](https://jupyter.org/)-like Anwendung [Google Colaboratory](https://colab.research.google.com/) in der Programmiersprache [Python](https://www.python.org/) geschrieben. Es wurde die [Google Colaboratory Version vom 12-Januar-2023](https://colab.research.google.com/notebooks/relnotes.ipynb) verwendet. 

### 2.2.1 Cloud Development und Hardware

Da die [Skripte](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Code) in [Google Colaboratory](https://colab.research.google.com/) entwickelt wurden, war keine dedizierte Hardware oder kein dediziertes Hosting der Entwicklungsumgebung notwendig. Google stellt für das Ausführen und Entwickeln der Skripte eine Serverstruktur zur Verfügung. 

### 2.3 Programmiersprachen und Pakete

Als Programmiersprache wurde ausschließlich [Python](https://www.python.org/) verwendet. Die genutzten Python-Pakete und die Python-Version, welche in den jeweiligen [Skripten](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Code) genutzt wurden, finden Sie in den folgenden Abschnitten.

### 2.3.1 Python Versionen

| Skript | Python Version |
|----------|----------|
|[Setup_and_fill_Database.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/bd97f762f2b732088502f529def3a189b0f6f5b2/Code/Setup_and_fill_Database.ipynb)|[Python 3.8.10](https://www.python.org/downloads/release/python-3810/)|
|[ETL_Process.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/bd97f762f2b732088502f529def3a189b0f6f5b2/Code/ETL_Process.ipynb)|[Python 3.8.10](https://www.python.org/downloads/release/python-3810/)|
[Data_Analysis.ipynb]((https://github.com/Fuenfgeld/DMA2023TeamA/blob/bd97f762f2b732088502f529def3a189b0f6f5b2/Code/Data_Analysis.ipynb))
(https://github.com/Fuenfgeld/DMA2023TeamA/blob/bd97f762f2b732088502f529def3a189b0f6f5b2/Code/Data_Analysis.ipynb)|[Python 3.8.10](https://www.python.org/downloads/release/python-3810/)|

### 2.3.2 Verwendete Python-Pakete und Versionen

Im Skript [Setup_and_fill_Database.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/bd97f762f2b732088502f529def3a189b0f6f5b2/Code/Setup_and_fill_Database.ipynb) wurden folgende Pakete verwendet:
| Paket | Version | Verwendung |
|----------|----------|----------|
| sqlite3 | 3.31.1 | Datenbankinteraktion (z.B. Anbindung, Änderung, Operationen)
| pandas | 1.3.5 | Datenanalyse, Data Wrangling, Einlesen von csv-Dateien |
| csv | -----| Inkorporiert in die Standard-Python-onboard-Bibliothek in [PEP 305](https://peps.python.org/pep-0305/) <br> Genutzt für das Handling von csv-Dateien|
|google.colab |1.0.0| Zum Mounten von Google-Drive-Ordnern und Verzeichnissen|

Im Skript [ETL_Process.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/bd97f762f2b732088502f529def3a189b0f6f5b2/Code/ETL_Process.ipynb) wurden folgende Pakete verwendet:
| Paket | Version | Verwendung |
|----------|----------|----------|
| sqlite3 | 3.31.1 | Datenbankinteraktion (z.B. Anbindung, Änderung, Operationen)
| pandas | 1.3.5 | Datenanalyse, Data Wrangling, Einlesen von csv-Dateien |
|google.colab |1.0.0| Zum Mounten von Google-Drive-Ordnern und Verzeichnissen|
|hashlib| ----- | Zum Verschlüsseln der Patienten-Ids mittels SHA256, Standard-Python-onboard-Bibliothek <br> Python-Doku: [hashlib](https://docs.python.org/release/3.8.10/library/hashlib.html)|
|random| ----- | Erzeugt pseudo-randomisierte Zahlen, welche als Salt für die SHA256-Hash verwendet werden,<br> Standard-Python-oboard-Bibliothek, Python-Doku: [random](https://docs.python.org/release/3.8.10/library/random.html)|

Im Skript [Data_Analysis.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/bd97f762f2b732088502f529def3a189b0f6f5b2/Code/Data_Analysis.ipynb) wurden folgende Pakete verwendet:
| Paket | Version | Verwendung |
|----------|----------|----------|
| sqlite3 | 3.31.1 | Datenbankinteraktion /z.B. Anbindung, Änderung, Operationen)|
| pandas | 1.3.5 | Datenanalyse, Daten Wrangling, Einlesen von csv-Dateien |
| google.colab |1.0.0 | Zum Mounten von Google-Drive-Ordnern und Verzeichnissen |
| numpy | 1.21.6 | Handhabung von Vektoren, Matrizen oder generell großen, mehrdimensionalen Arrays, Implementierung numerischer Funktionen|
| matplotlib | 3.2.2 | Graphische Darstellung von Analyseergebnissen |
| seaborn | 0.11.2 | Graphische Darstellung von Analyseergebnissen |
| sklearn | 3.2.2 | Implementierung von statistischen Analyseverfahren sowie von Machine Learning Modellen |

## Weitere Software
Folgende zusätzliche Software wurde für die Entwicklung und das Testen benutzt:
| Software | Version | Verwendung |
|----------|----------|----------|
| DB Browser for SQLite | 3.12.2 | Betrachten der erstellten Datenbanken <br>sqlite onboard Version 3.35.5.
