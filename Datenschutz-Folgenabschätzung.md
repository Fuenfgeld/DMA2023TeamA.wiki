# Datenschutz-Folgenabschätzung (DSFA)

Wenn eine Datenverarbeitung mit hoher Wahrscheinlichkeit ein hohes Risiko für die Rechte und Freiheite natürlicher Personen birgt, ist nach Datenschutz-Grundverordnung ([DSGVO](https://dsgvo-gesetz.de/)) die Durchführung einer Datenschutz-Folgenabschätzung (DSFA) notwendig ([Art. 35 Abs. 1 DSGVO](https://dsgvo-gesetz.de/art-35-dsgvo/)). Diese hat das Ziel die mit der Datenverarbeitung verbundenen Risiken zu minimieren und den Umgang mit diesen Risiken durch die Verantwortlichen transparent darzustellen, inklusive der Abhilfemaßnahmen zur Risikominimierung. 

In [Art. 35 DSGVO](https://dsgvo-gesetz.de/art-35-dsgvo/) werden verschiedene Fälle beschrieben, in denen eine DSFA zwingend durchgeführt werden muss sowie die Mindestanforderungen an die Inhalte einer DSFA definiert:
* eine systematische Beschreibung der geplanten Verarbeitungsvorgänge;
* eine systematische Beschreibung der Zwecke der Verarbeitung, gegebenenfalls einschließlich der von dem Verantwortlichen verfolgten berechtigten Interessen;
* eine Bewertung der Notwendigkeit und Verhältnismäßigkeit der Verarbeitungsvorgänge in Bezug auf den Zweck;
* eine Bewertung der Risiken für die Rechte und Freiheiten der betroffenen Personen gemäß Art. 35 Abs. 1 DSGVO;
* die zur Bewältigung der Risiken geplanten Abhilfemaßnahmen, einschließlich Garantien, Sicherheitsvorkehrungen und Verfahren, durch die der Schutz personenbezogener Daten sichergestellt und der Nachweis dafür erbracht wird, dass die Anforderungen der DSGVO eingehalten werden, wobei den Rechten und berechtigten Interessen der betroffenen Personen und sonstiger betroffener Personen Rechnung getragen wird.

## Kurzbeschreibung des Projekts

Im Projekt **_KraS - Krebs als Schuldenfalle_** werden die Kosten für medizinische Behandlungen zwischen Brustkrebspatientinnen und -patienten und Patientinnen oder Patienten mit vergleichbaren Diagnosen aber keiner Brustkrebserkrankung verglichen. Ziel des Projekts ist es, den finanziellen Schaden für die Patientinnen und Patienten selber und ihre Versicherungen zu analysieren. Zu diesem Zweck müssen umfangreiche personenbezogene Daten und Gesundheitsdaten der betroffenen Patientinnen und Patienten erhoben, verarbeitet und gespeichert werden. 

Obwohl das Projekt auf synthetisch generierten Patientendaten ohne Verbindung zu realen Personen basiert, sollen die im Projekt verarbeiteten Daten wie echte retrospektive Patientendaten behandelt werden. Daher wird im Rahmen des Projekts auch eine DSFA durchgeführt.

## Beschreibung der geplanten Verarbeitungsvorgänge und der Zwecke der Verarbeitung

### Verarbeitungsvorgänge

* Speicherung der Rohdaten und erstellten Datenbanken ([Quelldatenbank](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema), [Data Warehouse-Datenbank](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema-Datawarehouse))
* Erstellung und Befüllung von SQLite 3 Datenbanken mit den erforderlichen Daten
* [ETL-Prozess](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/ETL-Prozess) zur Erstellung und Befüllung einer Data Warehouse-Datenbank
* [Pseudonymisierung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Anonymisierung-und--Pseudonymisierung) der enthaltenen identifizierenden Daten im Rahmen des ETL-Prozesses
* Abfragen an erstellten Datenbanken zur [Generierung eines Datensatzes](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenausleitung-und-Datenaufbereitung) für Analyse
* skriptbasierte [Analyse der bereitgestellten Daten](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Analyseergebnisse) (deskriptive Statistik, Machine Learning)
* [Veröffentlichung und Bereitstellung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Archivierungskonzept) von Datensätzen und ausgewerteten (aggregierten) Daten

### Zweck der Verarbeitung

Die Datenverarbeitung dient zur Beantwortung der oben beschriebenen Forschungsfrage (Vergleich der Behandlungskosten von Brustkrebs- und Nicht-Brustkrebspatienten).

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
Die verwendeten [Quelldaten](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Quelldatenmodell) enthalten umfangreiche personenbezogene Daten zu den erfassten Patientinnen und Patienten, z.B. Name, Geburtsdatum oder Adresse. Des Weiteren enthalten die Quelldaten Informationen zur rassischen und ethnischen Herkunft der erfassten Patientinnen und Patienten als besondere Kategorie personenbezogener Daten ([Art. 9 DSGVO](https://dsgvo-gesetz.de/art-9-dsgvo/)).

In den [Quelldaten](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Quelldatenmodell) sind folgende personenbezogenen Daten enthalten:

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

In diesem Projekt liegen die Quelldaten als [CSV-Dateien](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Daten/Quelldaten) vor und werden dann in einer eigenen Datenbank ([source_breast_cancer.db](https://drive.google.com/file/d/1-5MLvQL65EestbJTTv_U8Sv75suGuJF-)) gespeichert. Da es sich in unserem Projekt um synthetische Daten handelt, werden die Quelldaten trotz der enthaltenen personenbezogenen Daten nicht anonymisiert oder pseudonymisiert und unverändert innerhalb des GitHub Repositories bereitgestellt. In der Realität wären diese Daten z.B. im Krankenhaus in einem Patienten-Informationssystem gespeichert, dessen Zugriff reguliert ist und welches mit diversen Sicherheitsmechanismen vor fremdem Zugriff geschützt ist. 

Für dieses Projekt kann eine solche Informationssicherheit und Zugriffsregulierung nicht ermöglicht werden. Dennoch soll, wenn die Quelldaten mittels des [ETL-Prozesses](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/ETL-Prozess) weiterverarbeitet werden, realitätsnah mit ihnen gearbeitet werden. Das bedeutet, dass bei bzw. vor der Weiterverarbeitung und der Speicherung in einem [Data Warehouse](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema-Datawarehouse) die Patientendatensätze durch die Entfernung von nicht-relevanten personenbezogenen Daten (siehe oben) de-identifiziert werden. Die Patienten-Id muss des Weiteren durch ein Pseudonym ersetzt werden. Dadurch soll das Risiko der Re-Identifikation einer (in unserem Fall fiktiven) Person über die in den Daten enthaltenen personenbezogenen Merkmale (Geschlecht, ethnischer Hintergrund, Pseudonym) bestmöglich reduziert werden. 

Im Sinne der Datenminimierung werden alle für die Beantwortung der Forschungsfrage nicht relevanten personenbezogenen Informationen nicht aus den Quelldaten extrahiert, um so wenig Informationen über die Patienten mit in die Data Warehouse-Datenbank zu nehmen, wie möglich und notwendig. Die Patienten-ID in den Data Warehouse-Tabellen [F_encounter_costs](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Faktentabelle-%22F_encounter_costs%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) und [D_patients](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_patients%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) wird durch ein Pseudonym ersetzt, sodass kein Rückschluss auf den Patienten / die Patientin über die Patienten-Id möglich ist. 

Informationen über die technische Umsetzung, sowie die Hintergründe und den Umfang der Anonymisierung und Pseudonymisierung im Bezug auf die im Projekt verwendeten Daten finden Sie auf der Wiki-Seite zur [Anonymisierung und Pseudonymisierung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Anonymisierung-und--Pseudonymisierung). Eine Übersicht über die Daten, welche final im Data Warehouse gespeichert werden, ist im [Datenbankschema des Data Warehouse](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema-Datawarehouse) dokumentiert. 

### Zugriff
Der Zugriff auf die in der projektinternen [Google Drive Ablage](https://drive.google.com/drive/folders/0ABXBGpLS5TwbUk9PVA) gespeicherten Datenbanken ist auf die am Projekt beteiligten Personen (siehe [Datenmanagementplan](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenmanagementplan#2-verantwortlichkeiten)) sowie die Projektleitung beschränkt. Alle in diesem [GitHub-Repository](https://github.com/Fuenfgeld/DMA2023TeamA) enthaltenen Informationen, inklusive der Quelldaten, sind öffentlich zugänglich.

## Risiken

Im Rahmen der [Risikoanalyse](https://www.lda.bayern.de/de/thema_dsfa.html) müssen die Höhe eines potenziellen Schadens (Beeinträchtung von Rechten und Freiheiten natürlicher Personen) durch ein Ereignis sowie die Wahrscheinlichkeit des Eintritts dieses Ereignisses und des daraus folgenden Schadens betrachtet werden. In der DSGVO werden drei Risiko-Level unterschieden: "Geringes Risiko", "Risiko" und "Hohes Risiko". Davon abhängig ist die Notwendigkeit von Schutz- und Abhilfemaßnahmen (technische und organisatorische Maßnahmen) um das entsprechende Risiko einzudämmen. 

Generell ist in diesem Projekt das Risiko für die betroffenen Personen aufgrund der synthetischen Natur der verarbeiteten Daten über fiktive Patienten ohne Bezug zu realen Personen als sehr gering einzuschätzen. Es besteht außerdem keine Möglichkeit zur Ableitung von Diagnose- oder Therapieempfehlungen für reale Personen aus den öffentlich zur Verfügung gestellten Daten und Analysen. Für einen missbräuchlichen Gebrauch der bereitgestellten Daten und Analysen in Bezug zu echten Patientendaten wird keine Haftung übernommen.

### Datenverlust
Prinzipiell ist ein Verlust der gespeicherten und verarbeiteten personenbezogenen Daten nicht auszuschließen, z.B. durch Fehlverhalten der Benutzer, technische Störungen oder Hackerangriffe. Das Risiko eines Missbrauchs personenbezogener Daten im Fall eines Datenverlusts ist aufgrund der synthetischen Natur der verwendeten Daten als sehr gering einzuschätzen. 

### Datenmissbrauch
Die Quelldaten und darin enthaltene personenbezogene Daten könnten im Fall einer unrechtmäßigen Weitergabe oder Verbreitung für illegale Aktivitäten, z.B. Identitätsdiebstahl oder Manipulation der betroffenen Personen, genutzt werden. Die missbräuchliche Verwendung der Daten wird aufgrund der synthetischen Natur der verwendeten Daten ohne Bezug zu reellen Personen als sehr gering eingeschätzt.

### Sonstige Risiken
Eine absichtliche oder unabsichtliche Kontaminierung der Daten durch am Projekt beteiligte Personen kann nicht ausgeschlossen werden.

## Abhilfemaßnahmen

Die Durchführung des Projekts erfolgte im Rahmen des Moduls _[Datenmanagement und Archivierung im Umfeld der Forschung](https://www.master-bids.hs-mannheim.de/studienangebot/datenmanagement-und-archivierung-im-umfeld-der-forschung.html)_ des berufsbegleitenden Masterstudiengangs _[Biomedizinische Informatik und Data Science](https://www.master-bids.hs-mannheim.de/)_ um beispielhaft die Durchführung und umfassende Dokumentation eines datenbasierten Forschungsprojekts zu illustrieren. Zu diesem Zweck wurden synthetisch generierte Patientendaten (generiert mittels Synthea, siehe [Synthea Doku](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary)) ohne Bezug zu reellen Personen verwendet. Daher sind keine bzw. wenige Schutz- und Abhilfemaßnahmen erforderlich; angewendet wurden die folgenden Maßnahmen, um das Vorgehen in einem Projekt mit echten retrospektiven Patientendaten zu illustrieren:
* Zugriff auf Datenbanken nur durch berechtigte Personen --> Reduzierung Risiko für Datenverlust / Datenmissbrauch
* Reduzierung der Daten auf die für die Beantwortung der Forschungsfrage erforderlichen personenbezogenen Daten (Anoymisierung / Deidentifizierung) --> Reduzierung Risiko für Datenmissbrauch
* Pseudonymisierung von Patienten-Ids in den Quelldaten vor Weiterverarbeitung, damit ein Rückschluss auf Patienten anhand dieser Identifikationsnummern nicht mehr möglich ist --> Reduzierung Risiko für Datenmissbrauch
* Verwendung von IT-Infrastrukturen (Google Drive, GitHub) mit Versionsverwaltung und zugrundeliegenden IT Sicherheits- und Backup-Konzepten --> Reduzierung Risiko für Datenverlust und Kontaminierung

### Praktische Umsetzung der Abhilfemaßnahmen

|Abhilfemaßnahme|Umsetzung|
|--------|--------|
|Zugriff auf Datenbanken nur durch berechtigte Personen|Datenbanken sind in einer projektinternen [Google Drive Ablage](https://drive.google.com/drive/folders/1k5cfjGXjNHmwQkydzjTdVHoBvCniBU_W) abgelegt. Zugriff erfolgt für nicht-Projektmitarbeitende nur über eine Zugriffsanfrage.|
|Reduzierung der Daten auf die für die Beantwortung der Forschungsfrage erforderlichen personenbezogenen Daten|Die [Quelldaten](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Daten/Quelldaten), welche eine Vielzahl personenbezogener Daten enthalten, wurden zunächst 1:1 in eine [Quelldatenbank](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema) übertragen und gespeichert. Bei Weiterverarbeitung dieser Rohdaten im [ETL-Prozess](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/ETL-Prozess) zur Erstellung der [Data Warehouse-Datenbank](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema-Datawarehouse) wurde auf die Übertragung von personenbezogenen Daten weitestgehend verzichtet (Deidentifizierung_. Hinweise zur genauen Umsetzung der Anonymisierung finden Sie im Abschnitt [Anonymisierung und Pseudonymisierung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenschutz-Folgenabsch%C3%A4tzung#anonymisierung--pseudonymisierung) dieser DSFA. Welche Daten als personenbezogen identifiziert wurden, können Sie im Abschnitt [personenbezogene Daten](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenschutz-Folgenabsch%C3%A4tzung#personenbezogene-daten) dieser DSFA einsehen. Eine ausführliche Übersicht, in welchem Ausmaß anonymisiert wurde, d.h. auf welche personenbezogenen Daten bei der Extraktion und Weiterverarbeitung der Quelldaten verzichtet wurde, können Sie der Wiki-Seite [Anonymisierung und Pseudonymisierung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Anonymisierung-und--Pseudonymisierung#anonymisierung--deidentifizierung) entnehmen. Hier finden Sie auch Informationen über die technische Umsetzung. |
|Pseudonymisierung von Patienten-IDs in den Quelldaten vor Weiterverarbeitung, damit ein Rückschluss auf Personen anhand dieser Identifikationsnummern nicht mehr möglich ist|In den [Quelldaten](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Daten/Quelldaten) befindet sich in verschiedenen Tabellen die Patienten-Id (Übersicht siehe [Quelldatenmodell](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Quelldatenmodell) und [Datenbankschema Quelldatenbank](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema)). Diese Patienten-Id wurde bei ihrer Weiterverarbeitung und Übertragung im [ETL-Prozess](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/ETL-Prozess) in das für Datenanalysen geschaffene [Data Warehouse](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema-Datawarehouse) pseudonymisiert, um die Re-Identifizierung der betroffenen Personen zusätzlich zu erschweren. Die Dokumentation zur die technische Umsetzung finden Sie unter [Anonymisierung und Pseudonymisierung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Anonymisierung-und--Pseudonymisierung#pseudonymisierung).|
|Verwendung von IT-Infrastrukturen (Google Drive, GitHub) mit Versionsverwaltung und zugrundeliegenden IT Sicherheits- und Backup-Konzepten |Datenbanken des Projektes werden in der projektinternen [Google Drive Ablage](https://drive.google.com/drive/folders/1k5cfjGXjNHmwQkydzjTdVHoBvCniBU_W) gespeichert. Google versichert bei der Verwendung des Google Drive die Einhaltung der DSGVO (siehe [hier](https://support.google.com/a/answer/60762?hl=de#zippy=%2Cwie-wird-die-eu-datenschutz-grundverordnung-dsgvo-in-google-cloud-umgesetzt)). Google Drive ist ein Cloudservice des Unternehmens Google LLC und bietet eine dezentrale, cloudbasierte Speicherung von Daten an. Daten werden bei der Übertragung und am Zielort im Rechenzentrum [verschlüsselt](https://support.google.com/drive/answer/10375054?hl=de#:~:text=Inhalte%20sind%20sicher%20gespeichert,%C3%9Cbertragung%20und%20am%20Speicherort%20verschl%C3%BCsselt.). Der Zugriff auf die geteilte [Google Drive Ablage](https://drive.google.com/drive/folders/0ABXBGpLS5TwbUk9PVA) dieses Projektes ist geregelt, nur Administratoren und am Projekt beteiligte Personen haben Zugriff. Personen, die Zugriff möchten, müssen eine Zugriffsfreigabe durch die Administratoren erhalten. Als Versionskontrolle und zur Speicherung von programmierten [Skripten](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Code), erstellten [Grafiken](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Dokumentation), [Quelldaten](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Daten/Quelldaten), zur [Dokumentation](https://github.com/Fuenfgeld/DMA2023TeamA/wiki) und [Archivierung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Archivierungskonzept) des Projekts wird [GitHub](https://github.com/) eingesetzt. Die Kombination beider Systeme soll das Risiko für Datenverlust minimieren. 

Im Fall von realen retrospektiven Patientendaten müssten (unter anderem) die folgenden Schutz- und Abhilfemaßnahmen implementiert werden, um den Schutz und die Sicherheit der verarbeiteten Daten zu gewährleisten:
* Datenverarbeitung nur für die in der Patienteninformation und -einwilligung definierten Zwecke
* Speicherung und Verarbeitung der Quelldaten in einem gesicherten zugriffsgeschützten System
* Anonymisierung (inklusive Prüfung) oder Pseudonymisierung vor Herausgabe der Daten zu (definierten) Forschungszwecken und Publikationszwecken
* getrennte Speicherung von identifizierenden Daten und pseudonymisierten medizinischen Daten (informationelle Gewaltenteilung)
* individuelle Zugriffskontrolle auf Datenbanken
