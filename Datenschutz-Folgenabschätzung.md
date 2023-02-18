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
Die verwendeten Quelldaten enthalten umfangreiche personenbezogene Daten zu den erfassten Patientinnen und Patienten, z.B. Name, Geburtsdatum oder Adresse. Des Weiteren enthalten die Quelldaten Informationen zur rassischen und ethnischen Herkunft der erfassten Patientinnen und Patienten als besondere Kategorie personenbezogener Daten ([Art. 9 DSGVO](https://dsgvo-gesetz.de/art-9-dsgvo/)).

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
* Tabelle [Encounters](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Encounters%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen): PATIENT (Id des Patienten)
* Tabelle [Conditions](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Conditions%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen): PATIENT (Id des Patienten)
* Tabelle [Medications](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22medications%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen): PATIENT (Id des Patienten)
* Tabelle [Procedures](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22procedures%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen): PATIENT (Id des Patienten)

Des Weiteren werden im gesamten Projekt personenbezogene Gesundheitsdaten, beispielsweise zu Diagnosen, erfolgten Prozeduren und Therapien oder Untersuchungen, erfasst, gespeichert und verarbeitet. Diese fallen als besondere Kategorie personenbezogener Daten ebenfalls unter [Art. 9 DSGVO](https://dsgvo-gesetz.de/art-9-dsgvo/).

### Anonymisierung / Pseudonymisierung

In diesem Projekt liegen die Quelldaten als [CSV-Dateien](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Daten/Quelldaten) vor und werden dann in einer eigenen Datenbank ([source_breast_cancer](https://drive.google.com/file/d/1-5MLvQL65EestbJTTv_U8Sv75suGuJF-)) gespeichert. Da es sich in unserem Projekt um synthetische Daten handelt, werden die Quelldaten trotz der enthaltenen personenbezogenen Daten nicht anonymisiert oder pseudonymisiert. In der Realität wären diese Daten z.B. im Krankenhaus in einem Patienten-Informationssystem gespeichert, dessen Zugriff reguliert ist und welches mit diversen Sicherheitsmechanismen vor fremdem Zugriff geschützt ist. 

Für dieses Projekt kann eine solche Informationssicherheit und Zugriffsregulierung nicht ermöglicht werden. Dennoch soll, wenn die Quelldaten weiterverarbeitet werden (mittels des [ETL-Prozesses](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/ETL-Prozess)) realitätsnah mit ihnen gearbeitet werden. Das bedeutet, dass bei bzw. vor der Weiterverarbeitung und der Speicherung in einem [Data Warehouse](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema-Datawarehouse) die Patientendatensätze durch die Entfernung von nicht-relevanten personenbezogenen Daten (siehe oben) de-identifiziert werden. Die Id der Patient*innen muss des Weiteren durch ein Pseudonym ersetzt werden. Dadurch soll das Risiko der Re-Identifikation einer (in unserem Fall fiktiven) Person über die in den Daten enthaltenen personenbezogenen Merkmale (Geschlecht, ethnischer Hintergrund, Pseudonym) sowie über die Pateinten-Id bestmöglich reduziert werden. 

Im Sinne der Datenminimierung werden alle für die Beantwortung der Forschungsfrage nicht relevanten personenbezogenen Informationen nicht aus den Quelldaten extrahiert, um so wenig Informationen über die Patienten mit in die Data Warehouse-Datenbank zu nehmen, wie möglich. Die Id der Patienten in den Data Warehouse-Tabellen [F_encounter_costs](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Faktentabelle-%22F_encounter_costs%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) und [D_patients](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_patients%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) wird durch ein Pseudonym ersetzt, sodass kein Rückschluss auf den Patient / die Patientin mittels der Patienten-Id möglich ist. 

Informationen über die technische Umsetzung, sowie die Hintergründe und den Umfang der Anonymisierung und Pseudonymisierung im Bezug auf die im Projekt verwendeten Daten finden Sie auf der Wiki-Seite zur [Anonymisierung und Pseudonymisierung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Anonymisierung-und--Pseudonymisierung). Eine Übersicht über die Daten, welche final im Data Warehouse gespeichert werden, ist im [Datenbankschema des Data Warehouse](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema-Datawarehouse) dokumentiert. 

### Zugriff
Der Zugriff auf die in der geteilten Google Drive Ablage gespeicherten Datenbanken ist auf die am Projekt beteiligten Personen (siehe [Datenmanagementplan](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenmanagementplan)) beschränkt. Alle in diesem GitHub-Repository enthaltenen Informationen, inklusive der Quelldaten, sind öffentlich zugänglich.

## Risiken

Im Rahmen der [Risikoanalyse](https://www.lda.bayern.de/de/thema_dsfa.html) müssen die Höhe eines potenziellen Schadens (Beeinträchtung von Rechten und Freiheiten natürlicher Personen) durch ein Ereignis sowie die Wahrscheinlichkeit des Eintritts dieses Ereignisses und des daraus folgenden Schadens betrachtet werden. In der DSGVO werden drei Risiko-Level unterschieden: "Geringes Risiko", "Risiko" und "Hohes Risiko". Davon abhängig ist die Notwendigkeit von Schutz- und Abhilfemaßnahmen (technische und organisatorische Maßnahmen) um das entsprechende Risiko einzudämmen. 

Generell ist in diesem Projekt das Risiko für die betroffenen Personen aufgrund der synthetischen Natur der verarbeiteten Daten über fiktive Patienten ohne Bezug zu reellen Personen als sehr gering einzuschätzen. Es besteht außerdem keine Möglichkeit zur Ableitung von Diagnose- oder Therapieempfehlungen für reelle Personen aus den öffentlich zur Verfügung gestellten Daten und Analysen. Für einen missbräuchlichen Gebrauch der bereitgestellten Daten und Analysen in Bezug zu echten Patientendaten wird keine Haftung übernommen.

### Datenverlust
Prinzipiell ist ein Verlust der gespeicherten und verarbeiteten personenbezogenen Daten nicht auszuschließen, z.B. durch Fehlverhalten der Benutzer, technische Störungen oder Hackerangriffe. Das Risiko eines Missbrauchs personenbezogener Daten im Fall eines Datenverlusts ist aufgrund der synthetischen Natur der verwendeten Daten als sehr gering einzuschätzen. 

### Datenmissbrauch
Die Quelldaten und darin enthaltene personenbezogene Daten könnten im Fall einer unrechtmäßigen Weitergabe oder Verbreitung für illegale Aktivitäten, z.B. Identitätsdiebstahl oder Manipulation der betroffenen Personen, genutzt werden. Die missbräuchliche Verwendung der Daten wird aufgrund der synthetischen Natur der verwendeten Daten ohne Bezug zu reellen Personen als sehr gering eingeschätzt.

### Sonstige Risiken
Eine absichtliche oder unabsichtliche Kontaminierung der Daten durch am Projekt beteiligte Personen kann nicht ausgeschlossen werden.

## Abhilfemaßnahmen

Die Durchführung des Projekts erfolgte im Rahmen des Moduls _[Datenmanagement und Archivierung im Umfeld der Forschung](https://www.master-bids.hs-mannheim.de/studienangebot/datenmanagement-und-archivierung-im-umfeld-der-forschung.html)_ des berufsbegleitenden Masterstudiengangs _[Biomedizinische Informatik und Data Science](https://www.master-bids.hs-mannheim.de/)_ um beispielhaft die Durchführung und umfassende Dokumentation eines datenbasierten Forschungsprojekts zu illustrieren. Zu diesem Zweck wurden synthetisch generierte Patientendaten (generiert mittels Synthea, siehe [Synthea Doku](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary)) ohne Bezug zu reellen Personen verwendet. Daher sind keine bzw. wenige Schutz- und Abhilfemaßnahmen erforderlich; angewendet wurden die folgenden Maßnahmen, um das Vorgehen in einem Projekt mit echten retrospektiven Patientendaten zu illustrieren:
* Zugriff auf Datenbanken nur durch berechtigte Personen --> Reduzierung Risiko für Datenverlust / Datenmissbrauch
* Reduzierung der Daten auf die für die Beantwortung der Forschungsfrage erforderlichen personenbezogenen Daten (Anoymisierung) --> Reduzierung Risiko für Datenmissbrauch
* Pseudonymisierung von Identifikationsnummern in den Quelldaten vor Weiterverarbeitung, damit ein Rückschluss auf Patient*innen anhand dieser Identifikationsnummern nicht mehr möglich ist --> Reduzierung Risiko für Datenmissbrauch
* Verwendung von IT-Infrastrukturen (Google Drive, GitHub) mit Versionsverwaltung und zugrundeliegenden IT Sicherheits- und Backup-Konzepten --> Reduzierung Risiko für Datenverlust

### Praktische Umsetzung der Abhilfemaßnahmen

|Abhilfemaßnahme|Umsetzung|
|--------|--------|
|Zugriff auf Datenbanken nur durch berechtigte Personen|Datenbanken sind auf einem [Shared Google Drive](https://drive.google.com/drive/folders/1k5cfjGXjNHmwQkydzjTdVHoBvCniBU_W) abgelegt. Zugriff erfolgt für nicht-Projektmitarbeitende nur über eine Zugriffsanfrage.|
|Reduzierung der Daten auf die für die Beantwortung der Forschungsfrage erforderlichen personenbezogenen Daten|Die [Quelldaten](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Daten/Quelldaten), welche eine Vielzahl personenbezogener Daten enthalten wurden in eine Quelldatenbank übertragen und gespeichert. Bei Weiterverarbeitung ebenjener Rohdaten wurden auf die Übertragung von personenbezogenen Daten weitestgehend verzichtet. Hinweise über die genaue Umsetzung der Anonymisierung finden Sie im Abschnitt [Anonymisierung und Pseudonymisierung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenschutz-Folgenabsch%C3%A4tzung#anonymisierung--pseudonymisierung) in dieser Datenschutz-Folgenabschätzung. Welche Daten als personenbezogen identifiziert wurden können Sie im Abschnitt [personenbezogene Daten](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenschutz-Folgenabsch%C3%A4tzung#personenbezogene-daten) einsehen. Eine ausführliche Übersicht, in welchem Ausmaß anonymisiert wurde, d.h. auf welche personenbezogenen Daten bei Extraktion und Weiterverarbeitung der Quelldaten verzichtet wurde, können Sie der Wiki-Seite [Anonymisierung und Pseudonymisierung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Anonymisierung-und--Pseudonymisierung) entnehmen. Auf jener finden Sie auch Informationen über die technische Umsetzung. |
|Pseudonymisierung von Identifikationsnummern in den Quelldaten vor Weiterverarbeitung, damit ein Rückschluss auf Patient*innen anhand dieser Identifikationsnummern nicht mehr möglich ist|In den [Quelldaten](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Daten/Quelldaten) befindet sich in verschiedenen Tabellen die Patienten-Id (Übersicht siehe [Datenbankschema Quelldatenbank](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema)). Die Id wurde bei ihrer [Weiterverarbeitung und Übertragung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/ETL-Prozess) ins für Datenanalysen geschaffene [Data Warehouse](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema-Datawarehouse) pseudonymisiert, um die de-Identifizierung des Patienten / der Patientin zusätzlich zu erschweren. Die Dokumentation über die technische Umsetzung finden Sie [hier](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Anonymisierung-und--Pseudonymisierung).|
|Verwendung von IT-Infrastrukturen (Google Drive, GitHub) mit Versionsverwaltung und zugrundeliegenden IT Sicherheits- und Backup-Konzepten |Datenbanken des Projektes werden auf [Google Drive](https://drive.google.com/drive/folders/1k5cfjGXjNHmwQkydzjTdVHoBvCniBU_W) gespeichert. Google versichert bei der Verwendung des Google Drive die Einhaltung der DSGVO (siehe [hier](https://support.google.com/a/answer/60762?hl=de#zippy=%2Cwie-wird-die-eu-datenschutz-grundverordnung-dsgvo-in-google-cloud-umgesetzt)). Google Drive ist ein Cloudservice des Unternehmens Google LLC und bietet eine dezentrale, cloudbasierte Speicherung von Daten an. Daten werden bei der Übertragung und am Zielort im Rechenzentrum [verschlüsselt](https://support.google.com/drive/answer/10375054?hl=de#:~:text=Inhalte%20sind%20sicher%20gespeichert,%C3%9Cbertragung%20und%20am%20Speicherort%20verschl%C3%BCsselt.). Der Zugriff auf den [Shared Google Drive](https://drive.google.com/drive/folders/1k5cfjGXjNHmwQkydzjTdVHoBvCniBU_W) dieses Projektes ist geregelt, nur Administratoren und Projektmitarbeitende haben Zugriff. Personen, die Zugriff möchten müssen eine Zugriffsfreigabe erhalten. Als Versionskontrolle und zur Speicherung von programmierten [Skripten](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Code), erstellten [Grafiken](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Dokumentation), [Quelldaten](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Daten/Quelldaten) und zur [Dokumentation und Archivierung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki) des Projektes wird [GitHub](https://github.com/) eingesetzt. Die Kombination beider Systeme soll das Risiko auf Datenverlust minimieren. 

Im Fall von echten retrospektiven Patientendaten müssten (unter anderem) die folgenden Schutz- und Abhilfemaßnahmen implementiert werden, um den Schutz und die Sicherheit der verarbeiteten Daten zu gewährleisten:
* Speicherung und Verarbeitung der Quelldaten in einem gesicherten System
* Anonymisierung (inklusive Prüfung) oder Pseudonymisierung vor Herausgabe der Daten zu (definierten) Forschungszwecken und Publikationszwecken
* getrennte Speicherung von identifizierenden Daten und pseudonymisierten medizinischen Daten (informationelle Gewaltenteilung)
* individuelle Zugriffskontrolle auf Datenbanken
