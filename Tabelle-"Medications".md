# Medications

Die Tabelle "Medications" enthält Informationen über die Patienten. Der Tabellenname, die Spaltennamen, Informationen über die Spalten, Primärschlüssel und Fremdschlüsselbeziehungen stammen aus der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary).

## SQL-CREATE TABLE-Statement

Die Erstellung der Tabelle wurde mittels SQL-CREATE TABLE-Statement im Skript [Setup_and_fill_Database.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Setup_and_fill_Database.ipynb) ([Direktlink Google Colab](https://colab.research.google.com/drive/17IdUgHlXu3w-wavF39_HzXBNMvKY2slT)) bewerkstelligt.

Einen Permalink zum Codeblock im Skript finden sie hier: [CREATE TABLE medications](https://vscode.dev/github.com/Fuenfgeld/DMA2023TeamA/blob/07c773f5b91c44ab7043812e9f4337ac20bfe1d4/Code/Setup_and_fill_Database.ipynb#C20:L2-L22)

## Spalten-, Datentypen-, Index- und Schlüsselinformationen

In der folgenden Tabelle finden Sie Informationen über die Spalten, Datentypen, Indices, Primär- und Fremdschlüsselinformationen sowie eine kurze Beschreibung des Inhalts der Spalte. 

Tabelle **"medications"**
| Spaltenname   | Datentyp      | Index        |  Schlüsselinformationen| Beschreibung |
| ------------- | ------------- | -------------| ------------- |------------- |
| Start | Datetime | - | - | Datum und Zeit, an welchem die Medikation verschrieben wurde. |
| Stop | Datetime | - | - | Datum und Zeit, an welchem die Verschreibung der Medikation endet, falls zutreffend. |
| Patient | Varchar | IX_MEDICATIONS_PATIENT | [FOREIGN KEY](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) | Fremdschlüssel, referenziert den Patient / die Patientin in der Tabelle [patients](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22) |
| Payer | Varchar | IX_MEDICATIONS_PAYER | [FOREIGN KEY](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22payers%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) | Fremdschlüssel, referenziert die zahlende Versicherung in der Tabelle [payers](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Payers%22) |
| Encounter | Varchar | IX_MEDICATIONS_ENCOUNTER | [FOREIGN KEY](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Encounters%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) | Fremdschlüssel, referenziert den Behandlungsfall in der Tabelle [encounters](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Encounters%22) |
| Code | Integer  | IX_MEDICATIONS_CODE | - | [RxNorm Code](https://www.nlm.nih.gov/research/umls/rxnorm/index.html) der Medikation (RxNorm CUI) |
| Description | Varchar | - | - | textuelle Bezeichnung der Medikation (RxNorm Name) |
| Base_Cost | Float | -| - | Einzelkosten der Medikation (pro Ausgabe) |
| Payer_Coverage | Float | -| - | von der Versicherung übernommene oder erstattete Kosten |
| Dispenses | Integer | - | - | Anzahl der Verabreichungen |
| TotalCost | Float | - | - | Gesamtkosten der Medikation (alle Verabreichungen) |
| ReasonCode  | Integer | - | - | [SNOMED CT Code](https://browser.ihtsdotools.org/) der zugrundeliegenden Diagnose (SCTID) |
| ReasonDescription  | Varchar | IX_MEDICATIONS_REASONCODE | - | textuelle Beschreibung der zugrundeliegenden Diagnose (SNOMED CT Term) |

## Abweichungen zur Synthea-Dokumentation
Es wurde, für die Spalten `Patient`, `Payer` und `Encounter`, bewusst der Datentyp von dem in der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary#medications) vorgegebenen Datentyp "UUID" in "varchar" geändert. Diese Änderung kann damit begründet werden, dass es für dieses Projekt nicht vorgesehen ist neue Daten in diese Spalten einzufügen. 

Abweichend von der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary#meidcations) werden die Spalten `Code` (RXNorm Code) und `ReasonCode` (SNOMED CT Code) als Integer statt als String gespeichert. 