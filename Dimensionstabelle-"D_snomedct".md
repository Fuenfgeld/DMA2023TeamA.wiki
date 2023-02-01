# D_snomedct

Die Dimensionstabelle "D_snomedct" dient als Referenz zwischen SNOMED CT Codes und den zugehörigen SNOMED CT Terms. Für den Zweck des Projekts wurde die entsprechende Liste aus den in den Tabellen der [Quelldatenbank](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema) verwendeten Codes und zugehörigen Descriptions erstellt. 

_work in progress: Auflistung der verwendeten Quelltabellen und -spalten_ 

## SQL-CREATE TABLE-Statement

_work in progress_

## Spalten-, Datentypen-, Index- und Schlüsselinformationen

In der folgenden Tabelle finden Sie Informationen über die Spalten, Datentypen, Indices, Primär- und Fremdschlüsselinformationen sowie eine kurze Beschreibung des Inhalts der Spalte. Außerdem enthält die Tabelle Informationen zum Ursprung der Daten (Quelldatenbank, Tabelle, Datentyp).  

Tabelle **"D_snomedct"**
| Spaltenname | Quelldatenbank | Quelltabelle | Quellspalte | Datentyp | Index |  Schlüsselinformationen| Beschreibung |
| ------------- | -------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Code | - | - | - | INTEGER | - | PRIMARY KEY | SNOMED CT Code (SCTID) |
| Term | - | - | - | VARCHAR | - |  | SNOMED CT Term |
