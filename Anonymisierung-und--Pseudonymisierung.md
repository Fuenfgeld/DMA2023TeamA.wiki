# Einleitung

In der [Datenschutz-Folgenabschätzung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenschutz-Folgenabsch%C3%A4tzung) wurde eine Beurteilung bezüglich der Verarbeitung von personenbezogenen Daten vorgenommen. Diese ergab, dass, bei der Übertragung der Daten aus der Quelldatenbank ([source_breast_cancer](https://drive.google.com/file/d/1-5MLvQL65EestbJTTv_U8Sv75suGuJF-/view?usp=share_link)) in eine Datawarehouse-Datenbank ([DWH_breast_cancer](https://drive.google.com/file/d/1l-HcqCezubHnR737DkbiRzdHanP7_g_D/view?usp=share_link)) eine Anonymisierung / Pseudonymisierung der personenbezogenen Daten der Patient*innen stattfinden muss. 


## Anonymisierung

Nur personenbezogene Daten, welche für Analysen zur Beantwortung der [Forschungsfrage](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Forschungsfrage) notwendig sind, sollen übernommen werden. Informationen über die durchgeführten Analysen und die Ergebnisse finden Sie (hier **TODO: Link zu Ergebnissen und Analysen einfügen**). Aus der Quelldatenbank ([source_breast_cancer](https://drive.google.com/file/d/1-5MLvQL65EestbJTTv_U8Sv75suGuJF-/view?usp=share_link)) wurden aus der Tabelle [patients](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) folgende personenbezogene Daten in das Datawarehouse in die Dimensionstabelle [D_patients](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_patients%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) übernommen:

|Spalte|Inhalt|
|----------|----------|
|Race|Rasse des Patienten / der Patientin - white, asian, black, native, other|
|Ethnicity|Ethnischer Hintergrund des Patienten / der Patientin - nonhispanic, hispanic|
|Gender|Geschlecht des Patienten / der Patientin - M = Männlich F = Weiblich|

Es wurde versucht, das Risiko der Re-Identifikation so gering wie möglich zu halten. Informationen über beispielsweise den Vor- und Zunamen, sowie das Geburts- und (wenn vorhanden) Sterbedatum wurden bewusst weggelassen, da es sich bei unserer Fragestellung um eine betriebswirtschaftliche Fragestellung nach dem Kostenfaktor einer Krebserkrankung handelt. Es ist nicht notwendig, auf den Patienten / die Patientin rückführen zu können, da es keine personenbezogene Analyse ist, sondern eine Breitbandanalyse über mehrere Personen / Personengruppen. Ebenso ist es nicht von Relevanz, wann die Personen geboren oder sind oder ob sie bereits gestorben sind. 

Die Informationen über Race, Ethnicity und Gender wurden übernommen, da, sollte die EDA-Analyse (** TODO: EINFÜGEN LINK EDA**) erfolgsversprechende Ergebnisse liefern, eine Subgruppenanalyse möglich sein soll, auch wenn sie im Rahmen dieses Projektes nicht durchgeführt werden kann. Des Weiteren ist die Inklusion zumindest einiger personenbezogener Daten sinnvoll, da man so einfacher confounding variables (Information über confounding variables siehe [hier](https://www.scribbr.com/methodology/confounding-variables/#:~:text=Example%20of%20a%20confounding%20variable,ice%20cream%20consumption%20causes%20sunburn%3F)) erkennen kann. 

Die Spalte "Id" in der Tabelle [patients](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) stellt bei der Anonymisierung eine Besonderheit dar. Sie enthält für jeden Patientendatensatz einen Unique-Identifier in Form einer Zeichenkette, welche einzigartig ist und den Patient / die Patientin kennzeichnet. Sie dient außerdem als Fremdschlüssel in anderen Tabellen, wann immer ein Patient / eine Patientin referenziert / hinterlegt werden soll.

In der Datawarehouse-Datenbank [DWH_breast_cancer](https://drive.google.com/file/d/1l-HcqCezubHnR737DkbiRzdHanP7_g_D/view?usp=share_link) wird die Patienten-Id verwendet, um die Dimensionstabelle [D_patients](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_patients%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) und die Faktentabelle [F_encounter_costs](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Faktentabelle-%22F_encounter_costs%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) zu verknüpfen. Damit keine Rückführung auf die Person hinter der Patienten-Id möglich ist, muss die Id vor die Übertragung in die [DWH-Datenbank](https://drive.google.com/file/d/1l-HcqCezubHnR737DkbiRzdHanP7_g_D/view?usp=share_link) pseudonymisiert werden. Informationen über die Pseudonymisierung finden Sie im Folgenden.

## Pseudonymisierung

Die Pseudonymisierung der Patienten-Ids erfolgt im Skript [ETL-Prozess.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/34fcad2686a01b0a55f25c7a334343d31c68674f/Code/ETL_Process.ipynb). Hierbei werden die Patienten-Ids mittels der Python-Bibliothek [hashlib](https://docs.python.org/release/3.8.10/library/hashlib.html) gehasht und somit pseudonymisiert. Die Bibliothek ist in Python selbst eingebunden (Doku über die Systemumgebung siehe [hier](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Systemumgebung)) und ist ein Interface, welches häufig genutzte hash-Funktionen bietet. 

In diesem Projekt wurde die kryptographische Hashfunktion [SHA256](https://ssl.de/ssl-glossar/sha-256.html) verwendet. Sie wandelt die Patienten-Ids in einen Hashwert um, welcher 256 bit lang ist. Als zusätzliche Sicherheit, und um ein Knacken des Schlüssels zu erschweren, wurde das sogenannte [Salting](https://www.thesslstore.com/blog/difference-encryption-hashing-salting/) verwendet. Bei dieser Technik wird der Input in den SHA256-Algorithmus um eine randomisierte Zeichenkette (Salt) ergänzt. Der Hash-Wert, welcher durch SHA256 erzeugt wird, wird dadurch zusätzlich randomisiert. Hat ein potentieller Angreifer keinen Zugriff auf das Salt, wird eine Rückführung erheblich erschwert. Informationen über das Salting können Sie [hier](https://www.cologne-intelligence.de/blog/pseudonymisierung-anonymisierung) nachlesen. Für die Erzeugung des Salts wurde die Python-Onboard-Bibliothek [random](https://docs.python.org/release/3.8.10/library/random.html) verwendet. 

Die ursprünglichen, nicht gehashten Patienten-Ids werden aus der Dimensionstabelle [D_patients](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_patients%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) entnommen und in ein Python-Dictionary als Keys geschrieben. 

Durch ebenjenes Dictionary wird mittels einer for-Schleife geloopt und jede Patienten-Id einzeln gehasht. Der gehashte Wert wird als Value ins Dictionary geschrieben. Anschließend werden die Patienten-Ids aus der Tabelle [D_patients](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_patients%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) und [F_encounter_costs](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Faktentabelle-%22F_encounter_costs%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) extrahiert und jeweils in einen Data-Frame gespeichert. Auf beide Data-Frames wird die Pandas-Methode [.replace()](https://pandas.pydata.org/pandas-docs/version/1.3/reference/api/pandas.DataFrame.replace.html#) angewendet. Dieser wird das gefüllte Dictionary übergeben und sie ersetzt alle Patienten-Ids, welche im Dictionary als Keys gespeichert sind und welche ein Äquivalent im Data-Frame haben, durch ihre respektiven, gehashten-Werte. 

Die vollständige Umsetzung der Pseudonymisierung, inklusive verschiedener Tests, können Sie im Skript nachlesen:
[Psuedonymisierung im ETL-Prozess](https://github.com/Fuenfgeld/DMA2023TeamA/blob/34fcad2686a01b0a55f25c7a334343d31c68674f/Code/ETL_Process.ipynb)

Eine graphische Übersicht über die groben Abläufe des Prozesses finden finden Sie hier:

![Anonymisierung_Pseudonymisierung](https://user-images.githubusercontent.com/122642723/218315971-0b7aa954-a9c7-46b6-9132-cbf8bec8ab65.png)


## Weitere Informationen

Sie können eine Übersicht über die Quelldatenbank, welche alle personenbezogenen Daten enthält, hier abrufen: [Datenbankschema Quelldatenbank](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema). Eine Übersicht über die DWH-Datenbank nach den Anonymisierungs- und Pseudonymisierungsschritten können Sie hier betrachten: [Datenbankschema des Data-Warehouse](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema-Datawarehouse).