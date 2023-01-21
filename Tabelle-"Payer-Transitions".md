# Payer Transitions

Die Tabelle "Payer Transitions" enthält Informationen über den Versicherungsstatus von Patient*innen aus der [Tabelle "Patients"](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22) haben. Allen Patient*innen ist, über einen Fremdschlüssel mit der [Tabelle "Payers"](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Payers%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) die Krankenversicherung zugeordnet, welche er über einen Zeitraum X hatte. Der Tabellenname, die Spaltennamen, Informationen über die Spalten, Primärschlüssel und Fremdschlüsselbeziehungen stammen aus der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary).

## SQL-CREATE TABLE-Statement

Für die Erstellung der Tabelle wurde folgendes SQL-CREATE TABLE-Statement im Skript [Setup_and_fill_Database.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Setup_and_fill_Database.ipynb) verwendet:

`""""""CREATE TABLE IF NOT EXISTS payer_transitions (
                                  PATIENT VARCHAR,
                                  START_YEAR DATE,
                                  END_YEAR DATE,
                                  PAYER VARCHAR,
                                  OWNERSHIP VARCHAR,
                                  FOREIGN KEY (PATIENT)
                                    REFERENCES patients (Id)
                                  FOREIGN KEY (PAYER)
                                    REFERENCES payers (Id)
                                  )`

## Spalten-, Datentypen-, Index- und Schlüsselinformationen

In der folgenden Tabelle finden Sie Informationen über die Spalten, Datentypen, Indices sowie Primär- und Fremdschlüsselinformationen. 

Tabelle **"Payer Transitions"**
| Spaltenname   | Datentyp      | Index        |  Schlüsselinformationen| 
| ------------- | ------------- | -------------| ------------- |
| Start_Year            | Date       | -------------| ------------- |
| End_Year           | Date  | -------------| ------------ |
| Patient     | Varchar | -------------| [FOREIGN KEY](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) |
| Payer     | Varchar  | -------------| [FOREIGN KEY](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Payers%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) |
| Ownership | Varchar  | -------------| ------------- |



## Abweichungen zur Synthea-Dokumentation
Es wurde, für die Spalten "Patient" und "Payer", bewusst der Datentyp von dem in der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary#patients) vorgegebenen Datentyp "UUID" in "varchar" [geändert]https://github.com/Fuenfgeld/DMA2023TeamA/wiki/_new#spalten--datentypen--index--und-schl%C3%BCsselinformationen. Diese Änderung kann damit begründet werden, dass es für dieses Projekt nicht vorgesehen ist neue Daten in "Patient" oder "Payer" einzufügen.

In der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary#patients) werden die Spalten "Ownership_Name", "Secondary_Payer" und "Member_ID" angegeben. In dem für dieses Projekt verwendeten, durch Synthea generierten [Breast-Cancer-Dataset](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Daten/Quelldaten) existiert die [csv-Datentabelle "payer_transitions.csv"](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Daten/Quelldaten/payer_transitions.csv) dessen Daten in die oben beschriebene Tabelle ["payer_transitions"](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Payer-Transitions%22/_edit#spalten--datentypen--index--und-schl%C3%BCsselinformationen) geladen werden sollen. In dieser [csv-Datentabelle "payer_transitions.csv"](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Daten/Quelldaten/payer_transitions.csv) existiert die Spalten "Ownership_Name", "Secondary_Payer" und "Member_ID" nicht, weswegen auf diese bei der Tabellenerstellung verzichtet wurde. 
