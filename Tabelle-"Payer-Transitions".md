# Payer Transitions

Die Tabelle "Payer Transitions" enthält Informationen über den Versicherungsstatus von Patient*innen aus der [Tabelle "Patients"](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22) haben. Allen Patient*innen ist, über einen Fremdschlüssel mit der [Tabelle "Payers"](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Payers%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) die Krankenversicherung zugeordnet, welche er über einen Zeitraum X hatte. Der Tabellenname, die Spaltennamen, Informationen über die Spalten, Primärschlüssel und Fremdschlüsselbeziehungen stammen aus der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary).

## SQL-CREATE TABLE-Statement

Die Erstellung der Tabelle wurde mittels SQL-CREATE TABLE-Statement im Skript [Setup_and_fill_Database.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Setup_and_fill_Database.ipynb) bewerkstelligt. 

Einen Permalink zum Codeblock im Skript finden sie hier: [CREATE TABLE payer transitions](https://vscode.dev/github.com/Fuenfgeld/DMA2023TeamA/blob/298f5d5bdd9259be2d34f7fda05550f82b31f15a/Code/Setup_and_fill_Database.ipynb#C11:L2)

## Spalten-, Datentypen-, Index- und Schlüsselinformationen

In der folgenden Tabelle finden Sie Informationen über die Spalten, Datentypen, Indices, Primär- und Fremdschlüsselinformationen sowie eine kurze Beschreibung des Inhalts der Spalte. 

Tabelle **"Payer Transitions"**
| Spaltenname   | Datentyp      | Index        |  Schlüsselinformationen| Beschreibung
| ------------- | ------------- | -------------| ------------- | ------------- |
| Start_Year            | Date       | -------------| ------------- | Jahr (inklusive), ab welchem der Patient bei der Krankenkasse <br> krankenversichert ist. 
| End_Year           | Date  | -------------| ------------ | Jahr (inklusive), ab welchem ein Patient nicht mehr bei <br> einer Krankenkasse krankenversichert ist. 
| Patient     | Varchar | -------------| [FOREIGN KEY](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) | Fremdschlüssel, referenziert [den Patient / die Patientin](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) 
| Payer     | Varchar  | -------------| [FOREIGN KEY](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Payers%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) | Einzigartiger Bezeichner der [Krankenkasse](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Payers%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen)<br> des Patienten / der Patientin
| Ownership | Varchar  | -------------| ------------- | Inhaber der Versicherungspolice. "Self" - Patient selbst <br> ist Inhaber, "Guardian" - Wird durch Elternteil / Vormund verwaltet<br> ("Familienversichert"), "Spouse" - Partner/in verwaltet



## Abweichungen zur Synthea-Dokumentation
Es wurde, für die Spalten "Patient" und "Payer", bewusst der Datentyp von dem in der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary#patients) vorgegebenen Datentyp "UUID" in "varchar" [geändert]https://github.com/Fuenfgeld/DMA2023TeamA/wiki/_new#spalten--datentypen--index--und-schl%C3%BCsselinformationen. Diese Änderung kann damit begründet werden, dass es für dieses Projekt nicht vorgesehen ist neue Daten in "Patient" oder "Payer" einzufügen.

In der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary#patients) werden die Spalten "Ownership_Name", "Secondary_Payer" und "Member_ID" angegeben. In dem für dieses Projekt verwendeten, durch Synthea generierten [Breast-Cancer-Dataset](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Daten/Quelldaten) existiert die [csv-Datentabelle "payer_transitions.csv"](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Daten/Quelldaten/payer_transitions.csv) dessen Daten in die oben beschriebene Tabelle ["payer_transitions"](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Payer-Transitions%22/_edit#spalten--datentypen--index--und-schl%C3%BCsselinformationen) geladen werden sollen. In dieser [csv-Datentabelle "payer_transitions.csv"](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Daten/Quelldaten/payer_transitions.csv) existiert die Spalten "Ownership_Name", "Secondary_Payer" und "Member_ID" nicht, weswegen auf diese bei der Tabellenerstellung verzichtet wurde. 
