# Patients

Die Tabelle "Patients" enthält Informationen über die Patienten. Der Tabellenname, die Spaltennamen, Informationen über die Spalten, Primärschlüssel und Fremdschlüsselbeziehungen stammen aus der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary).

## SQL-CREATE TABLE-Statement

Für die Erstellung der Tabelle wurde folgendes SQL-CREATE TABLE-Statement im Skript [Setup_and_fill_Database.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Setup_and_fill_Database.ipynb) verwendet:

`CREATE TABLE IF NOT EXISTS patients (
                           Id VARCHAR PRIMARY KEY,
                           BIRTHDATE DATE,
                           DEATHDATE DATE,
                           SSN VARCHAR,
                           DRIVERS VARCHAR,
                           PASSPORT VARCHAR,
                           PREFIX VARCHAR,
                           FIRST VARCHAR,
                           LAST VARCHAR,
                           SUFFIX VARCHAR,
                           MAIDEN VARCHAR,
                           MARITAL CHAR(1),
                           RACE VARCHAR,
                           ETHNICITY VARCHAR,
                           GENDER CHAR(1),
                           BIRTHPLACE VARCHAR,
                           ADDRESS VARCHAR,
                           CITY VARCHAR,
                           STATE VARCHAR,
                           COUNTRY VARCHAR,
                           ZIP VARCHAR,
                           LAT FLOAT,
                           LON FLOAT,
                           HEALTHCARE_EXPENSES FLOAT,
                           HEALTHCARE_COVERAGE FLOAT)`

## Spalten-, Datentypen-, Index- und Schlüsselinformationen

In der Folgenden Tabelle finden Sie Informationen über die Spalten, Datentypen, Indices sowie Primär- und Fremdschlüsselinformationen. 

Tabelle **"Patients"**
| Spaltenname   | Datentyp      | Index        |  Schlüsselinformationen| 
| ------------- | ------------- | -------------| ------------- |
| Id            | Varchar       | -------------| PRIMARY KEY   |
| BirthDate     | Date  | -------------| ------------- |
| DeathDate     | Date  | -------------| ------------- |
| SSN           | Varchar  | -------------| ------------- |
| Drivers | Varchar  | -------------| ------------- |
| Passport  | Varchar  | -------------| ------------- |
| Prefix  | Varchar  | -------------| ------------- |
| First  | Varchar  | -------------| ------------- |
| Last  | Varchar | -------------| ------------- |
| Suffix  | Varchar  | -------------| ------------- |
| Maiden  | Varchar  | -------------| ------------- |
| Martial  | Char(1)  | -------------| ------------- |
| Race  | Varchar  | -------------| ------------- |
| Ethnicity  | Varchar | -------------| ------------- |
| Gender | Char(1) | -------------| ------------- |
| BirthPlace | Varchar| -------------| ------------- |
| Address | Varchar | -------------| ------------- |
| City | Varchar | -------------| ------------- |
| State | Varchar | -------------| ------------- |
| County | Varchar | -------------| ------------- |
| Zip | Varchar | -------------| ------------- |
| Lat | Float | -------------| ------------- |
| Lon | Float | -------------| ------------- |
| Healthcare_Expenses | Float | -------------| ------------- |
| Healthcare_Coverage | Float | -------------| ------------- |

## Abweichungen zur Synthea-Dokumentation

In der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary#patients) wird eine Spalte "income" angegeben. In dem für dieses Projekt verwendeten, durch Synthea generierten [Breast-Cancer-Dataset](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Daten/Quelldaten) existiert die [csv-Datentabelle "Patients"](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Daten/Quelldaten/payers.csv) dessen Daten in die oben beschriebene Tabelle ["Patients"](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22/_edit#spalten--datentypen--index--und-schl%C3%BCsselinformationen) geladen werden sollen. In dieser [csv-Datentabelle "Patients"](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Daten/Quelldaten/payers.csv) existiert keine Spalte "income", weswegen auf diese bei der Tabellenerstellung verzichtet wurde. 

Des Weiteren wurde, für die Spalte "Id", bewusst der Datentyp von dem in der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary#patients) vorgegebenen Datentyp "UUID" in "varchar" [geändert](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22/_edit#spalten--datentypen--index--und-schl%C3%BCsselinformationen). Diese Änderung kann damit begründet werden, dass es für dieses Projekt nicht vorgesehen ist, neue Patientendaten zu der Tabelle hinzuzufügen. Somit spielt der Datentyp hier keine Rolle. 