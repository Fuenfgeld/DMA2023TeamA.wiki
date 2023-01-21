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
| Spaltenname   | Datentyp      | Index        |  Schlüsselinformationen| 
| ------------- | ------------- | -------------| ------------- |
| Id            | VARCHAR       | -------------| PRIMARY KEY   |
| BirthDate     | Content Cell  | -------------| ------------- |
| DeathDate     | Content Cell  | -------------| ------------- |
| SSN           | Content Cell  | -------------| ------------- |
| Drivers | Content Cell  | -------------| ------------- |
| Passport  | Content Cell  | -------------| ------------- |
| Prefix  | Content Cell  | -------------| ------------- |
| First  | Content Cell  | -------------| ------------- |
| Last  | Content Cell  | -------------| ------------- |
| Suffix  | Content Cell  | -------------| ------------- |
| Maiden  | Content Cell  | -------------| ------------- |
| Martial  | Content Cell  | -------------| ------------- |
| Race  | Content Cell  | -------------| ------------- |
| ------------- | ------------- | -------------| ------------- |
| ------------- | ------------- | -------------| ------------- |
| ------------- | ------------- | -------------| ------------- |
| ------------- | ------------- | -------------| ------------- |
| ------------- | ------------- | -------------| ------------- |
| ------------- | ------------- | -------------| ------------- |
| Ethnicity  | Content Cell  |
