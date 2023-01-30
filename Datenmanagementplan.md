# Datenmanagementplan

## 1. Administrative Daten

### 1.1 Projektinformationen
|  | Details |
| ----------- | ----------- |
| **Projektname** | DMA2023TeamA |
| **Projekttitel** | |
| **Projektbeschreibung** | |
| **Zielsetzung & Fragestellungen** | |
| **Schlagwörter** | Forschungsdatenmanagement, synthetische Daten, Brustkrebs|
| **Projektlaufzeit** | 09.01.2023 - 19.02.2023 |
| **Rahmenbedingungen** | Projektarbeit im Modul _Datenmanagement und Archivierung im Umfeld der Forschung_ <br> im berufsbegleitenden Masterstudiengang _Biomedizinische Informatik und Data Science_ |
| **Finanzierung** | keine |

## 1.2 Dokumentinformationen

| Version | Datum | Änderungen | Verantwortliche:r |
| ----------- | ----------- | ----------- | ----------- |
| v0.1 | 19-01-2023 | erster Entwurf | JV |
| v0.2 | 22-01-2023 | Ergänzungen Abschnitt 3 | JV |
| v0.3 | 30-01-2023 | Ergänzung Abschnitt 3.2.1, Namenskonventionen für<br> Dateien / Ordner / weitere Strukturen <br> im GitHub Repository| TH |


## 2. Verantwortlichkeiten

