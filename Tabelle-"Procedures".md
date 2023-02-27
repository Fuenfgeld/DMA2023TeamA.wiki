# Procedures

Die Tabelle "Procedures" enthält Informationen über die Prozeduren (Untersuchungen, Operationen), denen sich Patienten / Patientinnen aus der [Tabelle "Patients"](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22) unterzogen haben. Alle Prozeduren sind über einen Fremdschlüssel an einen bestimmten Behandlungsfall in der [Tabelle "Encounters"](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Encounters%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) verknüpft. Der Tabellenname, die Spaltennamen, Informationen über die Spalten, Primärschlüssel und Fremdschlüsselbeziehungen stammen aus der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary).

## SQL-CREATE TABLE-Statement

Die Erstellung der Tabelle wurde mittels SQL-CREATE TABLE-Statement im Skript [Setup_and_fill_Database.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Setup_and_fill_Database.ipynb) ([Direktlink Google Colab](https://colab.research.google.com/drive/17IdUgHlXu3w-wavF39_HzXBNMvKY2slT)) bewerkstelligt. 

Einen Permalink zum Codeblock im Skript finden sie hier: [CREATE TABLE procedures](https://vscode.dev/github.com/Fuenfgeld/DMA2023TeamA/blob/07c773f5b91c44ab7043812e9f4337ac20bfe1d4/Code/Setup_and_fill_Database.ipynb#C17:L2-L15)

## Spalten-, Datentypen-, Index- und Schlüsselinformationen

In der folgenden Tabelle finden Sie Informationen über die Spalten, Datentypen, Indices, Primär- und Fremdschlüsselinformationen sowie eine kurze Beschreibung des Inhalts der Spalte. 

Tabelle **"Procedures"**
| Spaltenname   | Datentyp      | Index        |  Schlüsselinformationen| Beschreibung
| ------------- | ------------- | -------------| ------------- |------------- |
| Date            | Datetime       | -------------| ------------- | Datum, an welchem die Prozedur erfolgte.
| Patient     | Varchar | IX_PROCEDURES_PATIENT | [FOREIGN KEY](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) | Fremdschlüssel, referenziert den Patient / die Patientin in der Tabelle [patients](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) 
| Encounter     | Varchar  | IX_PROCEDURES_ENCOUNTER | [FOREIGN KEY](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Encounters%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) | Fremdschlüssel, referenziert den Behandlungsfall in der Tabelle [encounters](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Encounters%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen)
| Code           | Integer  | IX_PROCEDURES_CODE | ------------ | [SNOMED-CT Code](https://browser.ihtsdotools.org/) für die erfolgte Prozedur (SCT ID)
| Description | Varchar  | -------------| ------------- | Beschreibung der erfolgten Prozedur (SNOMED CT Term)
| Base_Cost | Float  | -------------| ------------- | Einzelkosten der erfolgten Prozedur
| ReasonCode  | Integer  | IX_PROCEDURES_REASONCODE | ------------- | [SNOMED-CT Code](https://browser.ihtsdotools.org/) der zugrundeliegenden Diagnose (SCTID)
| ReasonDescription  | Varchar  | -------------| ------------- | Beschreibung der zugrundeliegenden Diagnose (SNOMED CT Term)


## Abweichungen zur Synthea-Dokumentation
In der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary#procedures) werden zwei Spalten "Start" und "Stop" erwähnt, mit dem Vermerk  "Date prior to v3.0.0". In der mittels Synthea generierten [Rohdatentabelle](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Daten/Quelldaten/procedures.csv) für die Tabelle "Procedures" ist lediglich die Spalte `Date` enthalten. Dies bedeutet, dass unser Rohdatenset vor Version v3.0.0 von Synthea erstellt wurde.  

Abweichend von der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary#procedures) werden die Spalten `Code` und `ReasonCode` (SNOMED CT Codes) als Integer statt als String gespeichert.
