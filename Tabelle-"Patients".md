# Patients

Die Tabelle "Patients" enthält Informationen über die Patienten. Der Tabellenname, die Spaltennamen, Informationen über die Spalten, Primärschlüssel und Fremdschlüsselbeziehungen stammen aus der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary).

## SQL-CREATE TABLE-Statement

Die Erstellung der Tabelle wurde mittels SQL-CREATE TABLE-Statement im Skript [Setup_and_fill_Database.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Setup_and_fill_Database.ipynb) bewerkstelligt. 

Einen Permalink zum Codeblock im Skript finden sie hier: [CREATE TABLE patients](https://vscode.dev/github.com/Fuenfgeld/DMA2023TeamA/blob/298f5d5bdd9259be2d34f7fda05550f82b31f15a/Code/Setup_and_fill_Database.ipynb#C10:L2)


## Spalten-, Datentypen-, Index- und Schlüsselinformationen

In der folgenden Tabelle finden Sie Informationen über die Spalten, Datentypen, Indices, Primär- und Fremdschlüsselinformationen sowie eine kurze Beschreibung des Inhalts der Spalte. 

Tabelle **"Patients"**
| Spaltenname   | Datentyp      | Index        |  Schlüsselinformationen| Beschreibung
| ------------- | ------------- | -------------| ------------- |------------- |
| Id            | Varchar       | -------------| PRIMARY KEY   | Eindeutiger Bezeichner des Patienten / der Patientin
| BirthDate     | Date  | -------------| ------------- | Geburtsdatum (YYYY-MM-DD) des Patienten / der Patientin
| DeathDate     | Date  | -------------| ------------- | Todesdatum (YYYY-MM-DD) des Patienten / der Patientin
| SSN           | Varchar  | -------------| ------------- | Sozialversicherungsnummer des Patienten / der Patientin
| Drivers | Varchar  | -------------| ------------- | Führerschein-Identifikationsnummer des Patienten / der Patientin
| Passport  | Varchar  | -------------| ------------- | Passnummer des Patienten / der Patientin
| Prefix  | Varchar  | -------------| ------------- | Namens-Präfix, z.B. Mr., Mrs., Dr., etc.
| First  | Varchar  | -------------| ------------- | Vorname des Patienten / der Patientin
| Last  | Varchar | -------------| ------------- | Nachname des Patienten / der Patientin
| Suffix  | Varchar  | -------------| ------------- | Namens-Suffixe, z.B. PhD, MD, JD, etc. des Patienten / der Patientin
| Maiden  | Varchar  | -------------| ------------- | Geburtsname des Patienten / der Patientin
| Martial  | Char(1)  | -------------| ------------- | Beziehungsstatus des Patienten / der Patientin. M = Verheiratet <br> S = Single, D = Geschieden, W = Verwitwet
| Race  | Varchar  | -------------| ------------- | Rasse des Patienten / der Patientin
| Ethnicity  | Varchar | -------------| ------------- | Ethnischer Hintergrund des Patienten / der Patientin
| Gender | Char(1) | -------------| ------------- | Geschlecht des Patienten / der Patientin - M = Männlich, F = Weiblich
| BirthPlace | Varchar| -------------| ------------- | Geburtsort des Patienten / der Patientin
| Address | Varchar | -------------| ------------- | Straße, ohne Kommata und Zeilenumbrüche
| City | Varchar | -------------| ------------- | Stadt
| State | Varchar | -------------| ------------- | Staat 
| County | Varchar | -------------| ------------- | Bezirk 
| Zip | Varchar | -------------| ------------- | Postleitzahl
| Lat | Float | -------------| ------------- | Geographische Höhe des Wohnortes des Patienten / der Patientin
| Lon | Float | -------------| ------------- | Längengrad des Wohnortes des Patienten / der Patientin
| Healthcare_Expenses | Float | -------------| ------------- | Gesamtkosten (über die gesamte Lebensdauer des Patienten / der Patientin hinweg) <br> der medizinische Versorgung
| Healthcare_Coverage | Float | -------------| ------------- | Gesamtkosten (über die gesamte Lebensdauer des Patienten / der Patientin hinweg) <br> der medizinische Versorgung, für welche eine Krankenkasse aufgekommen ist 

## Abweichungen zur Synthea-Dokumentation

In der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary#patients) wird eine Spalte "income" angegeben. In dem für dieses Projekt verwendeten, durch Synthea generierten [Breast-Cancer-Dataset](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Daten/Quelldaten) existiert die [csv-Datentabelle "Patients"](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Daten/Quelldaten/payers.csv) dessen Daten in die oben beschriebene Tabelle ["Patients"](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22/_edit#spalten--datentypen--index--und-schl%C3%BCsselinformationen) geladen werden sollen. In dieser [csv-Datentabelle "Patients"](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Daten/Quelldaten/payers.csv) existiert keine Spalte "income", weswegen auf diese bei der Tabellenerstellung verzichtet wurde. 

Des Weiteren wurde, für die Spalte "Id", bewusst der Datentyp von dem in der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary#patients) vorgegebenen Datentyp "UUID" in "varchar" [geändert](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22/_edit#spalten--datentypen--index--und-schl%C3%BCsselinformationen). Diese Änderung kann damit begründet werden, dass es für dieses Projekt nicht vorgesehen ist, neue Patientendaten zu der Tabelle hinzuzufügen. Somit spielt der Datentyp hier keine Rolle. 