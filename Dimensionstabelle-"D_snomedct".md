# D_snomedct

Die Dimensionstabelle "D_snomedct" dient als Referenz zwischen [SNOMED CT Codes](https://browser.ihtsdotools.org/) und den zugehörigen SNOMED CT Terms. Für den Zweck des Projekts wurde die entsprechende Liste aus den in den folgenden Tabellen der [Quelldatenbank](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema) verwendeten Codes und zugehörigen Descriptions erstellt:
* [encounters](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Encounters%22) - `ReasonCode`, `ReasonDescription`
* [procedures](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Procedures%22) - `Code`, `Description`, `ReasonCode`, `ReasonDescription`
* [medications](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22medications%22) - `ReasonCode`, `ReasonDescription`
* [conditions](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Conditions%22) - `Code`, `Description`

## SQL-Statements

Die Erstellung der Tabelle wurde mittels SQL-CREATE TABLE-Statement im Skript [ETL_Process.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/ETL_Process.ipynb) bewerkstelligt.

Einen Permalink zum Codeblock im Skript zur Erstellung der Tabelle finden Sie hier: [create_D_snomedct](https://github.com/Fuenfgeld/DMA2023TeamA/blob/a8da2a59e9b3e4c958e280528785e9aa5c6d16a8/Code/ETL_Process.ipynb#L37-L40)

Einen Permalink zum Codeblock im Skript zur Extraktion der benötigten Daten aus der Quelldatenbank finden Sie hier: [D_snomedct_extract](https://github.com/Fuenfgeld/DMA2023TeamA/blob/a8da2a59e9b3e4c958e280528785e9aa5c6d16a8/Code/ETL_Process.ipynb#L39-L64)

## Spalten-, Datentypen-, Index- und Schlüsselinformationen

In der folgenden Tabelle finden Sie Informationen über die Spalten, Datentypen, Indices, Primär- und Fremdschlüsselinformationen sowie eine kurze Beschreibung des Inhalts der Spalte. Außerdem enthält die Tabelle Informationen zum Ursprung der Daten (Quelldatenbank, Tabelle, Spalte).  

Tabelle **"D_snomedct"**
| Spaltenname | Quelldatenbank | Quelltabelle | Quellspalte | Datentyp | Index |  Schlüsselinformationen| Beschreibung |
| ------------- | -------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Code | - | - | - | INTEGER | IX_D_SNOMEDCT_CODE | PRIMARY KEY | [SNOMED CT Code](https://browser.ihtsdotools.org/) (SCTID) |
| Term | - | - | - | VARCHAR | - |  | SNOMED CT Term |
