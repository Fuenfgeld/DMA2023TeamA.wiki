# D_payers

Die Dimensionstabelle "D_payers" enthält organisatorische Daten zu den Versicherungen. Diese Tabelle enthält ausgewählte Informationen aus der Tabelle [payers](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22payers%22) der [Quelldatenbank](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema). 

## SQL-Statements

Die Erstellung der Tabelle wurde mittels SQL-CREATE TABLE-Statement im Skript [ETL_Process.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/ETL_Process.ipynb) bewerkstelligt.

Einen Permalink zum Codeblock im Skript zur Erstellung der Tabelle finden Sie hier: [create_D_payers](https://github.com/Fuenfgeld/DMA2023TeamA/blob/a8da2a59e9b3e4c958e280528785e9aa5c6d16a8/Code/ETL_Process.ipynb#L31-L34)

Einen Permalink zum Codeblock im Skript zur Extraktion der benötigten Daten aus der Quelldatenbank finden Sie hier: [D_payers_extract](https://github.com/Fuenfgeld/DMA2023TeamA/blob/a8da2a59e9b3e4c958e280528785e9aa5c6d16a8/Code/ETL_Process.ipynb#L29-L33)

## Spalten-, Datentypen-, Index- und Schlüsselinformationen

In der folgenden Tabelle finden Sie Informationen über die Spalten, Datentypen, Indices, Primär- und Fremdschlüsselinformationen sowie eine kurze Beschreibung des Inhalts der Spalte. Außerdem enthält die Tabelle Informationen zum Ursprung der Daten (Quelldatenbank, Tabelle, Spalte).  

Tabelle **"D_payers"**
| Spaltenname | Quelldatenbank | Quelltabelle | Quellspalte | Datentyp | Index |  Schlüsselinformationen| Beschreibung |
| ------------- | -------------- | ------------- | ------------- |------------- | -------------| ------------- |------------- |
| Id | breast_cancer_source.db | payers | Id | VARCHAR | IX_D_PAYERS_Id | PRIMARY KEY | Einzigartiger Bezeichner der Versicherung | 
| Name | breast_cancer_source.db | payers | name | VARCHAR | | | Name der Versicherung | 
