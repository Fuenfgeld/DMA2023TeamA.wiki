# Payer Transitions

Die Tabelle "Payer Transitions" enthält Informationen über den Versicherungsstatus von Patienten / Patientinnen aus der [Tabelle "Patients"](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22). Allen Patienten / Patientinnen ist über einen Fremdschlüssel mit der [Tabelle "Payers"](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Payers%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) die Krankenversicherung zugeordnet, bei welcher sie über einen definierten Zeitraum versichert waren. Der Tabellenname, die Spaltennamen, Informationen über die Spalten, Primärschlüssel und Fremdschlüsselbeziehungen stammen aus der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary).

## SQL-CREATE TABLE-Statement

Die Erstellung der Tabelle wurde mittels SQL-CREATE TABLE-Statement im Skript [Setup_and_fill_Database.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Setup_and_fill_Database.ipynb) ([Direktlink Google Colab](https://colab.research.google.com/drive/17IdUgHlXu3w-wavF39_HzXBNMvKY2slT)) bewerkstelligt. 

Einen Permalink zum Codeblock im Skript finden sie hier: [CREATE TABLE payer transitions](https://vscode.dev/github.com/Fuenfgeld/DMA2023TeamA/blob/07c773f5b91c44ab7043812e9f4337ac20bfe1d4/Code/Setup_and_fill_Database.ipynb#C15:L2-L12)

## Spalten-, Datentypen-, Index- und Schlüsselinformationen

In der folgenden Tabelle finden Sie Informationen über die Spalten, Datentypen, Indices, Primär- und Fremdschlüsselinformationen sowie eine kurze Beschreibung des Inhalts der Spalte. 

Tabelle **"Payer Transitions"**
| Spaltenname   | Datentyp      | Index        |  Schlüsselinformationen| Beschreibung
| ------------- | ------------- | -------------| ------------- | ------------- |
| Start_Year            | Date       | -------------| ------------- | Jahr (inklusive), in dem der Versicherungsschutz begann. 
| End_Year           | Date  | -------------| ------------ | Jahr (inklusive), in dem der Versicherungsschutz endete. 
| Patient     | Varchar | IX_PAYER_TRANSITIONS_PATIENT | [FOREIGN KEY](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) | Fremdschlüssel, referenziert den Patient / die Patientin in der Tabelle [patients](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) 
| Payer     | Varchar  | IX_PAYER_TRANSITIONS_PAYER | [FOREIGN KEY](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Payers%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) | Fremdschlüssel, referenziert die Versicherung des Patienten / der Patientin in der Tabelle [payers](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Payers%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen)
| Ownership | Varchar  | -------------| ------------- | Inhaber der Versicherungspolice. "Self" - Patient selbst, "Guardian" - wird durch Elternteil / Vormund verwaltet ("Familienversichert"), "Spouse" - wird durch Partner/in verwaltet


## Abweichungen zur Synthea-Dokumentation
Es wurde, für die Spalten `Patient` und `Payer`, bewusst der Datentyp von dem in der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary#payer_transitions) vorgegebenen Datentyp "UUID" in "varchar" geändert. Diese Änderung kann damit begründet werden, dass es für dieses Projekt nicht vorgesehen ist neue Daten in "Patient" oder "Payer" einzufügen.

In der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary#payer_transitions) werden die Spalten "Ownership_Name", "Secondary_Payer" und "Member_ID" angegeben. Diese fehlen in dem für dieses Projekt verwendeten, durch Synthea generierten [Breast-Cancer-Dataset](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Daten/Quelldaten) in der [csv-Datentabelle "payer_transitions.csv"](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Daten/Quelldaten/payer_transitions.csv), weswegen auf diese bei der Tabellenerstellung verzichtet wurde. 
