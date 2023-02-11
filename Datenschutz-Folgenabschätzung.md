# Datenschutz-Folgenabschätzung (DSFA)

Wenn eine Datenverarbeitung mit hoher Wahrscheinlichkeit ein hohes Risiko für die Rechte und Freiheite natürlicher Personen birgt, ist nach Datenschutz-Grundverordnung ([DSGVO](https://dsgvo-gesetz.de/)) die Durchführung einer Datenschutz-Folgenabschätzung (DSFA) notwendig ([Art. 35 Abs. 1 DSGVO](https://dsgvo-gesetz.de/art-35-dsgvo/)). Diese hat das Ziel die mit der Datenverarbeitung verbundenen Risiken zu minimieren und den Umgang mit diesen Risiken durch die Verantwortlichen transparent darzustellen, inklusive der Abhilfemaßnahmen zur Risikominimierung. 

In [Art. 35 DSGVO](https://dsgvo-gesetz.de/art-35-dsgvo/) werden verschiedene Fälle beschrieben, in denen eine DSFA zwingend durchgeführt werden muss sowie die Mindestanforderungen an die Inhalte einer DSFA definiert:
* eine systematische Beschreibung der geplanten Verarbeitungsvorgänge;
* eine systematische Beschreibung der Zwecke der Verarbeitung, gegebenenfalls einschließlich der von dem Verantwortlichen verfolgten berechtigten Interessen;
* eine Bewertung der Notwendigkeit und Verhältnismäßigkeit der Verarbeitungsvorgänge in Bezug auf den Zweck;
* eine Bewertung der Risiken für die Rechte und Freiheiten der betroffenen Personen gemäß Art. 35 Abs. 1 DSGVO;
* die zur Bewältigung der Risiken geplanten Abhilfemaßnahmen, einschließlich Garantien, Sicherheitsvorkehrungen und Verfahren, durch die der Schutz personenbezogener Daten sichergestellt und der Nachweis dafür erbracht wird, dass die Anforderungen der DSGVO eingehalten werden, wobei den Rechten und berechtigten Interessen der betroffenen Personen und sonstiger betroffener Personen Rechnung getragen wird.

## Kurzbeschreibung des Projekts

Im Projekt **_KraS - Krebs als Schuldenfalle_** werden die Kosten für medizinische Behandlungen zwischen Brustkrebspatientinnen und -patienten und Patientinnen oder Patienten mit vergleichbaren Diagnosen aber keiner Brustkrebserkrankung verglichen. Ziel des Projekts ist es den finanziellen Schaden für die Patientinnen und Patienten selber und ihre Versicherungen zu analysieren. Zu diesem Zweck müssen umfangreiche personenbezogene Daten und Gesundheitsdaten der betroffenen Patientinnen und Patienten erhoben, verarbeitet und gespeichert werden. 

Obwohl das Projekt auf synthetisch generierten Patientendaten ohne Verbindung zu reellen Personen basiert, sollen die im Projekt verarbeiteten Daten wie echte retrospektive Patientendaten behandelt werden. Daher wird im Rahmen des Projekts auch eine DSFA durchgeführt.

## Beschreibung der geplanten Verarbeitungsvorgänge und der Zwecke der Verarbeitung

### Verarbeitungsvorgänge

* Speicherung von Rohdaten und erstellten Datenbanken (Quelldatenbank, Data Warehouse-Datenbank)
* Erstellung und Befüllung von SQLite 3 Datenbanken mit den erforderlichen Daten
* ETL-Prozess zur Erstellung und Befüllung einer Data Warehouse-Datenbank
* Pseudonymisierung der enthaltenen identifizierenden Daten im Rahmen des ETL-Prozesses
* Abfragen an erstellten Datenbanken zur Generierung eines Datensatzes für Analyse
* skriptbasierte Analyse der bereitgestellten Daten (deskriptive Statistik, Machine Learning)
* Veröffentlichung und Bereitstellung von Datensätzen und ausgewerteten (aggregierten) Daten

### Zweck der Verarbeitung

Die Datenverarbeitung dient zur Beantwortung der oben beschriebenen Forschungsfrage (Vergleich der Behandlungskosten von Brustkrebs und Nicht-Brustkrebspatienten).

### Prüfung auf Notwendigkeit einer DSFA
Prüfung auf Notwendigkeit einer DSFA nach [Art. 35 Abs. 3 DSGVO](https://dsgvo-gesetz.de/art-35-dsgvo/):

a) Dient die Verarbeitung der systematischen und umfassenden Bewertung persönlicher Aspekte natürlicher Personen, die sich auf eine automatisierte Verarbeitung einschließlich Profiling gründet und die ihrerseits als Grundlage für Entscheidungen dient, die Rechtswirkung gegenüber natürlichen Personen entfalten oder diese in ähnlich erheblicher Weise beeinträchtigen können?

--> nicht zutreffend

b) Werden umfangreiche personenbezogene Daten besonderer Kategorien gemäß [Art. 9 Abs. 1 DSGVO](https://dsgvo-gesetz.de/art-9-dsgvo/) oder Daten über strafrechtliche Verurteilungen und Straftaten gemäß [Art. 10 DSGVO](https://dsgvo-gesetz.de/art-10-dsgvo/) verarbeitet?

**--> zutreffend (Gesundheitsdaten als Daten besonderer Kategorien) --> DSFA erforderlich**

c) Erfolgt eine systematische Überwachung öffentlich zugänglicher Bereiche?

--> nicht zutreffend 

## Personenbezogene Daten

### Arten
Die verwendeten Quelldaten enthalten umfangreiche personenbezogene Daten zu den erfassten Patientinnen und Patienten, z.B. Name, Geburtsdatum oder Adresse. Des Weiteren enthalten die Quelldaten Informationen zur rassischen und ethnischen Herkunft der erfassten Patientinnen und Patienten als besondere Kategorie personenbezogener Daten ([Art. 9 DSGVO](https://dsgvo-gesetz.de/art-9-dsgvo/).

In den Quelldaten sind folgende personenbezogenen Daten aufgelistet:

Tabelle [Patients](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen)

* BirthDate (Geburtsdatum)
* DeathDate (Todesdatum)
* SSN (Sozialversicherungsnummer)
* Drivers (Führerscheinnummer)
* Passport (Ausweisnummer)
* Prefix (Namenspräfix - Mr. / Mrs.)
* First (Vorname)
* Last (Nachname)
* Suffix (Namenspräfix - z.B. PhD / Dr. / MD)
* Maiden (Mädchenname)
* Marital (Familienstand)
* Race (Rasse)
* Ethnicity (Ethnischer Ursprung)
* Gender (Geschlecht)
* BirthPlace (Geburtsort)
* Address (Adresse)
* City (Stadt)
* County (County)
* State (Staat)
* ZIP (Postleitzahl)
* Lat (Breitengrad des Wohnorts)
* Lon (Längengrad des Wohnorts)

Zusätzlich enthält jeder Patienten-Datensatz eine Id, welche den Patienten innerhalb des gesamten Datensatzes - z.B. einem Patienten-Informationssystem des Krankenhauses - eindeutig kennzeichnet. 

Tabelle [Encounters](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Encounters%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen)

* PATIENT (Id des Patienten)

Tabelle [Conditions](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Conditions%22)

* PATIENT (Id des Patienten)

Tabelle [Medications](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22medications%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen)

* PATIENT (Id des Patienten)

Tabelle [Procedures](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22procedures%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen)

* PATIENT (Id des Patienten)

Des Weiteren werden im gesamten Projekt personenbezogene Gesundheitsdaten, beispielsweise zu Diagnosen, erfolgten Prozeduren und Therapien oder Untersuchungen, erfasst, gespeichert und verarbeitet. Diese fallen als besondere Kategorie personenbezogener Daten ebenfalls unter [Art. 9 DSGVO](https://dsgvo-gesetz.de/art-9-dsgvo/).

### Anonymisierung / Pseudonymisierung

In diesem Projekt liegen die Quelldaten zunächst als [CSV-Dateien](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Daten/Quelldaten) vor und werden dann in einer eigenen Datenbank ([source_breast_cancer](https://drive.google.com/file/d/1-5MLvQL65EestbJTTv_U8Sv75suGuJF-) gespeichert. Da es sich in unserem Projekt um synthetische Daten handelt, werden die Quelldaten trotz der enthaltenen personenbezogenen Daten nicht anonymisiert oder pseudonymisiert. In der Realität wären diese Daten im Krankenhaus in einem Patienten-Informationssystem gespeichert werden, dessen Zugriff reguliert ist und welches mit diversen Sicherheitsmechanismen vor fremdem Zugriff geschützt ist. 

Für dieses Projekt kann eine solche Informationssicherheit und Zugriffsregulierung nicht ermöglicht werden. Dennoch soll, wenn die Quelldaten weiterverarbeitet werden (mittels des [ETL-Prozesses](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/ETL-Prozess)) realitätsnah mit ihnen gearbeitet werden. Das bedeutet, dass bei, bzw. vor der Weiterverarbeitung und der Speicherung in einem [Data Warehouse](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema-Datawarehouse) die Patientendatensätze durch die Entfernung von nicht-relevanten personenbezogenen Daten (siehe oben) de-identifiziert und die verbleibenden personenbezogenen Daten durch ein Pseudonym ersetzt werden. Dadurch soll das Risiko der Re-Identifikation einer (in unserem Fall fiktiven) Person über die in den Daten enthaltenen personenbezogenen Merkmale bestmöglich reduziert werden. 

Die Anonymisierung erfolgt darüber, dass alle für die Beantwortung der Forschungsfrage nicht relevanten Informationen nicht aus den Quelldaten extrahiert werden, um so wenig Informationen über die Patienten mit in die Data Warehouse-Datenbank zu nehmen, wie möglich (Datenminimierung). Des Weiteren wird die Id der Patienten in den Data Warehouse-Tabellen [F_encounter_costs](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Faktentabelle-%22F_encounter_costs%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) und [D_patients](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_patients%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) pseudonymisiert, sodass über die Id keine Rückführung auf den Patienten / die Patientin getroffen werden kann. 

Informationen über die technische Umsetzung, sowie die Hintergründe und den Umfang der Anonymisierung und Pseudonymisierung im Bezug auf die im Projekt verwendeten Daten finden Sie hier: **TODO: LINK EINFÜGEN AUF WIKI ANONYMISIERUNG / PSEUDONYMISIERUNG**. Eine Übersicht über die Daten, welche ins Datawarehouse final extrahiert wurden können Sie dem [Datenbankschema des Data-Warehouse](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema-Datawarehouse) entnehmen. 

### Zugriff
Der Zugriff auf die Datenbank selbst ist auf die am Projekt beteiligten Personen (siehe [Datenmanagementplan](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenmanagementplan)) beschränkt. Alle in diesem GitHub-Repository enthaltenen Informationen sind öffentlich zugänglich.

## Risiken

**_ToDo [Risikoanalyse](https://www.lda.bayern.de/de/thema_dsfa.html)_**

* Datenverlust


* Datenmissbrauch


* sonstige Risiken


## Abhilfemaßnahmen

Die Durchführung des Projekts erfolgte im Rahmen des Moduls _[Datenmanagement und Archivierung im Umfeld der Forschung](https://www.master-bids.hs-mannheim.de/studienangebot/datenmanagement-und-archivierung-im-umfeld-der-forschung.html)_ des berufsbegleitenden Masterstudiengangs _[Biomedizinische Informatik und Data Science](https://www.master-bids.hs-mannheim.de/)_ um beispielhaft die Durchführung und umfassende Dokumentation eines datenbasierten Forschungsprojekts zu illustrieren. Zu diesem Zweck wurden synthetisch generierte Patientendaten ohne Bezug zu reellen Personen verwendet. Daher sind keine bzw. wenige Schutz- und Abhilfemaßnahmen erforderlich; angewendet wurden die folgenden Maßnahmen:
* Zugriff auf Datenbanken nur durch berechtigte Personen
* Minimierung der Daten auf die für die Beantwortung der Forschungsfrage erforderlichen personenbezogenen Daten
* Pseudonymisierung der verbleibenden personenbezogenen Daten vor Weiterverarbeitung
* Veröffentlichung von aggregierten Daten ohne Personenbezug

_**ToDo: Links zum entsprechenden Code ergänzen**_

Im Fall von echten retrospektiven Patientendaten müssten (unter anderem) die folgenden Schutz- und Abhilfemaßnahmen implementiert werden, um den Schutz und die Sicherheit der verarbeiteten Daten zu gewährleisten:
* Speicherung und Verarbeitung der Quelldaten in einem gesicherten System
* Anonymisierung (inklusive Prüfung) oder Pseudonymisierung vor Herausgabe der Daten zu (definierten) Forschungszwecken und Publikationszwecke
* getrennte Speicherung von identifizierenden Daten und medizinischen Daten (informationelle Gewaltenteilung)
* individuelle Zugriffskontrolle auf Datenbanken
* ...

**_ToDo: noch weitere Maßnahmen ergänzen_**