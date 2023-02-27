# F_encounter_costs

Die Faktentabelle "F_encounter_costs" enthält relevante Daten, inklusive Abrechnungsdaten und Diagnosen, zu den einzelnen Behandlungsfällen. Diese Tabelle kombiniert Informationen aus den folgenden über Joins (auf die eindeutige Encounter-ID) verknüpften Tabellen der [Quelldatenbank](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema):
* [encounters](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Encounters%22)
* [procedures](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Procedures%22)
* [medications](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22medications%22)
* [conditions](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Conditions%22)

## SQL-Statements

Die Erstellung der Tabelle wurde mittels SQL-CREATE TABLE-Statement im Skript [ETL_Process.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/ETL_Process.ipynb) ([Direktlink Google Colab](https://colab.research.google.com/drive/1P-eQi1vysr8FORgWgU3Qk2y2AploQfDt)) bewerkstelligt.

Einen Permalink zum Codeblock im Skript zur Erstellung der Tabelle finden Sie hier: [create_F_encounter_costs](https://vscode.dev/github.com/Fuenfgeld/DMA2023TeamA/blob/07c773f5b91c44ab7043812e9f4337ac20bfe1d4/Code/ETL_Process.ipynb#C11:L50-L95)

Einen Permalink zum Codeblock im Skript zur Extraktion der benötigten Daten aus der Quelldatenbank finden Sie hier: [F_encounter_costs_extract](https://vscode.dev/github.com/Fuenfgeld/DMA2023TeamA/blob/07c773f5b91c44ab7043812e9f4337ac20bfe1d4/Code/ETL_Process.ipynb#C17:L80-L114)

## Spalten-, Datentypen-, Index- und Schlüsselinformationen

In der folgenden Tabelle finden Sie Informationen über die Spalten, Datentypen, Indices, Primär- und Fremdschlüsselinformationen sowie eine kurze Beschreibung des Inhalts der Spalte. Außerdem enthält die Tabelle Informationen zum Ursprung der Daten (Quelldatenbank, Tabelle, Spalte).

Tabelle **"F_encounter_costs"**
| Spaltenname | Quelldatenbank | Quelltabelle | Quellspalte | Datentyp | Index |  Schlüsselinformationen| Beschreibung |
| ------------- | -------------- | ------------- | ------------- |------------- | -------------| ------------- |------------- |
|Id|-|-|-|INTEGER|IX_F_ENCOUNTER_COSTS_Id|PRIMARY KEY|Laufende Nummer als eindeutiger Index|
|ENC_ID|breast_cancer_source.db|encounters|Id|VARCHAR|IX_F_ENCOUNTER_COSTS_ENC_Id||Einzigartiger Bezeichner des Behandlungsfalls|
|ENC_START|breast_cancer_source.db|encounters|Start|DATETIME|||Beginn des Behandlungsfalls|
|ENC_STOP|breast_cancer_source.db|encounters|Stop|DATETIME|||Ende des Behandlungsfalls|
|PATIENT|breast_cancer_source.db|encounters|Patient|VARCHAR|IX_F_ENCOUNTER_COSTS_PATIENT|FOREIGN KEY ([D_patients](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_patients%22))|Fremdschlüssel, referenziert den Patient / die Patientin (Pseudonym)|
|ENC_PAYER|breast_cancer_source.db|encounters|Payer|VARCHAR|IX_F_ENCOUNTER_COSTS_ENC_PAYER|FOREIGN KEY ([D_payers](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_payers%22))|Fremdschlüssel, referenziert die zahlende Versicherung des Patienten / der Patientin|
|ENC_BASE_COST|breast_cancer_source.db|encounters|Base_Encounter_Cost|FLOAT|||Grundkosten der Behandlung (ohne Einzelkosten für Medikation| Impfungen| Untersuchungen und andere Dienstleistungen)|
|ENC_TOTAL_CLAIM_COST|breast_cancer_source.db|encounters|Total_Claim_Cost|FLOAT|||Gesamtkosten des Behandlungsfalls, einschließlich aller Einzelposten|
|ENC_PAYER_COVERAGE|breast_cancer_source.db|encounters|Payer_Coverage|FLOAT|||von der Versicherung übernommene oder erstattete Kosten|
|ENC_REASON|breast_cancer_source.db|encounters|ReasonCode|INTEGER|IX_F_ENCOUNTER_COSTS_ENC_REASON|FOREIGN KEY ([D_snomedct](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_snomedct%22))|falls der Behandlungsfall aufgrund einer bestimmten Erkrankung erfolgte: [SNOMED-CT Code](https://browser.ihtsdotools.org/) der zugrundeliegenden Erkrankung (SCTID)|
|PRO_DATE|breast_cancer_source.db|procedures|Date|DATETIME|||Datum, an welchem die Prozedur erfolgte.|
|PRO_CODE|breast_cancer_source.db|procedures|Code|INTEGER|IX_F_ENCOUNTER_COSTS_PRO_CODE|FOREIGN KEY ([D_snomedct](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_snomedct%22))|[SNOMED-CT Code](https://browser.ihtsdotools.org/) für die erfolgte Prozedur (SCT ID)|
|PRO_BASE_COST|breast_cancer_source.db|procedures|Base_Cost|FLOAT|||Einzelkosten der erfolgten Prozedur|
|PRO_REASON|breast_cancer_source.db|procedures|ReasonCode|INTEGER|IX_F_ENCOUNTER_COSTS_PRO_REASON|FOREIGN KEY ([D_snomedct](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_snomedct%22))|[SNOMED-CT Code](https://browser.ihtsdotools.org/) der zugrundeliegenden Diagnose (SCTID)|
|MED_START|breast_cancer_source.db|medications|Start|DATETIME|||Datum und Zeit, an welchem die Medikation verschrieben wurde.|
|MED_STOP|breast_cancer_source.db|medications|Stop|DATETIME|||Datum und Zeit, an welchem die Verschreibung der Medikation endet| falls zutreffend.|
|MED_CODE|breast_cancer_source.db|medications|Code|INTEGER|IX_F_ENCOUNTER_COSTS_MED_CODE|FOREIGN KEY ([D_rxnorm](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_rxnorm%22))|[RxNorm Code](https://www.nlm.nih.gov/research/umls/rxnorm/index.html) der Medikation (RxNorm CUI)|
|MED_BASE_COST|breast_cancer_source.db|medications|Base_Cost|FLOAT|||Einzelkosten der Medikation (pro Ausgabe)|
|MED_DISPENSES|breast_cancer_source.db|medications|Dispenses|INTEGER|||Anzahl der Verabreichungen|
|MED_TOTAL_COST|breast_cancer_source.db|medications|TotalCost|FLOAT|||von der Versicherung übernommene oder erstattete Kosten|
|MED_PAYER_COVERAGE|breast_cancer_source.db|medications|Payer_Coverage|FLOAT|||Gesamtkosten der Medikation (alle Verabreichungen)|
|MED_PAYER|breast_cancer_source.db|medications|Payer|VARCHAR||FOREIGN KEY ([D_payers](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_payers%22))|Fremdschlüssel, referenziert die für die Medikation zahlende Versicherung des Patienten / der Patientin|
|MED_REASON|breast_cancer_source.db|medications|ReasonCode|INTEGER|IX_F_ENCOUNTER_COSTS_MED_REASON|FOREIGN KEY ([D_snomedct](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_snomedct%22))|[SNOMED-CT Code](https://browser.ihtsdotools.org/) der zugrundeliegenden Diagnose (SCTID)|
|CON_START|breast_cancer_source.db|conditions|Start|DATETIME|||Datum der Diagnosestellung|
|CON_STOP|breast_cancer_source.db|conditions|Stop|DATETIME|||Falls zutreffend: Datum| ab dem die Erkrankung nicht mehr vorliegt|
|CON_CODE|breast_cancer_source.db|conditions|Code|INTEGER|IX_F_ENCOUNTER_COSTS_CON_CODE|FOREIGN KEY ([D_snomedct](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_snomedct%22))|[SNOMED-CT Code](https://browser.ihtsdotools.org/) (SCTID) der Diagnose|
