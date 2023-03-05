# Archivierungskonzept

## Datenarchivierung
### GitHub
Die Archivierung der im Projekt verarbeiteten und erstellten Daten, Skripte und Ergebnisse sowie der zugehörigen Dokumentation erfolgt über das bereitgestellte GitHub Repository [DMA2023TeamA](https://github.com/Fuenfgeld/DMA2023TeamA). Dies dient in erster Linie der Reproduzierbarkeit der Datenverarbeitung und Datenanalyse und damit die Nachnutzbarkeit der bereitgestellten Daten durch die GitHub zugrundeliegende Versionskontrolle. Da im Projekt nur synthetische Patientendaten ohne Bezug zu reellen Personen verarbeitet wurden, werden zwecks Nachvollziehbarkeit auch die Quelldaten mit prinzipiell sensitiven personenbezogenen Daten über das GitHub Repository öffentlich zur Verfügung gestellt und unterliegen keiner Zugriffskontrolle.

### Zenodo
Außerdem erfolgt zum Abschluss des Projekts einer Veröffentlichung und (Langzeit-)Archivierung des GitHub Repositories im Forschungsdatenrepository [Zenodo](https://zenodo.org/) (siehe unten). Zenodo ist ein allgemeines Repository für wissenschaftliche Daten, das im Rahmen des europäischen OpenAIRE-Programms entwickelt und vom CERN betrieben wird. In Zenodo können Forschungsdaten unabhängig vom Forschungsfeld und Förderung in beliebigen Formaten gespeichert und veröffentlicht werden. Jeder registrierte Nutzer kann in Zenodo Daten hochladen, mit der Einschränkung, dass Inhalte nicht den Datenschutz oder das Urheberrecht verletzen oder gegen Vertraulichkeits- oder Geheimhaltungsvereinbarungen verstoßen dürfen. Der Umfang der Dateien ist dabei auf 50 GB pro Datensatz begrenzt. Beim Upload der Daten müssen umfangreiche Metadaten angegeben werden, die wiederum in standardisierten Formaten exportiert werden können. Unter anderem sind auch Angaben einer Lizenz für die Weiternutzung der Daten erforderlich. Die Daten werden in CERN Datenzentren, v.a. in Genf, gespeichert und es werden tägliche Backups angelegt. Die Daten werden für die Lebensdauer des Repositoriums aufbewahrt, was aktuell der “Lebensdauer” des CERN entspricht (voraussichtlich mindestens 20 Jahre). 

Damit wird die in den Regeln zur guten wissenschaftlichen Praxis der DFG ([Kodex "Leitlinien zur Sicherung guter wissenschaftlicher Praxis](https://doi.org/10.5281/zenodo.6472827)) vorgesehene Dauer der Archivierung von Forschungsdaten von mindestens 10 Jahre nach Projektabschluss sichergestellt. Die zu erwartende Gesamtgröße der zu archivierenden Daten beträgt maximal 0,5 GB.

## Veröffentlichung der Daten
### GitHub
Zum Abschluss des Projekts wird ein GitHub Release erstellt, um dadurch den aktuellen Stand des GitHub Repositories zu markieren. Dies dient primär der Nachnutzbarkeit der zur Verfügung gestellten Daten und Ergebnisse.

### Zenodo
Außerdem wird das GitHub Repository über das Forschungsdatenrepository [Zenodo](https://zenodo.org/) veröffentlicht und archiviert. Nach der Publikation der Daten auf Zenodo wird eine DOI vergeben; der Datensatz also mit einem “persistent identifier” (PID) versehen und damit zitierbar. Hierbei unterstützt Zenodo auch die Versionierung, wodurch spätere Änderungen am Datensatz möglich sind. Dies dient primär der Auffindbarkeit der Daten und Ergebnisse, über die im Rahmen der Veröffentlichung erstellten DOI (Digital Object Identifier) als sogenannter _persistent identifier_ (dauerhafter und eindeutiger Identifikator für digitale Ressource).

## Lizensierung
Zum Abschluss des Projekts werden das GitHub Repository sowie die Veröffentlichung des Repositories auf Zenodo (siehe unten) mit geeigneten Lizenzen versehen, die festlegen inwiefern die enthaltenen Daten und Ergebnisse weitergenutzt werden können. Dies dient der Nachnutzbarkeit der bereitgestellten Daten und Ergebnisse.
* Code: [MIT License](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/LICENSE)
* Daten: [Creative Commons CC BY 4.0](https://creativecommons.org/licenses/by/4.0/legalcode)

## Erfüllung der FAIR-Prinzipien

Das Projekt erfüllt die FAIR-Prinzipien nach Wilkinson et al. (Wilkinson M et al. The FAIR Guiding Principles for scientific data management and stewardship. _Sci Data_ **3**, 160018 (2016). [https://doi.org/10.1038/sdata.2016.18](https://doi.org/10.1038/sdata.2016.18)) folgendermaßen:

### Findable (Auffindbarkeit)

* Im Rahmen der Veröffentlichung des GitHub Repositories auf [Zenodo](https://zenodo.org/) wird eine DOI als persistent identifier und damit eine eindeutige und dauerhafte Kennung erstellt.
* Es erfolgt eine umfangreiche Dokumentation der im Projekt verarbeiteten Daten (Daten, Code, Ergebnisse) im [GitHub Wiki](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/) mit direkten Links auf den entsprechenden Code oder die Daten.
* Die im Projekt verarbeiteten Daten (Daten, Code, Ergebnisse) werden im [GitHub Repository](https://github.com/Fuenfgeld/DMA2023TeamA/) und auf [Zenodo](https://zenodo.org/) bereitgestellt und dort mit den geeigneten Metadaten versehen.

### Accessible (Zugänglichkeit)
* Über das [GitHub Repository](https://github.com/Fuenfgeld/DMA2023TeamA/) und [Zenodo](https://zenodo.org/) besteht ein öffentlicher Zugriff auf die im Projekt verarbeiteten Daten (Daten, Code, Ergebnisse) sowie die im [GitHub Wiki](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/) verfügbare Dokumentation und Metadaten.
* Für den Zugriff auf die öffentlich bereitgestellten Daten ist keine weitere Authentifizierung oder Autorisierung notwendig. Nur für die Ausführung der bereitgestellten Notebooks in der GoogleColab Umgebung ist ein Google-Konto nötig.

### Interoperable (Interoperabilität)
* Im Projekt werden plattformunabhängige Standard-Dateiformate verwendet (siehe [Datenmanagementplan](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenmanagementplan#313-datenbeschreibung).
* In den im Projekt verarbeiteten Daten werden Standard-Terminologien und Ontologien verwendet, z.B. [SNOMED-CT](https://www.snomed.org/snomed-ct/Use-SNOMED-CT) oder [RxNorm](https://www.nlm.nih.gov/research/umls/rxnorm/index.html) (siehe [Datenmanagementplan](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenmanagementplan#334-standardterminologien--ontologien)).
* Die Programmierung der Skripte wurde ausschließlich mit Python als plattformunabhängige Programmiersprache durchgeführt. 

### Reusable (Wiederverwendbarkeit)
* Es erfolgt eine umfangreiche Dokumentation der im Projekt verarbeiteten Daten (Daten, Code, Ergebnisse) im [GitHub Wiki](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/) mit direkten Links auf den entsprechenden Code oder die Daten.
* An mehreren Stellen werden innerhalb der Skripte Hashes und Checksummen aus den verarbeiteten Daten erstellt um die verwendeten Daten zu verifizieren und die Reproduzierbarkeit sicherzustellen.
* Die im Projekt verwendeten Systemvoraussetzunegn für die Ausführung der Skripte sind im Wiki unter [Systemumgebung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Systemumgebung) dokumentiert, um eine Reproduzierbarkeit der Ergebnisse zu ermöglichen. 
* Die Veröffentlichung des im Projekt erstellten Codes und der verarbeiteten Daten im [GitHub Repository](https://github.com/Fuenfgeld/DMA2023TeamA/) und auf [Zenodo](https://zenodo.org/) erfolgt mit eindeutigen Datennutzungslizenzen (siehe [Lizensierung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Archivierungskonzept#lizensierung)).