| Name | Rolle | Institution | Kontaktdaten |
| ----------- | ----------- | ----------- | ----------- |
| Jessica Vasseur | Forscherin | Johann Wolfgang Goethe-Universität Frankfurt <br> Institut für Medizininformatik | jessica.vasseur@master-bids.de <br> [ORCID 0000-0002-7378-9829](https://orcid.org/0000-0002-7378-9829)|
| Regina Fischer | | | |
| Tobias Herath | Forscher | LGC Axolabs GmbH <br> Nucleic Acid Therapeutics | tobias.herath@master-bids.de <br> |

**_ToDo: bitte Kontaktdaten ergänzen; auch Max Fünfgeld als quasi Projektleiter angeben?_**

## 3. Datenmanagement

### 3.1 Datenerhebung und Datenverarbeitung

#### 3.1.1 Datengrundlage

Datengrundlage des Projekts ist ein existierender Datensatz aus synthetischen Patientendaten. Dieser wurde mit dem Tool [Synthea](https://github.com/synthetichealth/synthea) generiert ([Walonoski et al. 2018](https://doi.org/10.1093/jamia/ocx079)) und enthält unter anderem Informationen zu Diagnosen, Medikation, Prozeduren, medizinischen Begegnungen und sozialen Determinanten fiktiver Patienten. Die Patientenmodelle stammen dabei aus modellierten Ereignissen anhand realer Statistiken, welche von CDC, NIH und anderen Forschungsquellen stammen.

Der verfügbare Datensatz umfasst Daten von 1019 Brustkrebspatient:innen und wird in Form von 16 CSV Dateien (siehe [Quelldaten](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Daten/Quelldaten)) bereitgestellt. Eine detaillierte Beschreibung der Dateien und Inhalte findet im Wiki unter [Quelldatenmodell](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Quelldatenmodell). 

Eine Sekundärnutzung der mit Synthea generierten Daten, z.B. in Wissenschaft, Forschung, Industrie oder Politik, ist generell kostenlos und ohne Einschränkungen in Bezug auf Datenschutz oder Datensicherheit möglich.

Da es sich um rein synthetische Daten handelt, fällt die Verarbeitung der mit Synthea generierten Daten - im Gegensatz zu echten Gesundheitsdaten als besondere Kategorie personenbezogener Daten - nicht unter Artikel 9 der Datenschutzgrundverordnung (DSGVO).

**_ToDo: weitere Informationen zur Rechtsgrundlage der Datenverarbeitung ergänzen_**

#### 3.1.3 Datenbeschreibung

Im Projekt werden die folgenden Arten von Daten verarbeitet, generiert und gespeichert; dabei werden zwecks Interoperabilität weitestgehend software- und betriebssystemunabhängige Standard-Dateiformate verwendet:

| Datenart | Details | Format(e) |
| ----------- | ----------- | ----------- |
| **Quelldaten** | von Synthea bereitgestellte Tabellen mit Rohdaten | .csv |
| **Primärdaten, Sekundärdaten** | SQLite Datenbank, extrahierte Tabellen | .db, .csv |
| **Code** | SQL Statements, Colab Notebooks, Python Skripte | .ipynb, .sql, .py |
| **Dokumentation** | Metadaten, Diagramme | .md, .pdf, .png |
| **Ergebnisse** | Tabellen, Abbildungen, Berichte | .csv, .png, .pdf, .md | 

Da es sich um einen relativ kleinen Datensatz (ca. 1000 Patient:innen) handelt, liegt der Umfang der verarbeiteten Daten voraussichtlich bei <1 GB.

**_ToDo: Überarbeitung der Tabelle im Laufe des Projekts, ggf. Ergänzung weiterer Datenarten und Dateiformate_**


#### 3.1.3 Datenverarbeitung & Datenanalyse

Im Wiki findet sich unter [Datenverarbeitung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenverarbeitung) ein Überblick über die Datenverarbeitung innerhalb des Projekts; die einzelnen Verarbeitungsschritte sind auf den jeweiligen Unterseiten im Detail beschrieben mit Links zu den entsprechenden Inhalten. 

Die Datenverarbeitung umfasst die folgenden Schritte:
* Import der Quelldaten in eine SQLite-Datenbank [Wiki](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankerstellung)
* ETL-Prozess zur Extraktion und Transformation der Forschungsdaten und Erstellung eines Data Warehouses [Wiki](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/ETL-Prozess)
* Durchführung der erforderlichen Anonymisierungs- & Pseudonymisierungsschritte
* Analyse der Forschungsdaten

#### 3.1.4 Datenanalyse

Im Wiki findet sich unter [Datenanalyse](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenverarbeitung) ein Überblick über die Datenanalyse innerhalb des Projekts. Dies umfasst generelle Analysen des Datensatzes, beispielsweise in Hinblick auf die Datenqualität und deskriptive Statistiken, sowie spezifische Analysen in Bezug auf die Forschungsfrage. 

**_ToDo: im Laufe des Projekts weitere Informationen zur Datenverarbeitung und Analyse ergänzen_**

#### 3.1.5 Datenqualität

Die Prüfung der Datenqualität umfasst beispielsweise die folgenden Schritte:

* Prüfung auf Duplikate (mehrfach vorliegende Datensätze)
* Prüfung auf Vollständigkeit der Daten (leere Datensätze, fehlende Werte)
* Prüfung auf Plausibilität

Eine detaillierte Beschreibung der verwendeten Methoden und Ergebnisse findet im Wiki unter [Datenqualität](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenqualit%C3%A4t).

**_ToDo: im Laufe des Projekts weitere Informationen zur Prüfung der Datenqualität ergänzen_**

### 3.2 Datenspeicherung und Datenzugriff

#### 3.2.1 Dateiorganisation

Die Organisation der Dateien innerhalb des öffentlichen Git Repositories und der projektinternen Google Drive Ablage erfolgt in einer hierarchisch klar organisierten Verzeichnisstruktur:
* **Code** für die generierten und verwendeten Skripte
* **Daten** für die bereitgestellten und erzeugten Datensätze
* **Dokumentation** für die projektbezogene Dokumentation der Daten und Datenverarbeitung
* **Ergebnisse** für die Ergebnisse der Analyse

Bei der Benennung der erzeugten Dateien werden die folgenden Konventionen eingehalten: 

**Namenskonventionen für Dateien**
| Datei | Namenskonvention | Zusätzliche Bemerkungen |
| ----------- | ----------- | ----------- |
| [csv-Quelldateien](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Daten/Quelldaten) | - Dateiname in Kleinbuchstaben | - von Synthea bereitgestellte Tabellen mit Rohdaten,<br> Benamung war vorgegeben |
| [Google Colab Jupyter-Notebooks](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Code) | - Dateiname in Englisch<br> - Dateinamen aus mehreren Wörtern,<br> getrennt durch Unterstriche, erlaubt | - Die jeweilige Version des Skriptes wird im Skript selbst<br> festgehalten und aktualisiert ([Beispiel](https://vscode.dev/github.com/Fuenfgeld/DMA2023TeamA/blob/bd97f762f2b732088502f529def3a189b0f6f5b2/Code/Setup_and_fill_Database.ipynb#C2))<br> - Datum des Skriptes, an welchem es kompiliert wurde,<br> wird im Skript im Format DD/MM/YYYY festgehalten ([Beispiel](https://vscode.dev/github.com/Fuenfgeld/DMA2023TeamA/blob/bd97f762f2b732088502f529def3a189b0f6f5b2/Code/Setup_and_fill_Database.ipynb#C2)) |
| [Schemata (Bilddateien)](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Dokumentation) | - Dateiname aus mehreren Wörtern, <br> getrennt durch Unterstriche, erlaubt <br> - Versionsnummer der Bilddateien steht als "_v(X)" am<br> Dateinamenende, mit (X) = laufender Versionsnummer | --------- |


**Namenskonventionen für Ordnerstrukturen in GitHub**
* Der Name der [Ordner](https://github.com/Fuenfgeld/DMA2023TeamA) im GitHub-Repository ist in deutscher Sprache. Er darf aus mehreren, durch Unterstrichen voneinander getrennten Wörtern, bestehen.


**Weitere Namenskonventionen**
| Struktur | Namenskonvention | Zusätzliche Bemerkungen |
| ----------- | ----------- | ----------- |
| [Branches](https://github.com/Fuenfgeld/DMA2023TeamA/branches) | - Branches werden, analog zu den [Skripten](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Code), in englischer Sprache benannt <br> - Der Name darf aus mehreren Wörtern, getrennt <br> durch Unterstriche, bestehen  |  |


Die Versionskontrolle erfolgt durch die Verwendung von Git als Versionskontrollsystem. Änderungen an existierenden Daten oder Code erfolgen üblicherweise in Branches um Konflikte zu vermeiden. Änderungen innerhalb der Arbeitskopien in der projektinternen Google Drive Ablage werden ebenfalls durch Google nachverfolgt und können bei Bedarf zurückgesetzt werden. Anpassungen an den Arbeitskopien werden regelmäßig in das öffentliche Git Repository gepusht.  Zusätzlich können erzeugte Dokumente durch versionsspezifische Suffixe (_v1 etc.) eindeutig identifiziert werden, falls es notwendig sein sollte, frühere Versionen parallel zu speichern. 

#### 3.2.2 Datenspeicherung

Für die Speicherung der Daten werden die folgenden Strukturen verwendet: 
* projektinterne Google Drive Ablage mit Zugriff für alle am Projekt Beteiligten
* ein durch die Projektleitung verwaltetes öffentliches GitHub Repository

Backups der in der Google Drive Ablage gespeicherten Daten werden durch Google durchgeführt. 

Backups der im GitHub Repository gespeicherten Daten werden durch die am Projekt beteiligten in Form von lokalen Kopien ("Klone") des Repositories erstellt. 

**_ToDo: brauchen wir noch mehr Informationen zu Backups?_**

#### 3.2.3 Datenzugriff

Alle Projektbeteiligte haben Zugriff auf alle im Projekt verarbeiteten Daten. 

**projektinterne Google Drive Ablage**
* Leserechte: alle Projektbeteiligte
* Schreibrechte: alle Projektbeteiligte
* Adminrechte: alle Projektbeteiligte

**öffentliches GitHub Repository**
* Leserechte: Öffentlichkeit
* Schreibrechte: alle Projektbeteiligte
* Adminrechte: Projektleitung

Es erfolgen keine weiteren technischen und organisatorischen Maßnahmen zum Schutz der verarbeiteten Daten. 

### 3.3 Dokumentation und Metadaten

Die Dokumentation der Daten und Datenverarbeitung erfolgt im öffentlichen Wiki des GitHub Repositories sowie in Form von separaten Dateien innerhalb des GitHub Repositories.  

* Metadaten zum Projekt
* Metadaten zu den verwendeten und erzeugten Daten(sätzen)
* Dokumentation der technischen Infrastruktur (Packages, Versionen)

**_ToDo: weitere Punkte sowie Details ergänzen, Dokumentation auch innerhalb des Repositories statt nur Wiki?_**


#### 3.3.x Standardterminologien / Ontologien

| Standard | Verwendung |
| ----------- | ----------- |
| [SNOMED-CT](https://www.snomed.org/snomed-ct/Use-SNOMED-CT) | Diagnosen, Prozeduren |
| [RxNorm](https://www.nlm.nih.gov/research/umls/rxnorm/index.html) | Medikation |
| [CVX](https://www2a.cdc.gov/vaccines/iis/iisstandards/vaccines.asp?rpt=vg) | Immunisierungen |
| [LOINC](https://loinc.org/) | Mess- oder Laborwerte |

**_ToDo: zusätzliche Informationen zu verwendeten Standards ergänzen, ggf. angeben in welchen Tabellen_**


### 3.4 Data Access and Data Sharing
#### 3.4.1 Veröffentlichung

Alle in diesem Projekt verarbeiteten und erzeugten Daten werden mit Abschluss des Projekts öffentlich verfügbar gemacht. 

**_ToDo: Macht es Sinn die Quelldaten als "sensitiv" einzustufen, da sie im Prinzip Patientendaten enthalten wenn auch von fiktiven Patienten, und diese nicht öffentlich zur Verfügung zu stellen?**

Die Veröffentlichung und Bereitstellung der Daten erfolgt über das öffentliche GitHub Repository [Fuenfgeld/DMA2023TeamA](https://github.com/Fuenfgeld/DMA2023TeamA).
* GitHub Repository (Erstellung eines Releases, DOI)

**_ToDo: ggf. zusätzliche Veröffentlichung ausgewählter Daten in einem Forschungsdatenrepository z.B. Zenodo, Dataverse; Generierung einer eindeutigen ID z.B. DOI https://docs.github.com/en/repositories/archiving-a-github-repository/referencing-and-citing-content**

Die Daten werden unter der folgenden Lizenz zur Verfügung gestellt: 

**_ToDo: Lizenz ergänzen und im Repository entsprechend anpassen - MIT License, Creative Commons License?**

Die Daten werden entsprechend der FAIR Prinzipien organisiert und bereitgestellt:

* Findable: 
* Accesible:
* Interoperable:
* Reusable: 

**_ToDo: Informationen, ggf. Deteils zu den FAIR Prinzipien und deren Erfüllung ergänzen**


#### 3.4.2 Langzeitarchivierung

GitHub Repository als Möglichkeit für Langzeitarchivierung?

Forschungsdaten: Archivierung für mindestens 10 Jahre nach Projektabschluss (GWP der DFG)

**_ToDo: Abschnitt ausformulieren**