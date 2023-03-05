# Datenmanagementplan

## 1. Administrative Daten

### 1.1 Projektinformationen
|  | Details |
| ----------- | ----------- |
| **Projektname** | DMA2023TeamA |
| **Projekttitel** | KraS - Krebs als Schuldenfalle |
| **Projektbeschreibung** | Im Projekt werden die Kosten für medizinische Behandlungen zwischen Brustkrebspatientinnen und -patienten und Patientinnen oder Patienten mit vergleichbaren Diagnosen aber keiner Brustkrebserkrankung verglichen. |
| **Zielsetzung & Fragestellungen** | Ziel des Projekts ist es den finanziellen Schaden für die Patientinnen und Patienten selber und ihre Versicherungen zu analysieren <br>(s. [Forschungsfrage](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Forschungsfrage)) |
| **Schlagwörter** | Forschungsdatenmanagement, synthetische Daten, Brustkrebs |
| **Projektlaufzeit** | 09.01.2023 - 10.03.2023 |
| **Rahmenbedingungen** | Projektarbeit im Modul _[Datenmanagement und Archivierung im Umfeld der Forschung](https://www.master-bids.hs-mannheim.de/studienangebot/datenmanagement-und-archivierung-im-umfeld-der-forschung.html)_ im berufsbegleitenden Masterstudiengang _[Biomedizinische Informatik und Data Science](https://www.master-bids.hs-mannheim.de/)_ der [Hochschule Mannheim](https://www.hs-mannheim.de/), in Kooperation mit der [Graduate School Rhein-Neckar](https://gsrn.de/) und dem [MIRACUM Konsortium](https://www.miracum.org/) der [Medizininformatik-Initative](https://www.medizininformatik-initiative.de/). |
| **Finanzierung** | keine |

## 1.2 Dokumentinformationen

| Version | Datum | Änderungen | Verantwortliche:r |
| ----------- | ----------- | ----------- | ----------- |
| [v0.1](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenmanagementplan/e6b7bc1c9e9041f280820703d82ee7857c0a7b3e) | 19-01-2023 | erster Entwurf | JV |
| [v0.2](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenmanagementplan/44adeee668263d3e38518b0fbc92a7748d5611f1) | 22-01-2023 | Ergänzungen Abschnitt 3 | JV |
| [v0.3](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenmanagementplan/50529b61fcb1e0cc3026e91938f9e3c974d62cdd) | 30-01-2023 | Ergänzung Abschnitt 3.2.1, Namenskonventionen für Dateien / Ordner / weitere Strukturen im GitHub Repository| TH |
| [v0.4](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenmanagementplan/307889453a77fec28a4f54cdb76c227a1633e33d) | 12-02-2023 | Ergänzung Projektinformationen, Abschnitt 3.3 + 3.4 | JV |
| [v1.0](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenmanagementplan/f8711756595e645317f34bc57a449065341d77aa) | 26-02-2023 | Finalisierung, Anpassung Projektlaufzeit | JV |
| [v1.1](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenmanagementplan/) | 27-02-2023 | Revision Abschnitt 3 für Finalisierung | JV |


## 2. Verantwortlichkeiten

| Name | Rolle | Institution | Kontaktdaten |
| ----------- | ----------- | ----------- | ----------- |
| Dr. Jessica Vasseur | Forscherin | Johann Wolfgang Goethe-Universität Frankfurt <br> Institut für Medizininformatik | jessica.vasseur@master-bids.de <br> [ORCID 0000-0002-7378-9829](https://orcid.org/0000-0002-7378-9829)|
| Dr. Regina Fischer | Forscherin | Uniklinikum Regensburg | regina.fischer@master-bids.de |
| Tobias Herath | Forscher | LGC Axolabs GmbH <br> Nucleic Acid Therapeutics | tobias.herath@master-bids.de |

## 3. Datenmanagement

### 3.1 Datenerhebung und Datenverarbeitung

#### 3.1.1 Datengrundlage

Datengrundlage des Projekts ist ein existierender Datensatz aus synthetischen Patientendaten. Dieser wurde mit dem Tool [Synthea](https://github.com/synthetichealth/synthea) generiert ([Walonoski et al. 2018](https://doi.org/10.1093/jamia/ocx079)) und enthält unter anderem Informationen zu Diagnosen, Medikation, Prozeduren, medizinischen Begegnungen und sozialen Determinanten fiktiver Patienten. Die Patientenmodelle stammen dabei aus modellierten Ereignissen anhand realer Statistiken, welche von CDC, NIH und anderen Forschungsquellen stammen.

Der verfügbare Datensatz umfasst Daten von 1019 Brustkrebspatient*innen und wird in Form von 16 CSV Dateien (siehe [Quelldaten](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Daten/Quelldaten)) bereitgestellt. Eine detaillierte Beschreibung der Dateien und Inhalte findet sich im Wiki unter [Quelldatenmodell](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Quelldatenmodell). 

#### 3.1.2 Nutzungseinschränkungen

Eine Sekundärnutzung der mit Synthea generierten Daten, z.B. in Wissenschaft, Forschung, Industrie oder Politik, ist generell kostenlos und ohne Einschränkungen in Bezug auf Datenschutz oder Datensicherheit möglich. Da es sich um rein synthetische Daten zu fiktiven Patienten ohne Bezug zu reellen Personen handelt, fällt die Verarbeitung der mit Synthea generierten Daten - im Gegensatz zu echten personenbezogenen Daten und Gesundheitsdaten als besondere Kategorie personenbezogener Daten - nicht unter die [Datenschutzgrundverordnung (DSGVO)](https://dsgvo-gesetz.de/). Trotzdem sollten die im Projekt verarbeiteten Daten im Rahmen der weiteren Verarbeitung wie echte retrospektive Patientendaten behandelt werden. Daher wurde im Rahmen des Projekts auch eine [Datenschutz-Folgenabschätzung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenschutz-Folgenabsch%C3%A4tzung) (DSFA) durchgeführt, um die mit der Datenverarbeitung verbundenen Risiken zu identifizieren und erforderliche Abhilfemaßnahmen zu implementieren.

#### 3.1.3 Datenbeschreibung

Im Projekt werden die folgenden Arten von Daten generiert, verarbeitet und gespeichert; dabei werden zwecks Interoperabilität weitestgehend software- und betriebssystemunabhängige Standard-Dateiformate verwendet:

| Datenart | Details | Format(e) |
| ----------- | ----------- | ----------- |
| **Quelldaten** | von Synthea bereitgestellte Tabellen mit Rohdaten | .csv |
| **Primärdaten, Sekundärdaten** | SQLite Datenbank, extrahierte Analysetabellen | .db, .csv |
| **Code** | Colab Notebooks, SQL Statements | .ipynb, .sql |
| **Dokumentation** | Metadaten, Diagramme | .md, .png |
| **Ergebnisse** | Tabellen, Abbildungen | .csv, .png | 

Da es sich um einen relativ kleinen Datensatz (ca. 1000 Patient*innen) handelt, liegt der Umfang der verarbeiteten Daten voraussichtlich bei <0,5 GB.

#### 3.1.4 Datenverarbeitung

Die Datenverarbeitung innerhalb des Projekts umfasst die folgenden Schritte, die im Wiki auf den jeweiligen Unterseiten unter dem Punkt "Datenverarbeitung" im Detail beschrieben werden mit Links zu den entsprechenden Inhalten:

1. [Erstellung Quelldatenbank](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Erstellung-Quelldatenbank): Import der Quelldaten in eine SQLite-Datenbank mithilfe des Skripts [Setup_and_fill_Database.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Setup_and_fill_Database.ipynb) ([Direktlink Google Colab](https://colab.research.google.com/drive/17IdUgHlXu3w-wavF39_HzXBNMvKY2slT))
2. [ETL Prozess](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/ETL-Prozess): Extraktion und Transformation der Daten und Import in ein Data Warehouse mithilfe des Skripts [ETL_Process.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/ETL_Process.ipynb) ([Direktlink Google Colab](https://colab.research.google.com/drive/1P-eQi1vysr8FORgWgU3Qk2y2AploQfDt))
3. [Anonymisierung und Pseudonymisierung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Anonymisierung-und--Pseudonymisierung): Reduzierung auf relevante personenezogene Daten und Pseudonymisierung der enthaltenen identifizierenden Daten während der Transformation mithilfe des Skripts [ETL_Process.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/ETL_Process.ipynb) ([Direktlink Google Colab](https://colab.research.google.com/drive/1P-eQi1vysr8FORgWgU3Qk2y2AploQfDt))
4. [Datenbankschema Data Warehouse](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema-Datawarehouse): Erstellung einer Data Warehouse-Datenbank für Analysezwecke mithilfe des Skripts [ETL_Process.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/ETL_Process.ipynb) ([Direktlink Google Colab](https://colab.research.google.com/drive/1P-eQi1vysr8FORgWgU3Qk2y2AploQfDt))

#### 3.1.5 Datenanalyse

Im Wiki findet sich unter dem Punkt "Datenanalyse" ein Überblick über die Datenanalyse innerhalb des Projekts. Dies umfasst Informationen zur Datenausleitung und -aufbereitung in Vorbereitung der Analyse, generelle Analysen des Datensatzes, beispielsweise in Hinblick auf die Datenqualität und deskriptive Statistiken, sowie spezifische Analysen in Bezug auf die Forschungsfrage. 

Die Datenanalyse mithilfe des Skripts [Data_Analysis.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Data_Analysis.ipynb) ([Direktlink Google Colab](https://colab.research.google.com/drive/183bHht6WuwqKJTgEl2U4F0ys4JkRzK9v)) umfasst die folgenden Schritte:

1. [Datenausleitung und Datenaufbereitung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenausleitung-und-Datenaufbereitung) 
* Ausleitung der Daten aus der Data Warehouse-Datenbank per SQL-Abfrage ([Datenausleitung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenausleitung-und-Datenaufbereitung#datenausleitung-aus-data-warehouse-datenbank))
* Aufbereitung der ausgeleiteten Daten mithilfe von Python Pandas ([Datenaufbereitung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenausleitung-und-Datenaufbereitung#initiale-eda-und-datenaufbereitung))
* Verifizierung der ausgeleiteten und aufbereiteten Daten mittels Checksummen-Analyse ([Verifizierung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenausleitung-und-Datenaufbereitung#verifizierung-der-daten-per-checksummen))

2. [Datenanalyse und Interpretation der Ergebnisse](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Analyseergebnisse)
* Explorative Datenanalyse (EDA) zur Analyse der [Datenqualität](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenqualit%C3%A4t) und als [Überblick über den Datensatz](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Analyseergebnisse#explorative-datenanalyse-eda)
* Auswertung und Machine Learning zur Beantwortung der Forschungsfrage ([Analyseergebnisse](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Analyseergebnisse#ergebnisse))

#### 3.1.6 Datenqualität

Die Prüfung der Datenqualität im Rahmen der Datenanalyse mithilfe des Skripts [Data_Analysis.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Data_Analysis.ipynb) ([Direktlink Google Colab](https://colab.research.google.com/drive/183bHht6WuwqKJTgEl2U4F0ys4JkRzK9v)) umfasst die folgenden Schritte:

* Prüfung auf Duplikate (mehrfach vorliegende Datensätze)
* Prüfung auf Vollständigkeit der Daten (leere Datensätze, fehlende Werte)
* Prüfung auf Plausibilität
* Verifizierung der ausgeleiteten Daten mittels Checksummen

Eine detaillierte Beschreibung der verwendeten Methoden und Ergebnisse findet sich im Wiki unter [Datenausleitung und Datenaufbereitung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Analyseergebnisse#ergebnisse) bzw. [Datenqualität](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenqualit%C3%A4t).

### 3.2 Datenspeicherung und Datenzugriff

#### 3.2.1 Dateiorganisation

Die Organisation der Dateien innerhalb des öffentlichen GitHub Repositories und der projektinternen Google Drive Ablage erfolgt in einer hierarchisch klar organisierten Verzeichnisstruktur:
* **Code** für die generierten und verwendeten Skripte
* **Daten** für die bereitgestellten und erzeugten Datensätze
* **Dokumentation** für die projektbezogene Dokumentation der Daten und Datenverarbeitung
* **Ergebnisse** für die Ergebnisse der Analyse

Bei der Benennung der erzeugten Dateien werden die folgenden Konventionen eingehalten: 

**Namenskonventionen für Dateien**
| Datei | Namenskonvention | Zusätzliche Bemerkungen |
| ----------- | ----------- | ----------- |
| [csv-Quelldateien](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Daten/Quelldaten) | - Dateiname in Kleinbuchstaben | - von Synthea bereitgestellte Tabellen mit Rohdaten,<br> Benamung war vorgegeben |
| [Google Colab Jupyter-Notebooks](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Code) | - Dateiname in Englisch<br> - Dateinamen aus mehreren Wörtern,<br> getrennt durch Unterstriche, erlaubt | - Die jeweilige Version des Skriptes wird im Skript selbst<br> festgehalten und aktualisiert und mit dem zugehörigen GitHub Commit verlinkt ([Beispiel](https://vscode.dev/github.com/Fuenfgeld/DMA2023TeamA/blob/bd97f762f2b732088502f529def3a189b0f6f5b2/Code/Setup_and_fill_Database.ipynb#C2))<br> - Datum des Skriptes, an welchem es kompiliert wurde,<br> wird im Skript im Format DD/MM/YYYY festgehalten ([Beispiel](https://vscode.dev/github.com/Fuenfgeld/DMA2023TeamA/blob/bd97f762f2b732088502f529def3a189b0f6f5b2/Code/Setup_and_fill_Database.ipynb#C2)) |
| [Schemata (Bilddateien)](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Dokumentation) | - Dateiname aus mehreren Wörtern, <br> getrennt durch Unterstriche, erlaubt <br> - Versionsnummer der Bilddateien steht als "_v(X)" am<br> Dateinamenende, mit (X) = laufender Versionsnummer | --------- |

**Namenskonventionen für Ordnerstrukturen**
* Der Name der Ordner im [GitHub Repository](https://github.com/Fuenfgeld/DMA2023TeamA) sowie analog dazu in der internen [Google Drive Ablage](https://drive.google.com/drive/folders/0ABXBGpLS5TwbUk9PVA) ist in deutscher Sprache. Er darf aus mehreren, durch Unterstrichen voneinander getrennten Wörtern, bestehen.

**Weitere Namenskonventionen**
* [Branches](https://github.com/Fuenfgeld/DMA2023TeamA/branches) werden, analog zu den [Skripten](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Code), in englischer Sprache benannt. Der Name darf aus mehreren Wörtern, getrennt durch Unterstriche oder Bindestriche, bestehen

**Versionskontrolle**
Die Versionskontrolle erfolgt durch die Verwendung von Git als Versionskontrollsystem. Änderungen an existierenden Daten oder Code erfolgen üblicherweise in [Branches](https://github.com/Fuenfgeld/DMA2023TeamA/branches), um Konflikte zu vermeiden. Branches werden mithilfe von [Pull Requests](https://github.com/Fuenfgeld/DMA2023TeamA/pulls) nach Prüfung durch eine weitere Person regelmäßig in den [main Branch](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main) gemerged. Änderungen innerhalb der Arbeitskopien in der projektinternen Google Drive Ablage werden ebenfalls durch Google nachverfolgt und können bei Bedarf zurückgesetzt werden. Anpassungen an den Arbeitskopien werden regelmäßig in das öffentliche GitHub Repository gepusht.  

Zusätzlich können erzeugte Dokumente durch versionsspezifische Suffixe (_v1 etc.) eindeutig identifiziert werden, falls es notwendig sein sollte, frühere Versionen parallel zu speichern. Es erfolgt außerdem eine Versionierung der Skripte innerhalb der Google Colab Notebooks mit der Dokumentation wichtiger Änderungen an den erzeugten Skripten und Verlinkung der zugehörigen GitHub Commit. 

#### 3.2.2 Datenspeicherung

Für die Speicherung der Daten werden die folgenden Strukturen verwendet: 
* projektinterne [Google Drive Ablage](https://drive.google.com/drive/folders/0ABXBGpLS5TwbUk9PVA) mit Zugriff für alle am Projekt Beteiligten
* ein durch die Projektleitung verwaltetes öffentliches [GitHub Repository](https://github.com/Fuenfgeld/DMA2023TeamA) mit allen am Projekt Beteiligten als [Contributors](https://github.com/Fuenfgeld/DMA2023TeamA/graphs/contributors)

Backups der in der Google Drive Ablage gespeicherten Daten werden durch Google durchgeführt. 

Backups der im GitHub Repository gespeicherten Daten werden zusätzlich zu GitHub-internen Backups durch die am Projekt beteiligten Personen in Form von lokalen Kopien ("Klone") des Repositories erstellt. 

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

Es erfolgen keine weiteren technischen und organisatorischen Maßnahmen zum Schutz und zur Sicherheit der verarbeiteten Daten. 

### 3.3 Dokumentation und Metadaten

Die Dokumentation der Daten und Datenverarbeitung erfolgt im öffentlichen [Wiki des GitHub Repositories](https://github.com/Fuenfgeld/DMA2023TeamA/wiki).  

#### 3.3.1 Metadaten zum Projekt
* administrative Daten im [Datenmanagementplan](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenmanagementplan#1-administrative-daten)
* [Überblick über das GitHub Repository](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/%C3%9Cberblick-GitHub-Repository)

#### 3.3.2 Metadaten zu den verwendeten und erzeugten Daten

Die im Rahmen des Projekts verwendeten und erstellten Datensätze sind im [Wiki des GitHub Repositories](https://github.com/Fuenfgeld/DMA2023TeamA/wiki) dokumentiert. Dies umfasst die folgenden Informationen:

* [Quelldatenmodell](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Quelldatenmodell)
* [Datenbankschema der Quelldatenbank](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema) mit Informationen zu den einzelnen Tabellen
* [Datenbankschema des Data Warehouse](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema-Datawarehouse) mit Informationen zu den einzelnen Tabellen (inklusive Mapping auf die entsprechenden Quelldaten)
* [Informationen zur Analysetabelle](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenausleitung-und-Datenaufbereitung)

#### 3.3.3 Dokumentation der Systemumgebung

Eine Dokumentation der verwendeten technischen Infrastruktur steht unter [Systemumgebung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Systemumgebung) zur Verfügung. Diese umfasst die folgenden Informationen:
* Informationen zur Datenverwaltung
* Informationen zur Datenspeicherung
* Informationen zu den verwendeten Programmiersprachen (inklusive Versionen)
* Informationen zu den verwendeten Python-Libraries (inklusive Angabe der verwendeten Version)

#### 3.3.4 Standardterminologien / Ontologien

Innerhalb der im Projekt verarbeiteten Datensätze finden die folgenden Terminologien und Ontologien Verwendung:

| Standard | Verwendung |
| ----------- | ----------- |
| [SNOMED-CT](https://www.snomed.org/snomed-ct/Use-SNOMED-CT) | Diagnosen, Prozeduren |
| [RxNorm](https://www.nlm.nih.gov/research/umls/rxnorm/index.html) | Medikation |
| [CVX](https://www2a.cdc.gov/vaccines/iis/iisstandards/vaccines.asp?rpt=vg) | Immunisierungen |
| [LOINC](https://loinc.org/) | Mess- oder Laborwerte |

### 3.4 Data Access and Data Sharing

Die Archivierung und Veröffentlichung der Daten folgt einem [Archivierungskonzept](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Archivierungskonzept) mit dem Ziel die verwendeten Daten, den erstellten Code und die erzeugten Ergebnisse entsprechend der [FAIR-Prinzipien](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Archivierungskonzept#erf%C3%BCllung-der-fair-prinzipien) bereitzustellen. 

#### 3.4.1 Veröffentlichung

Alle in diesem Projekt verarbeiteten und erzeugten Daten werden mit Abschluss des Projekts öffentlich zur Verfügung gestellt. Dies umfasst zwecks Nachvollziehbarkeit und Reproduzierbarkeit der Analysen auch die von Synthea bereitgestellten Quelldaten, trotz der im Prinzip als "sensitiv" einzustufenden personenbezogenen Daten. 

Die Veröffentlichung und Bereitstellung der Daten erfolgt primär über das öffentliche GitHub Repository [Fuenfgeld/DMA2023TeamA](https://github.com/Fuenfgeld/DMA2023TeamA). Zum Abschluss des Projekts wird ein Release des GitHub Repositories erstellt, um den zu diesem Zeitpunkt aktuellen Stand des GitHub Repositories zu markieren. 

Zusätzlich wird das GitHub Repository über das Forschungsdatenrepository [Zenodo](https://zenodo.org/) veröffentlicht und archiviert. Nach der Publikation der Daten auf Zenodo wird eine DOI vergeben; der Datensatz also mit einem “persistent identifier” (PID) versehen. Ein Archiv des GitHub Repositories und des Wikis ist unter der folgenden DOI zu finden: [10.5281/zenodo.7699695](https://doi.org/10.5281/zenodo.7699695)

Der Code und die Daten werden sowohl auf GitHub als auch auf Zenodo unter den folgenden Lizenzen zur Verfügung gestellt, die festlegen inwiefern der Code, die enthaltenen Daten und Ergebnisse weitergenutzt werden können: 
* Code: [MIT License](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/LICENSE)
* Daten: [Creative Commons CC BY 4.0](https://creativecommons.org/licenses/by/4.0/legalcode)

#### 3.4.2 Langzeitarchivierung

Die Regeln zur guten wissenschaftlichen Praxis der DFG ([Kodex "Leitlinien zur Sicherung guter wissenschaftlicher Praxis](https://doi.org/10.5281/zenodo.6472827)) sehen eine Archivierungsdauer von Forschungsdaten von mindestens 10 Jahre nach Projektabschluss vor. Die zu erwartende Gesamtgröße der zu archivierenden Daten beträgt maximal 0,5 GB.

Die Archivierung der im Projekt verarbeiteten und erstellten Daten, Skripte und Ergebnisse sowie der zugehörigen Dokumentation erfolgt über das bereitgestellte GitHub Repository [Fuenfgeld/DMA2023TeamA](https://github.com/Fuenfgeld/DMA2023TeamA). Außerdem erfolgt zum Abschluss des Projekts einer Veröffentlichung und (Langzeit-)Archivierung des GitHub Repositories im Forschungsdatenrepository [Zenodo](https://zenodo.org/), einem allgemeinen Repository für wissenschaftliche Daten, das im Rahmen des europäischen OpenAIRE-Programms entwickelt und vom CERN betrieben wird. 