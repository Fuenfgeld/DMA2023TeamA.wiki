# Systemumgebung

## Einleitung

Die Arbeiten für dieses Projekt wurden in bestimmten Umgebungen, mit verschiedener Software und in der Programmiersprache [Python](https://www.python.org/) durchgeführt. Im Folgenden finden Sie eine differenzierte Auflistung und Beschreibung. 

## 1. Verwaltung der Rohdaten

### 1.1 Rohdaten

Rohdaten für das Projekt wurden im Ordner [Daten](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Daten) im einem öffentlichen GitHub Repository, sowie in einer geteilten [Google Drive Ablage](https://drive.google.com/drive/folders/1IvZ1BXfn_-s6OpOXp0Pn-_h6aTluPNLT) gespeichert und sind über GitHub frei zugänglich. Informationen über die Daten und weswegen eine öffentliche Speicherung unbedenklich ist, können dem Datenmanagementplan [3.1.1 "Datengrundlage"](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenmanagementplan#311-datengrundlage) entnommen werden. 
Sowohl für die projektinterne Google Drive Ablage, als auch das GitHub Repository sind keine Versionsnummern bekannt. Die beiden Tools können kostenlos, nach Erstellung eines Accounts auf der respektiven Plattform, genutzt werden; Zugriff auf das GitHub Repository ist auch ohne einen GitHub-Account möglich. 
Die Rohdaten werden im Skript [Setup_and_fill_Database.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Setup_and_fill_Database.ipynb) ([Direktlink Google Colab](https://colab.research.google.com/drive/17IdUgHlXu3w-wavF39_HzXBNMvKY2slT)) weiterverarbeitet. Dieses greift auf die in der [Google Drive Ablage](https://drive.google.com/drive/folders/1IvZ1BXfn_-s6OpOXp0Pn-_h6aTluPNLT) gespeicherten Daten zu und transferiert diese in eine Datenbank. Informationen über die Python-Version des Skripts, sowie die im Skript verwendeten Python-Pakete können Sie dem Abschnitt [2.3](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Systemumgebung#23-programmiersprachen-und-pakete) entnehmen. In Abschnitt [1.2](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Systemumgebung#12-rohdaten-datenbank) finden Sie Informationen über die Quelldatenbank. 

### 1.2 Quelldatenbank

Inhalte bestimmter Rohdatentabellen (eine Auflistung der übertragenen Tabellen finden Sie [hier](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema#datenbankschema)) wurden mit dem Skript [Setup_and_fill_Database.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Setup_and_fill_Database.ipynb) ([Direktlink Google Colab](https://colab.research.google.com/drive/17IdUgHlXu3w-wavF39_HzXBNMvKY2slT)) in die Quelldatenbank (source_breast_cancer.db) geladen.
Die Datenbank liegt in der zentralen [Google Drive Ablage](https://drive.google.com/drive/folders/1k5cfjGXjNHmwQkydzjTdVHoBvCniBU_W). 
Als Datenbankmanagementsystem wurde [sqlite](https://www.sqlite.org/index.html) in der Version [3.40.1](https://sqlite.org/releaselog/3_40_1.html) verwendet.

### 1.3 Data Warehouse-Datenbank

Zur Erstellung einer für Analysen optimierte OLAP-Datenbank in Form eines Data Warehouse, die für die Auswertung der Daten und die Beantwortung der [Forschungsfrage](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Forschungsfrage) verwendet wird, war ein ETL-Prozess, realisiert über das Skript [ETL_Process.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/ETL_Process.ipynb) ([Direktlink Google Colab](https://colab.research.google.com/drive/1P-eQi1vysr8FORgWgU3Qk2y2AploQfDt)) nötig. Der ETL-Prozess extrahiert Daten aus der Quelldatenbank, transformiert diese und lädt sie in eine Data Warehouse-Datenbank (siehe [ETL-Prozess](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/ETL-Prozess). Die resultierende Data Warehouse-Datenbank (DWH_breast_cancer.db) wurde im zentralen [Google Shared Drive](https://drive.google.com/drive/folders/1k5cfjGXjNHmwQkydzjTdVHoBvCniBU_W) abgelegt. Als Datenbankmanagementsystem wurde [sqlite](https://www.sqlite.org/index.html) in der Version [3.40.1](https://sqlite.org/releaselog/3_40_1.html) verwendet.

### 1.4 ER-Diagramme und Schemas

Im GitHub Repository dieses Projekts finden Sie im Ordner [Dokumentation](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Dokumentation)  ER-Diagramme und Schemata zur Quelldatenbank aus [1.2](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Systemumgebung#12-rohdaten-datenbank) und der Data Warehouse-Datenbank aus [1.3](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Systemumgebung#13-data-warehouse-datenbank). 

## 2. Verwaltung von Skripten und Skriptprogrammierung

### 2.1 Speicherort und Versionsverwaltung

Als zentraler Speicherort für das Arbeiten, Austauschen, Versionisieren und Anpassen von Skripten wurde der Ordner [Code](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Code) im GitHub Repository dieses Projekts benutzt. Alle Änderungen an den Skripten wurden in verschiedenen [Feature Branches](https://github.com/Fuenfgeld/DMA2023TeamA/branches) realisiert, welche mittels [Pull Requests](https://github.com/Fuenfgeld/DMA2023TeamA/pulls) in den [Main Branch](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main) gemerged wurden. 

### 2.2 Entwicklungsumgebung

Skripte wurden in der [Jupyter-Notebook](https://jupyter.org/)-like Anwendung [Google Colaboratory](https://colab.research.google.com/) in der Programmiersprache [Python](https://www.python.org/) geschrieben. Es wurde die [Google Colaboratory Version vom 12-Januar-2023](https://colab.research.google.com/notebooks/relnotes.ipynb) verwendet. 

### 2.2.1 Cloud Development und Hardware

Da die [Skripte](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Code) in [Google Colaboratory](https://colab.research.google.com/) entwickelt wurden, war keine dedizierte Hardware und kein dediziertes Hosting der Entwicklungsumgebung notwendig. Google stellt für das Ausführen und Entwickeln der Skripte eine Serverstruktur zur Verfügung. 

### 2.3 Programmiersprachen und Pakete

Als Programmiersprache wurde ausschließlich [Python](https://www.python.org/) verwendet. Die genutzten Python-Pakete und die Python-Version, welche in den jeweiligen [Skripten](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Code) genutzt wurden, finden Sie in den folgenden Abschnitten.

### 2.3.1 Python Versionen

| Skript | Python Version |
|----------|----------|
|[Setup_and_fill_Database.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Setup_and_fill_Database.ipynb)|[Python 3.8.10](https://www.python.org/downloads/release/python-3810/)|
|[ETL_Process.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/ETL_Process.ipynb)|[Python 3.8.10](https://www.python.org/downloads/release/python-3810/)|
|[Data_Analysis.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Data_Analysis.ipynb)|[Python 3.8.10](https://www.python.org/downloads/release/python-3810/)|

### 2.3.2 Verwendete Python-Pakete und Versionen

Im Skript [Setup_and_fill_Database.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Setup_and_fill_Database.ipynb) ([Direktlink Google Colab](https://colab.research.google.com/drive/17IdUgHlXu3w-wavF39_HzXBNMvKY2slT)) wurden folgende Pakete verwendet:
| Paket | Version | Verwendung |
|----------|----------|----------|
| sqlite3 | 3.31.1 | Datenbankinteraktion (z.B. Anbindung, Änderung, Operationen)
| pandas | 1.3.5 | Datenanalyse, Data Wrangling, Einlesen von csv-Dateien |
| csv | -----| Inkorporiert in die Standard-Python-onboard-Bibliothek in [PEP 305](https://peps.python.org/pep-0305/) <br> Genutzt für das Handling von csv-Dateien|
|google.colab |1.0.0| Zum Mounten von Google-Drive-Ordnern und Verzeichnissen|

Im Skript [ETL_Process.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/ETL_Process.ipynb) ([Direktlink Google Colab](https://colab.research.google.com/drive/1P-eQi1vysr8FORgWgU3Qk2y2AploQfDt)) wurden folgende Pakete verwendet:
| Paket | Version | Verwendung |
|----------|----------|----------|
| sqlite3 | 3.31.1 | Datenbankinteraktion (z.B. Anbindung, Änderung, Operationen)
| pandas | 1.3.5 | Datenanalyse, Data Wrangling, Einlesen von csv-Dateien |
|google.colab |1.0.0| Zum Mounten von Google-Drive-Ordnern und Verzeichnissen|
|hashlib| ----- | Zum Verschlüsseln der Patienten-Ids mittels SHA256, Standard-Python-onboard-Bibliothek <br> Python-Doku: [hashlib](https://docs.python.org/release/3.8.10/library/hashlib.html)|
|random| ----- | Erzeugt pseudo-randomisierte Zahlen, welche als Salt für die SHA256-Hash verwendet werden,<br> Standard-Python-oboard-Bibliothek, Python-Doku: [random](https://docs.python.org/release/3.8.10/library/random.html)|

Im Skript [Data_Analysis.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Data_Analysis.ipynb) ([Direktlink Google Colab](https://colab.research.google.com/drive/183bHht6WuwqKJTgEl2U4F0ys4JkRzK9v)) wurden folgende Pakete verwendet:
| Paket | Version | Verwendung |
|----------|----------|----------|
| sqlite3 | 3.31.1 | Datenbankinteraktion z.B. Anbindung, Änderung, Operationen)|
| pandas | 1.3.5 | Datenanalyse, Datenaufbereitung |
| google.colab |1.0.0 | Zum Mounten von Google-Drive-Ordnern und Verzeichnissen |
| numpy | 1.22.4 | Handhabung von Vektoren, Matrizen oder generell großen, mehrdimensionalen Arrays, Implementierung numerischer Funktionen|
| matplotlib | 3.7.0 | Graphische Darstellung von Analyseergebnissen |
| seaborn | 0.11.2 | Graphische Darstellung von Analyseergebnissen |
| sklearn | 1.0.2 | Implementierung von statistischen Analyseverfahren sowie von Machine Learning Modellen |

## Weitere Software
Folgende zusätzliche Software wurde für die Entwicklung und das Testen benutzt:
| Software | Version | Verwendung |
|----------|----------|----------|
| DB Browser for SQLite | 3.12.2 | Betrachten der erstellten Datenbanken sqlite onboard Version 3.35.5.
