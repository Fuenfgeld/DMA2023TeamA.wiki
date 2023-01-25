# Encounters

Die Tabelle "Encounters" enthält Informationen über die Gründe, weswegen Patient*innen aus der [Tabelle "Patients"](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22) in medizinischen Einrichtungen in Behandlung gegangen sind. Des Weiteren sind die [Krankenversicherer](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Payers%22) der Patienten mit in der Tabelle über einen Fremdschlüssel verlinkt. Der Tabellenname, die Spaltennamen, Informationen über die Spalten, Primärschlüssel und Fremdschlüsselbeziehungen stammen aus der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary).

## SQL-CREATE TABLE-Statement

Die Erstellung der Tabelle wurde mittels SQL-CREATE TABLE-Statement im Skript [Setup_and_fill_Database.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Setup_and_fill_Database.ipynb) bewerkstelligt. 

Einen Permalink zum Codeblock im Skript finden sie hier: [CREATE TABLE encounters](https://vscode.dev/github.com/Fuenfgeld/DMA2023TeamA/blob/f11e3062e8dda262ffcdec7c4e8bc53152e9b834/Code/Setup_and_fill_Database.ipynb#C14:L1)

## Spalten-, Datentypen-, Index- und Schlüsselinformationen

In der folgenden Tabelle finden Sie Informationen über die Spalten, Datentypen, Indices, Primär- und Fremdschlüsselinformationen sowie eine kurze Beschreibung des Inhalts der Spalte. 

Tabelle **"Encounters"**
| Spaltenname   | Datentyp      | Index        |  Schlüsselinformationen | Beschreibung |
| ------------- | ------------- | -------------| ------------- | ------------- |
| Id            | Varchar       | -------------| PRIMARY KEY   | Einzigartiger Bezeichner der Behandlung |
| Start     | Datetime | -------------| ------------- | Beginn der Behandlung |
| Stop     | Datetime  | -------------| ------------- | Ende der Behandlung |
| Patient           | Varchar  | -------------| [FOREIGN KEY](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) | Fremdschlüssel, Referenziert [den Patient / die Patientin](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) 
| Organization | Varchar  | -------------| ------------- | Einzigartiger Bezeichner der medizinischen Einrichung <br> in welcher die Behandlung stattfand |
| Provider  | Varchar  | -------------| ------------- | Einzigartiger Bezeichner des behandelnden Arztes <br> / der behandelnden Ärztin
| Payer  | Varchar  | -------------| [FOREIGN KEY](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Payers%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) | Einzigartiger Bezeichner der [Krankenkasse](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Payers%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen)<br> des Patienten / der Patientin
| EncounterClass  | Varchar  | -------------| ------------- | Typ der Behandlung, bspw. ambulant(ambulantory)<br>Notfall(emergency), stationär(inpatient) <br>Vorsorge(wellness) oder Notfallambulant(urgentcare)
| Code  | Integer | -------------| ------------- | [SNOMED-CT Code](https://browser.ihtsdotools.org/)
| Description  | Varchar | -------------| ------------- | Beschreibung der Behandlung
| Base_Encounter_Cost  | Float  | -------------| ------------- | Grundkosten der Behandlung (ohne Medikation,<br> Impfungen, Untersuchungen und andere<br> Dienstleitungen
| Total_Claim_Cost  | Float  | -------------| ------------- | Vollständige Kosten
| Payer_Coverage  | Float  | -------------| ------------- | Betrag, welcher von der Krankenkasse übernommen wird
| ReasonCode  | Integer | -------------| ------------- | [SNOMED-CT](https://browser.ihtsdotools.org/) Diagnosecode für spezielle <br> Erkrankungen
| ReasonDescription | Varchar | -------------| ------------- | Beschreibung des ReasonCode


## Abweichungen zur Synthea-Dokumentation

Es wurde, für die Spalten "Id", Patient und Payer bewusst der Datentyp von dem in der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary#patients) vorgegebenen Datentyp "UUID" in "varchar" [geändert]https://github.com/Fuenfgeld/DMA2023TeamA/wiki/_new#spalten--datentypen--index--und-schl%C3%BCsselinformationen. Diese Änderung kann damit begründet werden, dass es für dieses Projekt nicht vorgesehen ist, neue Encounter-Daten zu der Tabelle hinzuzufügen. Somit spielt der Datentyp hier keine Rolle. 

Die Spalten "Provider" und "Organization" sind in der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary#patients) als Fremdschlüssel angegeben und referenzieren die Tabellen "Organization" und "Provider". Da diese Tabellen für unsere Forschungsfrage irrelevant sind, wurden sie nicht ins Relationschema der Datenbank integriert und deswegen auch kein Fremdschlüssel auf sie gesetzt. Stattdessen wurden die Werte für diese Spalten, so wie sie im [csv-Datendokument für die Tabelle "Encounters"](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Daten/Quelldaten/encounters.csv) stehen, übernommen. 
