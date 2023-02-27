# Conditions

Die Tabelle "Conditions" enthält Informationen zu Erkrankungen oder Diagnosen, die Patienten aus der [Tabelle "Patients"](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22) haben. Allen Diagnosen ist, über einen Fremdschlüssel mit der [Tabelle "Encounters"](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Encounters%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) der Aufenthalt zugeordnet, an dem die Diagnose gestellt wurde. Der Tabellenname, die Spaltennamen, Informationen über die Spalten, Primärschlüssel und Fremdschlüsselbeziehungen stammen aus der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary).

## SQL-CREATE TABLE-Statement

Die Erstellung der Tabelle wurde mittels SQL-CREATE TABLE-Statement im Skript [Setup_and_fill_Database.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Setup_and_fill_Database.ipynb) ([Direktlink Google Colab](https://colab.research.google.com/drive/17IdUgHlXu3w-wavF39_HzXBNMvKY2slT)) bewerkstelligt. 

Einen Permalink zum Codeblock im Skript finden sie hier: [CREATE TABLE conditions](https://vscode.dev/github.com/Fuenfgeld/DMA2023TeamA/blob/07c773f5b91c44ab7043812e9f4337ac20bfe1d4/Code/Setup_and_fill_Database.ipynb#C19:L2-L13)

## Spalten-, Datentypen-, Index- und Schlüsselinformationen

In der folgenden Tabelle finden Sie Informationen über die Spalten, Datentypen, Indices, Primär- und Fremdschlüsselinformationen sowie eine kurze Beschreibung des Inhalts der Spalte. 

Tabelle **"Conditions"**
| Spaltenname   | Datentyp      | Index        |  Schlüsselinformationen | Beschreibung |
| ------------- | ------------- | -------------| ------------- | ------------- |
| Start            | Date       | -------------| ------------- | Datum der Diagnosestellung |
| Stop           | Date  | -------------| ------------ | Falls zutreffend: Datum, ab dem die Erkrankung nicht mehr vorliegt | 
| Patient     | Varchar | IX_CONDITIONS_PATIENT | [FOREIGN KEY](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) | Fremdschlüssel, referenziert den Patient / die Patientin in der Tabelle [patients](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) |
| Encounter     | Varchar  | IX_CONDITIONS_ENCOUNTER | [FOREIGN KEY](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Encounters%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) | Fremdschlüssel, referenziert den Behandlungsfall in der Tabelle [encounters](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Encounters%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) |
| Code | Integer  | IX_CONDITIONS_CODE | ------------- | [SNOMED-CT Code](https://browser.ihtsdotools.org/) (SCTID) der Diagnose |
| Description | Varchar  | -------------| ------------- | Beschreibung der Diagnose (SNOMED CT Term) |


## Abweichungen zur Synthea-Dokumentation
Es wurde, für die Spalten `Patient` und `Encounter`, bewusst der Datentyp von dem in der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary#conditions) vorgegebenen Datentyp "UUID" in "varchar" geändert. Diese Änderung kann damit begründet werden, dass es für dieses Projekt nicht vorgesehen ist neue Daten in "Patient" oder "Encounter" einzufügen.

Abweichend von der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary#conditions) wird die Spalte `Code` (SNOMED CT Code) als Integer statt als String gespeichert.