# Procedures

Die Tabelle "Procedures" enthält Informationen über die Behandlungen, denen sich Patient*innen aus der [Tabelle "Patients"](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22) unterzogen haben. Alle Prozeduren sind über einen Fremdschlüssel mit der [Tabelle "Encounters"](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Encounters%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) verknüpft, in welcher die Gründe für den Besuch einer medizinischen Einrichtung für jeden Patient / jede Patientin getrackt werden. Der Tabellenname, die Spaltennamen, Informationen über die Spalten, Primärschlüssel und Fremdschlüsselbeziehungen stammen aus der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary).

## SQL-CREATE TABLE-Statement

Für die Erstellung der Tabelle wurde folgendes SQL-CREATE TABLE-Statement im Skript [Setup_and_fill_Database.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Setup_and_fill_Database.ipynb) verwendet:

`CREATE TABLE IF NOT EXISTS procedures (
                           DATE DATETIME,
                           PATIENT VARCHAR,
                           ENCOUNTER VARCHAR,
                           CODE INTEGER,
                           DESCRIPTION VARCHAR,
                           BASE_COST FLOAT,
                           REASONCODE VARCHAR,
                           REASONDESCRIPTION VARCHAR,
                           FOREIGN KEY (PATIENT)
                             REFERENCES patients (Id) 
                           FOREIGN KEY (Encounter)
                             REFERENCES encounters (Id) 
                           )`

## Spalten-, Datentypen-, Index- und Schlüsselinformationen

In der folgenden Tabelle finden Sie Informationen über die Spalten, Datentypen, Indices sowie Primär- und Fremdschlüsselinformationen. 

Tabelle **"Procedures"**
| Spaltenname   | Datentyp      | Index        |  Schlüsselinformationen| 
| ------------- | ------------- | -------------| ------------- |
| Date            | Datetime       | -------------| ------------- |
| Patient     | Varchar | -------------| [FOREIGN KEY](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) |
| Encounter     | Varchar  | -------------| [FOREIGN KEY](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Encounters%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) |
| Code           | Integer  | -------------| ------------ |
| Description | Varchar  | -------------| ------------- |
| Base_Cost | Float  | -------------| ------------- |
| ReasonCode  | Varchar  | -------------| ------------- |
| ReasonDescription  | Varchar  | -------------| ------------- |



## Abweichungen zur Synthea-Dokumentation
In der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary#patients) werden zwei Spalten "Start" und "Stop" erwähnt, mit dem Vermerk  ["Date prior to v3.0.0"](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary#procedures). In der mittels Synthea generierten [Rohdatentabelle](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Daten/Quelldaten/procedures.csv) für die Tabelle "Procedures" ist lediglich die Spalte "Date" enthalten. Dies bedeutet, dass unser Rohdatenset vor Version v3.0.0 von Synthea erstellt wurde. 
