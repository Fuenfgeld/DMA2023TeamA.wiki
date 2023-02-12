# D_patients

Die Dimensionstabelle "D_patients" enthält Stammdaten zu den Patienten. Diese Tabelle enthält ausgewählte Informationen aus der Tabelle [patients](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22) der [Quelldatenbank](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema). 

## SQL-Statements

Die Erstellung der Tabelle wurde mittels SQL-CREATE TABLE-Statement im Skript [ETL_Process.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/ETL_Process.ipynb) bewerkstelligt.

Einen Permalink zum Codeblock im Skript zur Erstellung der Tabelle finden Sie hier: [create_D_patients](https://github.com/Fuenfgeld/DMA2023TeamA/blob/a8da2a59e9b3e4c958e280528785e9aa5c6d16a8/Code/ETL_Process.ipynb#L21-L28)

Einen Permalink zum Codeblock im Skript zur Extraktion der benötigten Daten aus der Quelldatenbank finden Sie hier: [D_patients_extract](https://github.com/Fuenfgeld/DMA2023TeamA/blob/a8da2a59e9b3e4c958e280528785e9aa5c6d16a8/Code/ETL_Process.ipynb#L15-L23)

## Spalten-, Datentypen-, Index- und Schlüsselinformationen

In der folgenden Tabelle finden Sie Informationen über die Spalten, Datentypen, Indices, Primär- und Fremdschlüsselinformationen sowie eine kurze Beschreibung des Inhalts der Spalte. Außerdem enthält die Tabelle Informationen zum Ursprung der Daten (Quelldatenbank, Tabelle, Spalte).  

Tabelle **"D_patients"**
| Spaltenname | Quelldatenbank | Quelltabelle | Quellspalte | Datentyp | Index |  Schlüsselinformationen| Beschreibung |
| ------------- | -------------- | ------------- | ------------- |------------- | -------------| ------------- |------------- |
|Id|breast_cancer_source.db|patients|Id|VARCHAR|IX_D_PATIENTS_Id|PRIMARY KEY|Eindeutiger Bezeichner des Patienten / der Patientin|
|BIRTHDATE|breast_cancer_source.db|patients|BirthDate|DATE|||Geburtsdatum (YYYY-MM-DD) des Patienten / der Patientin|
|DEATHDATE|breast_cancer_source.db|patients|DeathDate|DATE|||Todesdatum (YYYY-MM-DD) des Patienten / der Patientin|
|FIRST|breast_cancer_source.db|patients|First|VARCHAR|||Vorname des Patienten / der Patientin|
|LAST|breast_cancer_source.db|patients|Last|VARCHAR|||Nachname des Patienten / der Patientin|
|RACE|breast_cancer_source.db|patients|Race|VARCHAR|||Rasse des Patienten / der Patientin - white, asian, black, native, other|
|ETHNICITY|breast_cancer_source.db|patients|Ethnicity|VARCHAR|||Ethnischer Hintergrund des Patienten / der Patientin - nonhispanic, hispanic|
|GENDER|breast_cancer_source.db|patients|Gender|CHAR(1)|||Geschlecht des Patienten / der Patientin - M = Männlichm F = Weiblich|
|HEALTHCARE_EXPENSES|breast_cancer_source.db|patients|Healthcare_Expenses|FLOAT|||Gesamtkosten der medizinischen Versorgung (über die gesamte Lebensdauer des Patienten / der Patientin hinweg)|
|HEALTHCARE_COVERAGE|breast_cancer_source.db|patients|Healthcare_Coverage|FLOAT|||Gesamtkosten der medizinischen Versorgung (über die gesamte Lebensdauer des Patienten / der Patientin hinweg)| die von einer Versicherung übernommen wurden|