# Payers

Die Tabelle "Payers" enthält organisationsbezogene Informationen über die Krankenversicherungen. Der Tabellenname, die Spaltennamen, Informationen über die Spalten, Primärschlüssel und Fremdschlüsselbeziehungen stammen aus der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary).

## SQL-CREATE TABLE-Statement

Die Erstellung der Tabelle wurde mittels SQL-CREATE TABLE-Statement im Skript [Setup_and_fill_Database.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Setup_and_fill_Database.ipynb) bewerkstelligt. 

Einen Permalink zum Codeblock im Skript finden sie hier: [CREATE TABLE payers](https://vscode.dev/github.com/Fuenfgeld/DMA2023TeamA/blob/298f5d5bdd9259be2d34f7fda05550f82b31f15a/Code/Setup_and_fill_Database.ipynb#C12:L1)

## Spalten-, Datentypen-, Index- und Schlüsselinformationen

In der folgenden Tabelle finden Sie Informationen über die Spalten, Datentypen, Indices, Primär- und Fremdschlüsselinformationen sowie eine kurze Beschreibung des Inhalts der Spalte. 

Tabelle **"Payers"**
| Spaltenname   | Datentyp      | Index        |  Schlüsselinformationen| Beschreibung|
| ------------- | ------------- | -------------| ------------- |------------- |
| Id            | Varchar       | -------------| PRIMARY KEY   | Einzigartiger Bezeichner der Versicherung
| Name     | Varchar | -------------| ------------- | Name der Versicherung
| Address     | Varchar  | -------------| ------------- | Adresse des Sitzes der Versicherung (ohne Kommata oder Zeilenumbrüche)
| City           | Varchar  | -------------| ------------- | Stadt, in welcher die Versicherung ihren Sitz hat.
| State_Headquartered | Varchar  | -------------| ------------- | Bundesstaat (z.B. TX für Texas)
| Zip  | Varchar  | -------------| ------------- | ZIP Code
| Phone  | Varchar  | -------------| ------------- | Telefonnummer
| Amount_Covered  | Float  | -------------| ------------- | Betrag, welcher an medizinische Einrichtungen gezahlt wurde
| Amount_Uncovered  | Float | -------------| ------------- | Betrag, welcher nicht an medizinische Einrichtungen gezahlt wurde, sondern von Patienten selber getragen wurde
| Revenue  | Integer | -------------| ------------- | Einnahmen der Versicherung
| Covered_Encounters  | Varchar  | -------------| ------------- | Anzahl der Behandlungsfälle, für welche  die Versicherung aufgekommen ist
| Uncovered_Encounters  | Integer  | -------------| ------------- |Anzahl der Behandlungsfälle, für welche die Versicherung nicht aufgekommen ist
| Covered_Medications  | Integer  | -------------| ------------- | Anzahl der Medikationen, für welche die Versicherung aufgekommen ist
| Uncovered_Medications  | Integer | -------------| ------------- |Anzahl der Medikationen, für welche die Versicherung nicht aufgekommen ist
| Covered_Procedures | Integer | -------------| ------------- | Anzahl der Prozeduren, für welche die Versicherung aufgekommen ist
| Uncovered_Procedures | Integer| -------------| ------------- |Anzahl der Prozeduren, für welche die Versicherung nicht aufgekommen ist
| Covered_Immunizations | Integer | -------------| ------------- | Anzahl der Impfungen, für welche die Versicherung aufgekommen ist
| Uncovered_Immunizations | Integer | -------------| ------------- |Anzahl der Impfungen, für welche die Versicherung nicht aufgekommen ist
| Unique_Customers | Integer | -------------| ------------- | Anzahl an individuellen Versicherungsnehmern einer Versicherung
| QOLS_Avg | Float | -------------| ------------- | Durchschnittlicher [Quality-Of-Life-Score](https://hqlo.biomedcentral.com/articles/10.1186/1477-7525-1-60) aller Patienten einer Versicherung
| Member_Months | Integer | -------------| ------------- | Gesamtanzahl der Monate, in welchen Patienten Versicherungsnehmer waren


## Abweichungen zur Synthea-Dokumentation

Es wurde, für die Spalte "Id", bewusst der Datentyp von dem in der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary#patients) vorgegebenen Datentyp "UUID" in "varchar" geändert. Diese Änderung kann damit begründet werden, dass es für dieses Projekt nicht vorgesehen ist, neue Krankenversicherungs-Daten zu der Tabelle hinzuzufügen. Somit spielt der Datentyp hier keine Rolle. 