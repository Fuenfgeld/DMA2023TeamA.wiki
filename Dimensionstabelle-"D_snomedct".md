# D_snomedct

Die Dimensionstabelle "D_snomedct" dient als Referenz zwischen [SNOMED CT Codes](https://browser.ihtsdotools.org/) und den zugehörigen SNOMED CT Terms. Für den Zweck des Projekts wurde die entsprechende Liste aus den in den folgenden Tabellen der [Quelldatenbank](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema) verwendeten Codes und zugehörigen Descriptions erstellt:
* [encounters](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Encounters%22) - `ReasonCode`, `ReasonDescription`
* [procedures](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Procedures%22) - `Code`, `Description`, `ReasonCode`, `ReasonDescription`
* [medications](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22medications%22) - `ReasonCode`, `ReasonDescription`
* [conditions](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Conditions%22) - `Code`, `Description`

## SQL-CREATE TABLE-Statement

_work in progress_

## Spalten-, Datentypen-, Index- und Schlüsselinformationen

In der folgenden Tabelle finden Sie Informationen über die Spalten, Datentypen, Indices, Primär- und Fremdschlüsselinformationen sowie eine kurze Beschreibung des Inhalts der Spalte. Außerdem enthält die Tabelle Informationen zum Ursprung der Daten (Quelldatenbank, Tabelle, Datentyp).  

Tabelle **"D_snomedct"**
| Spaltenname | Quelldatenbank | Quelltabelle | Quellspalte | Datentyp | Index |  Schlüsselinformationen| Beschreibung |
| ------------- | -------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Code | - | - | - | INTEGER | IX_D_SNOMEDCT_CODE | PRIMARY KEY | [SNOMED CT Code](https://browser.ihtsdotools.org/) (SCTID) |
| Term | - | - | - | VARCHAR | - |  | SNOMED CT Term |
