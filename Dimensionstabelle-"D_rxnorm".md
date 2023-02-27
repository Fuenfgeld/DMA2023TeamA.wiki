# D_rxnorm

Die Dimensionstabelle "D_rxnorm" dient als Referenz zwischen RXNorm Codes und den zugehörigen Namen. Für den Zweck des Projekts wurde die entsprechende Liste aus den Spalten `Code` und `Description` der Tabelle [medications](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22medications%22) der [Quelldatenbank](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema) erstellt. 

## SQL-Statements

Die Erstellung der Tabelle wurde mittels SQL-CREATE TABLE-Statement im Skript [ETL_Process.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/ETL_Process.ipynb) ([Direktlink Google Colab](https://colab.research.google.com/drive/1P-eQi1vysr8FORgWgU3Qk2y2AploQfDt)) bewerkstelligt.

Einen Permalink zum Codeblock im Skript zur Erstellung der Tabelle finden Sie hier: [create_D_rxnorm](https://vscode.dev/github.com/Fuenfgeld/DMA2023TeamA/blob/07c773f5b91c44ab7043812e9f4337ac20bfe1d4/Code/ETL_Process.ipynb#C11:L43-L46)

Einen Permalink zum Codeblock im Skript zur Extraktion der benötigten Daten aus der Quelldatenbank finden Sie hier: 
[D_rxnorm_extract](https://vscode.dev/github.com/Fuenfgeld/DMA2023TeamA/blob/07c773f5b91c44ab7043812e9f4337ac20bfe1d4/Code/ETL_Process.ipynb#C17:L70-L74)

## Spalten-, Datentypen-, Index- und Schlüsselinformationen

In der folgenden Tabelle finden Sie Informationen über die Spalten, Datentypen, Indices, Primär- und Fremdschlüsselinformationen sowie eine kurze Beschreibung des Inhalts der Spalte. Außerdem enthält die Tabelle Informationen zum Ursprung der Daten (Quelldatenbank, Tabelle, Datentyp).  

Tabelle **"D_rxnorm"**
| Spaltenname | Quelldatenbank | Quelltabelle | Quellspalte | Datentyp | Index |  Schlüsselinformationen| Beschreibung |
| ------------- | -------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Code | - | - | - | INTEGER | IX_D_RXNORM_CODE | PRIMARY KEY | [RxNorm Code](https://www.nlm.nih.gov/research/umls/rxnorm/index.html) der Medikation (RxNorm CUI) |
| Name | - | - | - | VARCHAR | - |  |RxNorm Name der Medikation |
