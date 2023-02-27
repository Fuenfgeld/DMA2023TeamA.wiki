# Encounters

Die Tabelle "Encounters" enthält fallbezogene Informationen zum Aufenthalt von Patienten aus der [Tabelle "Patients"](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22) in medizinischen Einrichtungen. Des Weiteren sind die [Krankenversicherer](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Payers%22) der Patienten mit in der Tabelle über einen Fremdschlüssel verlinkt. Der Tabellenname, die Spaltennamen, Informationen über die Spalten, Primärschlüssel und Fremdschlüsselbeziehungen stammen aus der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary).

## SQL-CREATE TABLE-Statement

Die Erstellung der Tabelle wurde mittels SQL-CREATE TABLE-Statement im Skript [Setup_and_fill_Database.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Setup_and_fill_Database.ipynb) ([Direktlink Google Colab](https://colab.research.google.com/drive/17IdUgHlXu3w-wavF39_HzXBNMvKY2slT)) bewerkstelligt. 

Einen Permalink zum Codeblock im Skript finden sie hier: [CREATE TABLE encounters](https://vscode.dev/github.com/Fuenfgeld/DMA2023TeamA/blob/07c773f5b91c44ab7043812e9f4337ac20bfe1d4/Code/Setup_and_fill_Database.ipynb#C18:L2-L22)

## Spalten-, Datentypen-, Index- und Schlüsselinformationen

In der folgenden Tabelle finden Sie Informationen über die Spalten, Datentypen, Indices, Primär- und Fremdschlüsselinformationen sowie eine kurze Beschreibung des Inhalts der Spalte. 

Tabelle **"Encounters"**
| Spaltenname   | Datentyp      | Index        |  Schlüsselinformationen | Beschreibung |
| ------------- | ------------- | -------------| ------------- | ------------- |
| Id            | Varchar       | IX_ENCOUNTERS_Id | PRIMARY KEY   | Einzigartiger Bezeichner des Behandlungsfalls |
| Start     | Datetime | -------------| ------------- | Beginn des Behandlungsfalls |
| Stop     | Datetime  | -------------| ------------- | Ende des Behandlungsfalls |
| Patient           | Varchar  | IX_ENCOUNTERS_PATIENT | [FOREIGN KEY](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) | Fremdschlüssel, referenziert den Patient / die Patientin in der Tabelle [patients](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) 
| Organization | Varchar  | IX_ENCOUNTERS_ORGANIZATION | ------------- | Einzigartiger Bezeichner der behandelnden medizinischen Einrichung  |
| Provider  | Varchar  | IX_ENCOUNTERS_PROVIDER | ------------- | Einzigartiger Bezeichner des behandelnden Arztes / der behandelnden Ärztin
| Payer  | Varchar  | IX_ENCOUNTERS_PAYER | [FOREIGN KEY](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Payers%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) | Fremdschlüssel, referenziert die zahlende Versicherung in der Tabelle [payers](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Payers%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) des Patienten / der Patientin
| EncounterClass  | Varchar  | -------------| ------------- | Typ der Behandlung, bspw. ambulant (ambulatory), Notfall (emergency), stationär (inpatient), Vorsorge (wellness) oder Notfall (urgentcare)
| Code  | Integer | IX_ENCOUNTERS_CODE | ------------- | [SNOMED-CT Code](https://browser.ihtsdotools.org/) des Behandlungstyps (SCTID)
| Description  | Varchar | -------------| ------------- | Beschreibung des Behandlungstyps (SNOMED CT Term)
| Base_Encounter_Cost  | Float  | -------------| ------------- | Grundkosten der Behandlung (ohne Einzelkosten für Medikation, Impfungen, Untersuchungen und andere Dienstleistungen)
| Total_Claim_Cost  | Float  | -------------| ------------- | Gesamtkosten des Behandlungsfalls, einschließlich aller Einzelposten
| Payer_Coverage  | Float  | -------------| ------------- | von der Versicherung übernommene oder erstattete Kosten
| ReasonCode  | Integer | IX_ENCOUNTERS_REASONCODE | ------------- | falls der Behandlungsfall aufgrund einer bestimmten Erkrankung erfolgte: <br< [SNOMED-CT Code](https://browser.ihtsdotools.org/) der zugrundeliegenden Erkrankung (SCTID)
| ReasonDescription | Varchar | -------------| ------------- | textuelle Beschreibung der zugrundeliegenden Erkrankung (SNOMED CT Term)


## Abweichungen zur Synthea-Dokumentation

Es wurde, für die Spalten `Id`, `Patient` und `Payer` bewusst der Datentyp von dem in der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary#encounters) vorgegebenen Datentyp "UUID" in "varchar" geändert. Diese Änderung kann damit begründet werden, dass es für dieses Projekt nicht vorgesehen ist, neue Encounter-Daten zu der Tabelle hinzuzufügen. Somit spielt der Datentyp hier keine Rolle. 

Abweichend von der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary#encounters) werden die Spalten `Code` und `ReasonCode` (SNOMED CT Codes) als "Integer" statt als "String" gespeichert.

Die Spalten `Provider` und `Organization` sind in der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary) als Fremdschlüssel angegeben und referenzieren die Tabellen "Organization" und "Provider". Da diese Tabellen für unsere Forschungsfrage irrelevant sind, wurden sie nicht in das Relationenschema der Datenbank integriert und deswegen auch kein Fremdschlüssel auf sie gesetzt.
