# D_payers

Die Dimensionstabelle "D_payers" enthält organisatorische Daten zu den Versicherungen. Diese Tabelle enthält ausgewählte Informationen aus der Tabelle [payers](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22payers%22) der [Quelldatenbank](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema). 

## SQL-CREATE TABLE-Statement

_work in progress_

## Spalten-, Datentypen-, Index- und Schlüsselinformationen

In der folgenden Tabelle finden Sie Informationen über die Spalten, Datentypen, Indices, Primär- und Fremdschlüsselinformationen sowie eine kurze Beschreibung des Inhalts der Spalte. Außerdem enthält die Tabelle Informationen zum Ursprung der Daten (Quelldatenbank, Tabelle, Datentyp).  

Tabelle **"D_payers"**
| Spaltenname | Quelldatenbank | Quelltabelle | Quellspalte | Datentyp | Index |  Schlüsselinformationen| Beschreibung |
| ------------- | -------------- | ------------- | ------------- |------------- | -------------| ------------- |------------- |
| Id | breast_cancer_source.db | payers | Id | VARCHAR | IX_D_PAYERS_Id | PRIMARY KEY | Einzigartiger Bezeichner der Versicherung | 
| Name | breast_cancer_source.db | payers | name | VARCHAR | | | Name der Versicherung | 
