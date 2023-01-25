# medications

Die Tabelle "medications" enthält Informationen über die Patienten. Der Tabellenname, die Spaltennamen, Informationen über die Spalten, Primärschlüssel und Fremdschlüsselbeziehungen stammen aus der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary).

## SQL-CREATE TABLE-Statement

Die Erstellung der Tabelle wurde mittels SQL-CREATE TABLE-Statement im Skript [Setup_and_fill_Database.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Setup_and_fill_Database.ipynb) bewerkstelligt.  Einen Permalink zum Codeblock im Skript in der GoogleDrive Ablage des Projekts finden sie hier: [CREATE TABLE medications](https://colab.research.google.com/drive/1wVuOwvYmoFLNhWFey-3isp9MP6cUChf_#scrollTo=q5Z5ZnpZbmkQ&line=1&uniqifier=1)

## Spalten-, Datentypen-, Index- und Schlüsselinformationen

In der folgenden Tabelle finden Sie Informationen über die Spalten, Datentypen, Indices, Primär- und Fremdschlüsselinformationen sowie eine kurze Beschreibung des Inhalts der Spalte. 

Tabelle **"medications"**
| Spaltenname   | Datentyp      | Index        |  Schlüsselinformationen| Beschreibung |
| ------------- | ------------- | -------------| ------------- |------------- |
| START | Datetime | - | - | Datum und Zeit, an welchem die Medikation verschrieben wurde. |
| STOP | Datetime | - | - | Datum und Zeit, an welchem die Verschreibung der Medikation endet, falls zutreffend. |
| PATIENT | Varchar | -| [FOREIGN KEY](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) | Fremdschlüssel, referenziert den Patient / die Patientin in der Tabelle [patients](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22) |
| PAYER | Varchar | -| [FOREIGN KEY](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22payers%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) | Fremdschlüssel, referenziert die zahlende Versicherung in der Tabelle [payers](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Payers%22) |
| ENCOUNTER | Varchar | -| [FOREIGN KEY](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Encounters%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) | Fremdschlüssel, referenziert den Behandlungsfall in der Tabelle [encounters](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Encounters%22) |
| CODE | Integer  | -| - | [RxNorm Code](https://www.nlm.nih.gov/research/umls/rxnorm/index.html) der Medikation (RxNorm CUI) |
| DESCRIPTION | Varchar | - | - | textuelle Bezeichnung der Medikation (RxNorm Name) |
| BASE_COST | Float | -| - | Einzelkosten der Medikation (pro Ausgabe) |
| PAYER_COVERAGE | Float | -| - | von der Versicherung übernommene oder erstattete Kosten |
| DISPENSES | Integer | - | - | Anzahl der Ausgaben der Verschreibung |
| TOTALCOST | Float | - | - | Gesamtkosten der Medikation (alle Ausgaben) |
| REASONCODE  | Varchar | - | - | [SNOMED CT Code](https://browser.ihtsdotools.org/) der zugrundeliegenden Diagnose (SCTID) |
| REASONDESCRIPTION  | Varchar | - | - | textuelle Beschreibung der zugrundeliegenden Diagnose (SNOMED CT Term) |

## Abweichungen zur Synthea-Dokumentation
Es wurde, für die Spalten "Patient", "Payer" und "Encounter", bewusst der Datentyp von dem in der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary#patients) vorgegebenen Datentyp "UUID" in "varchar" [geändert]https://github.com/Fuenfgeld/DMA2023TeamA/wiki/_new#spalten--datentypen--index--und-schl%C3%BCsselinformationen. Diese Änderung kann damit begründet werden, dass es für dieses Projekt nicht vorgesehen ist neue Daten in "Patient" oder "Encounter" einzufügen.