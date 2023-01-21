# Patients

Die Tabelle "Payers" enthält Informationen über die Krankenversicherer. Der Tabellenname, die Spaltennamen, Informationen über die Spalten, Primärschlüssel und Fremdschlüsselbeziehungen stammen aus der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary).

## SQL-CREATE TABLE-Statement

Für die Erstellung der Tabelle wurde folgendes SQL-CREATE TABLE-Statement im Skript [Setup_and_fill_Database.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Setup_and_fill_Database.ipynb) verwendet:

`sql_table["payers"] = """CREATE TABLE IF NOT EXISTS payers (
                      Id VARCHAR PRIMARY KEY,
                      NAME VARCHAR,
                      ADDRESS VARCHAR,
                      CITY VARCHAR,
                      STATE_HEADQUATERED VARCHAR,
                      ZIP VARCHAR,
                      PHONE VARCHAR,
                      AMOUNT_COVERED FLOAT,
                      ANOUNT_UNCOVERED FLOAT,
                      REVENUE INTEGER,
                      COVERED_ENCOUNTERS INTEGER,
                      UNCOVERED_ENCOUNTERS INTEGER,
                      COVERED_MEDICATIONS INTEGER,
                      UNCOVERED_MEDIACTIONS INTEGER,
                      COVERED_PROCEDURES INTEGER,
                      UNCOVERED_PROCEDURES INTEGER,
                      COVERED_IMMUNIZATIONS INTEGER,
                      UNCOVERED_IMMUNIZATIONS INTEGER,
                      UNIQUE_CUSTOMERS INTEGER,
                      QOLS_AVG FLOAT,
                      MEMBER_MONTHS INTEGER
                      );"""`

## Spalten-, Datentypen-, Index- und Schlüsselinformationen

In der folgenden Tabelle finden Sie Informationen über die Spalten, Datentypen, Indices sowie Primär- und Fremdschlüsselinformationen. 

Tabelle **"Patients"**
| Spaltenname   | Datentyp      | Index        |  Schlüsselinformationen| 
| ------------- | ------------- | -------------| ------------- |
| Id            | Varchar       | -------------| PRIMARY KEY   |
| Name     | Varchar | -------------| ------------- |
| Address     | Varchar  | -------------| ------------- |
| City           | Varchar  | -------------| ------------- |
| State_Headquatered | Varchar  | -------------| ------------- |
| Zip  | Varchar  | -------------| ------------- |
| Phone  | Varchar  | -------------| ------------- |
| Amount_Covered  | Float  | -------------| ------------- |
| Amount_Uncovered  | Float | -------------| ------------- |
| Revenue  | Integer | -------------| ------------- |
| Covered_Encounters  | Varchar  | -------------| ------------- |
| Uncovered_Encounters  | Integer  | -------------| ------------- |
| Covered_Medications  | Integer  | -------------| ------------- |
| Uncovered_Medications  | Integer | -------------| ------------- |
| Covered_Procedures | Integer | -------------| ------------- |
| Uncovered_Procedures | Integer| -------------| ------------- |
| Covered_Immunizations | Integer | -------------| ------------- |
| Uncovered_Immunizations | Integer | -------------| ------------- |
| Unique_Customers | Integer | -------------| ------------- |
| QOLS_Avg | Float | -------------| ------------- |
| Member_Months | Integer | -------------| ------------- |


## Abweichungen zur Synthea-Dokumentation

Es Weiteren wurde, für die Spalte "Id", bewusst der Datentyp von dem in der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary#patients) vorgegebenen Datentyp "UUID" in "varchar" [geändert]https://github.com/Fuenfgeld/DMA2023TeamA/wiki/_new#spalten--datentypen--index--und-schl%C3%BCsselinformationen. Diese Änderung kann damit begründet werden, dass es für dieses Projekt nicht vorgesehen ist, neue Krankenversicherungs-Daten zu der Tabelle hinzuzufügen. Somit spielt der Datentyp hier keine Rolle. 