# Archivierungskonzept

## Datenarchivierung
### GitHub
Die Archivierung der im Projekt verarbeiteten und erstellten Daten, Skripte und Ergebnisse sowie der zugehörigen Dokumentation erfolgt über das bereitgestellte GitHub Repository [DMA2023TeamA](https://github.com/Fuenfgeld/DMA2023TeamA). Dies dient in erster Linie der Reproduzierbarkeit der Datenverarbeitung und Datenanalyse und damit die Nachnutzbarkeit der bereitgestellten Daten durch die GitHub zugrundeliegende Versionskontrolle. Da im Projekt nur synthetische Patientendaten ohne Bezug zu reellen Personen verarbeitet wurden, werden zwecks Nachvollziehbarkeit auch die Quelldaten mit prinzipiell sensitiven personenbezogenen Daten über das GitHub Repository öffentlich zur Verfügung gestellt und unterliegen keiner Zugriffskontrolle.

### Zenodo
Außerdem erfolgt zum Abschluss des Projekts einer Veröffentlichung und (Langzeit-)Archivierung des GitHub Repositories im Forschungsdatenrepository [Zenodo](https://zenodo.org/) (siehe unten). Zenodo ist ein allgemeines Repository für wissenschaftliche Daten, das im Rahmen des europäischen OpenAIRE-Programms entwickelt und vom CERN betrieben wird. In Zenodo können Forschungsdaten unabhängig vom Forschungsfeld und Förderung in beliebigen Formaten gespeichert und veröffentlicht werden. Jeder registrierte Nutzer kann in Zenodo Daten hochladen, mit der Einschränkung, dass Inhalte nicht den Datenschutz oder das Urheberrecht verletzen oder gegen Vertraulichkeits- oder Geheimhaltungsvereinbarungen verstoßen dürfen. Der Umfang der Dateien ist dabei auf 50 GB pro Datensatz begrenzt. Beim Upload der Daten müssen umfangreiche Metadaten angegeben werden, die wiederum in standardisierten Formaten exportiert werden können. Unter anderem sind auch Angaben einer Lizenz für die Weiternutzung der Daten erforderlich. Die Daten werden in CERN Datenzentren, v.a. in Genf, gespeichert und es werden tägliche Backups angelegt. Die Daten werden für die Lebensdauer des Repositoriums aufbewahrt, was aktuell der “Lebensdauer” des CERN entspricht (voraussichtlich mindestens 20 Jahre). 

Damit wird die in den Regeln zur guten wissenschaftlichen Praxis der DFG ([Kodex "Leitlinien zur Sicherung guter wissenschaftlicher Praxis](https://doi.org/10.5281/zenodo.6472827)) vorgesehene Dauer der Archivierung von Forschungsdaten von mindestens 10 Jahre nach Projektabschluss sichergestellt. Die zu erwartende Gesamtgröße der zu archivierenden Daten beträgt maximal 0,5 GB.

## Erfüllung der FAIR-Prinzipien

Das Projekt erfüllt die FAIR-Prinzipien nach Wilkinson et al. (Wilkinson M et al. The FAIR Guiding Principles for scientific data management and stewardship. _Sci Data_ **3**, 160018 (2016). [https://doi.org/10.1038/sdata.2016.18](https://doi.org/10.1038/sdata.2016.18)) folgendermaßen:

### Findable (Auffindbarkeit)
* F1. (Meta-) Daten erhalten eine global eindeutige und dauerhafte Kennung (ID). 
* F2. Daten werden mit umfangreichen Metadaten beschrieben (siehe auch R1). 
* F3. Metadaten enthalten eindeutig und explizit die Kennung der von ihnen beschriebenen Daten.
* F4. (Meta-) Daten werden in einer durchsuchbaren Ressource registriert oder indiziert.

* _Datenbereitstellung über GitHub und Zenodo_
* _Erstellung einer DOI als persistent identifier duch Veröffentlichung des GitHub Repositories auf Zenodo_
* _Umfangreiche Dokumentation des Projekts im GitHub Wiki mit Verweisen auf den entsprechenden Code oder Daten_

### Accessible (Zugänglichkeit)
* A1. (Meta-) Daten können anhand ihrer Kennung unter Verwendung eines standardisierten Kommunikationsprotokolls abgerufen werden. 
* A1.1. Das Protokoll ist offen, kostenlos und universell implementierbar.
* A1.2. Das Protokoll ermöglicht bei Bedarf ein Authentifizierungs- und Autorisierungsverfahren.
* A2. Auf Metadaten kann zugegriffen werden, auch wenn die Daten nicht (mehr) verfügbar sind.

* _öffentlicher Zugriff auf Daten und Ergebnisse über GitHub Repository und Zenodo-Archiv_
* _keine weitere Authentifizierung oder Autorisierung notwendig_

### Interoperable (Interoperabilität)
* I1. (Meta-)Daten verwenden eine formale, zugängliche, gemeinsame und allgemein anwendbare Sprache für die Wissensrepräsentation.
* I2. (Meta-)Daten verwenden Vokabulare, die den FAIR-Prinzipien folgen.
* I3. (Meta-)Daten enthalten qualifizierte Verweise auf andere (Meta-) Daten.

* _Verwendung von plattformunabhängigen Standard-Dateiformaten_
* _Verwendung von Standard-Terminologien und Ontologien (SNOMED CT, RXNorm) in den Daten_

### Reusable (Wiederverwendbarkeit)
* R1. (Meta-)Daten werden mit einer Vielzahl genauer und relevanter Attribute ausführlich beschrieben. 
* R1.1. (Meta-)Daten werden mit einer eindeutigen und zugänglichen Datennutzungslizenz veröffentlicht. 

* _Dokumentation der Systemumgebung um Reproduzierbarkeit der Ergebnisse zu ermöglichen_
* _Veröffentlichung in GitHub und Zendo mit eindeutiger Datennutzungslizenz_

_** ToDo: noch ausformulieren, inwiefern die FAIR Prinzipien erfüllt werden, Details und Links erga4nzen**_

## Lizensierung
Zum Abschluss des Projekts werden das GitHub Repository sowie die Veröffentlichung des Repositories auf Zenodo (siehe unten) mit einer geeigneten Lizenz versehen, die festlegt inwiefern die enthaltenen Daten und Ergebnisse weitergenutzt werden können. Dies dient der Nachnutzbarkeit der bereitgstellten Daten und Ergebnisse.

_** ToDo: geeignete Lizenz auswählen und ergänzen**_

## Veröffentlichung der Daten
### GitHub
Zum Abschluss des Projekts wird ein GitHub Release erstellt, um dadurch den aktuellen Stand des GitHub Repositories zu markieren. Dies dient primär der Nachnutzbarkeit der zur Verfügung gestellten Daten und Ergebnisse.

### Zenodo
Außerdem wird das GitHub Repository über das Forschungsdatenrepository [Zenodo](https://zenodo.org/) veröffentlicht und archiviert. Nach der Publikation der Daten auf Zenodo wird eine DOI vergeben; der Datensatz also mit einem “persistent identifier” (PID) versehen und damit zitierbar. Hierbei unterstützt Zenodo auch die Versionierung, wodurch spätere Änderungen am Datensatz möglich sind. Dies dient primär der Auffindbarkeit der Daten und Ergebnisse, über die im Rahmen der Veröffentlichung erstellten DOI (Digital Object Identifier) als sogenannter _persistent identifier_ (dauerhafter und eindeutiger Identifikator für digitale Ressource).

_** ToDo: Metadaten und Veröffentlichung beschreiben, DOI ergänzen **_