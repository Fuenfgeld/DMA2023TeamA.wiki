# Conditions

Die Tabelle "Conditions" enthält Informationen über die Vorerkrankungen, die Patient*innen aus der [Tabelle "Patients"](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22) haben. Allen Vorerkrankungen ist, über einen Fremdschlüssel mit der [Tabelle "Encounters"](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Encounters%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) die Encounter-ID zugeordnet, unter welcher die Vorerkrankung diagnostiziert / behandelt / notfallmedizinisch versorgt wurde. Der Tabellenname, die Spaltennamen, Informationen über die Spalten, Primärschlüssel und Fremdschlüsselbeziehungen stammen aus der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary).

## SQL-CREATE TABLE-Statement

Die Erstellung der Tabelle wurde mittels SQL-CREATE TABLE-Statement im Skript [Setup_and_fill_Database.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Setup_and_fill_Database.ipynb) bewerkstelligt. 

Einen Permalink zum Codeblock im Skript finden sie hier:[CREATE TABLE conditions](https://vscode.dev/github.com/Fuenfgeld/DMA2023TeamA/blob/298f5d5bdd9259be2d34f7fda05550f82b31f15a/Code/Setup_and_fill_Database.ipynb#C15:L1)

## Spalten-, Datentypen-, Index- und Schlüsselinformationen

In der folgenden Tabelle finden Sie Informationen über die Spalten, Datentypen, Indices, Primär- und Fremdschlüsselinformationen sowie eine kurze Beschreibung des Inhalts der Spalte. 

Tabelle **"Conditions"**
| Spaltenname   | Datentyp      | Index        |  Schlüsselinformationen| Beschreibung 
| ------------- | ------------- | -------------| ------------- | ------------- |
| Start            | Date       | -------------| ------------- | Datum, an welchem die Erkankung diagnostiziert wurde
| Stop           | Date  | -------------| ------------ | Falls vorhanden: Datum, ab welchem die Erkrankung <br> als geheilt gilt 
| Patient     | Varchar | -------------| [FOREIGN KEY](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) | Fremdschlüssel, referenziert [den Patient / die Patientin](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen)
| Encounter     | Varchar  | -------------| [FOREIGN KEY](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Encounters%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) | Fremdschlüssel, referenziert [die Behandlung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Encounters%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen)
| Code | Integer  | -------------| ------------- | [SNOMED-CT Code](https://browser.ihtsdotools.org/)
| Description | Varchar  | -------------| ------------- | Beschreibung der Erkrankung


## Abweichungen zur Synthea-Dokumentation
Es wurde, für die Spalten "Patient" und "Encounter", bewusst der Datentyp von dem in der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary#patients) vorgegebenen Datentyp "UUID" in "varchar" [geändert]https://github.com/Fuenfgeld/DMA2023TeamA/wiki/_new#spalten--datentypen--index--und-schl%C3%BCsselinformationen. Diese Änderung kann damit begründet werden, dass es für dieses Projekt nicht vorgesehen ist neue Daten in "Patient" oder "Encounter" einzufügen.
