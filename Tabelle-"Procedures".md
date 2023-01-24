# Procedures

Die Tabelle "Procedures" enthält Informationen über die Behandlungen, denen sich Patient*innen aus der [Tabelle "Patients"](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22) unterzogen haben. Alle Prozeduren sind über einen Fremdschlüssel mit der [Tabelle "Encounters"](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Encounters%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) verknüpft, in welcher die Gründe für den Besuch einer medizinischen Einrichtung für jeden Patient / jede Patientin getrackt werden. Der Tabellenname, die Spaltennamen, Informationen über die Spalten, Primärschlüssel und Fremdschlüsselbeziehungen stammen aus der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary).

## SQL-CREATE TABLE-Statement

Die Erstellung der Tabelle wurde mittels SQL-CREATE TABLE-Statement im Skript [Setup_and_fill_Database.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Setup_and_fill_Database.ipynb) bewerkstelligt. 

Einen Permalink zum Codeblock im Skript finden sie hier: [CREATE TABLE procedures](https://vscode.dev/github.com/Fuenfgeld/DMA2023TeamA/blob/298f5d5bdd9259be2d34f7fda05550f82b31f15a/Code/Setup_and_fill_Database.ipynb#C13:L2)

## Spalten-, Datentypen-, Index- und Schlüsselinformationen

In der folgenden Tabelle finden Sie Informationen über die Spalten, Datentypen, Indices, Primär- und Fremdschlüsselinformationen sowie eine kurze Beschreibung des Inhalts der Spalte. 

Tabelle **"Procedures"**
| Spaltenname   | Datentyp      | Index        |  Schlüsselinformationen| Beschreibung
| ------------- | ------------- | -------------| ------------- |------------- |
| Date            | Datetime       | -------------| ------------- | Datum, an welchem die Behandlungsmethode angewandt wurde.
| Patient     | Varchar | -------------| [FOREIGN KEY](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) | Fremdschlüssel, referenziert [den Patient / die Patientin](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) 
| Encounter     | Varchar  | -------------| [FOREIGN KEY](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Encounters%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) | Fremdschlüssel, referenziert [die Behandlung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Encounters%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen)
| Code           | Integer  | -------------| ------------ | Behandlungs-[SNOMED-CT Code](https://browser.ihtsdotools.org/)
| Description | Varchar  | -------------| ------------- | Beschreibung der Behandlung
| Base_Cost | Float  | -------------| ------------- | Grundkosten der Behandlung
| ReasonCode  | Varchar  | -------------| ------------- | Diagnose-[SNOMED-CT Code](https://browser.ihtsdotools.org/)
| ReasonDescription  | Varchar  | -------------| ------------- | Beschreibung des ReasonCode



## Abweichungen zur Synthea-Dokumentation
In der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary#patients) werden zwei Spalten "Start" und "Stop" erwähnt, mit dem Vermerk  ["Date prior to v3.0.0"](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary#procedures). In der mittels Synthea generierten [Rohdatentabelle](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Daten/Quelldaten/procedures.csv) für die Tabelle "Procedures" ist lediglich die Spalte "Date" enthalten. Dies bedeutet, dass unser Rohdatenset vor Version v3.0.0 von Synthea erstellt wurde. 
