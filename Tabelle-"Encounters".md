# Encounters

Die Tabelle "Encounters" enthält Informationen über die Gründe, weswegen Patient*innen aus der [Tabelle "Patients"](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22) in medizinischen Einrichtungen in Behandlung gegangen sind. Des Weiteren sind die [Krankenversicherer](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Payers%22) der Patienten mit in der Tabelle über einen Fremdschlüssel verlinkt. Der Tabellenname, die Spaltennamen, Informationen über die Spalten, Primärschlüssel und Fremdschlüsselbeziehungen stammen aus der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary).

## SQL-CREATE TABLE-Statement

Für die Erstellung der Tabelle wurde folgendes SQL-CREATE TABLE-Statement im Skript [Setup_and_fill_Database.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Setup_and_fill_Database.ipynb) verwendet:

`CREATE TABLE IF NOT EXISTS encounters (
                           Id Varchar PRIMARY KEY,
                           START DATETIME,
                           STOP DATETIME,
                           PATIENT VARCHAR,
                           ORGANIZATION VARCHAR,
                           PROVIDER VARCHAR,
                           PAYER VARCHAR,
                           ENCOUNTERCLASS VARCHAR,
                           CODE INTEGER,
                           DESCRIPTION VARCHAR,
                           BASE_ENCOUNTER_COST FLOAT,
                           TOTAL_CLAIM_COST FLOAT,
                           PAYER_COVERAGE FLOAT,
                           REASONCODE INTEGER,
                           REASONDESCRIPTION VARCHAR,
                           FOREIGN KEY (PATIENT)
                             REFERENCES patients (Id)
                           FOREIGN KEY (PAYER)
                             REFERENCES payers (Id)
                           )`

## Spalten-, Datentypen-, Index- und Schlüsselinformationen

In der folgenden Tabelle finden Sie Informationen über die Spalten, Datentypen, Indices sowie Primär- und Fremdschlüsselinformationen. 

Tabelle **"Encounters"**
| Spaltenname   | Datentyp      | Index        |  Schlüsselinformationen| 
| ------------- | ------------- | -------------| ------------- |
| Id            | Varchar       | -------------| PRIMARY KEY   |
| Start     | Datetime | -------------| ------------- |
| Stop     | Datetime  | -------------| ------------- |
| Patient           | Varchar  | -------------| [FOREIGN KEY](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) |
| Organization | Varchar  | -------------| ------------- |
| Provider  | Varchar  | -------------| ------------- |
| Payer  | Varchar  | -------------| [FOREIGN KEY](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Payers%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) |
| EncounterClass  | Varchar  | -------------| ------------- |
| Code  | Integer | -------------| ------------- |
| Description  | Varchar | -------------| ------------- |
| Base_Encounter_Cost  | Float  | -------------| ------------- |
| Total_Claim_Cost  | Float  | -------------| ------------- |
| Payer_Coverage  | Float  | -------------| ------------- |
| ReasonCode  | Integer | -------------| ------------- |
| ReasonDescription | Varchar | -------------| ------------- |


## Abweichungen zur Synthea-Dokumentation

Es wurde, für die Spalten "Id", Patient und Payer bewusst der Datentyp von dem in der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary#patients) vorgegebenen Datentyp "UUID" in "varchar" [geändert]https://github.com/Fuenfgeld/DMA2023TeamA/wiki/_new#spalten--datentypen--index--und-schl%C3%BCsselinformationen. Diese Änderung kann damit begründet werden, dass es für dieses Projekt nicht vorgesehen ist, neue Encounter-Daten zu der Tabelle hinzuzufügen. Somit spielt der Datentyp hier keine Rolle. 

Die Spalten "Provider" und "Organization" sind in der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary#patients) als Fremdschlüssel angegeben und referenzieren die Tabellen "Organization" und "Provider". Da diese Tabellen für unsere Forschungsfrage irrelevant sind, wurden sie nicht ins Relationschema der Datenbank integriert und deswegen auch kein Fremdschlüssel auf sie gesetzt. Stattdessen wurden die Werte für diese Spalten, so wie sie im [csv-Datendokument für die Tabelle "Encounters"](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Daten/Quelldaten/encounters.csv) stehen, übernommen. 
