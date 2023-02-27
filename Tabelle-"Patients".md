# Patients

Die Tabelle "Patients" enthält Informationen über die Patienten (Stammdaten). Der Tabellenname, die Spaltennamen, Informationen über die Spalten, Primärschlüssel und Fremdschlüsselbeziehungen stammen aus der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary).

## SQL-CREATE TABLE-Statement

Die Erstellung der Tabelle wurde mittels SQL-CREATE TABLE-Statement im Skript [Setup_and_fill_Database.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Setup_and_fill_Database.ipynb) ([Direktlink Google Colab](https://colab.research.google.com/drive/17IdUgHlXu3w-wavF39_HzXBNMvKY2slT)) bewerkstelligt. 

Einen Permalink zum Codeblock im Skript finden sie hier: [CREATE TABLE patients](https://vscode.dev/github.com/Fuenfgeld/DMA2023TeamA/blob/07c773f5b91c44ab7043812e9f4337ac20bfe1d4/Code/Setup_and_fill_Database.ipynb#C14:L2-L27)


## Spalten-, Datentypen-, Index- und Schlüsselinformationen

In der folgenden Tabelle finden Sie Informationen über die Spalten, Datentypen, Indices, Primär- und Fremdschlüsselinformationen sowie eine kurze Beschreibung des Inhalts der Spalte. 

Tabelle **"patients"**
| Spaltenname   | Datentyp      | Index        |  Schlüsselinformationen| Beschreibung
| ------------- | ------------- | -------------| ------------- |------------- |
| Id            | Varchar       | IX_PATIENTS_Id | PRIMARY KEY   | Eindeutiger Bezeichner des Patienten / der Patientin
| BirthDate     | Date  | IX_PATIENTS_BIRTHDATE | ------------- | Geburtsdatum (YYYY-MM-DD) des Patienten / der Patientin
| DeathDate     | Date  | -------------| ------------- | Todesdatum (YYYY-MM-DD) des Patienten / der Patientin
| SSN           | Varchar  | -------------| ------------- | Sozialversicherungsnummer des Patienten / der Patientin
| Drivers | Varchar  | -------------| ------------- | Führerscheinnummer des Patienten / der Patientin
| Passport  | Varchar  | -------------| ------------- | Passnummer des Patienten / der Patientin
| Prefix  | Varchar  | -------------| ------------- | Namens-Präfix, z.B. Mr., Mrs., Dr., etc.
| First  | Varchar  | -------------| ------------- | Vorname des Patienten / der Patientin
| Last  | Varchar | -------------| ------------- | Nachname des Patienten / der Patientin
| Suffix  | Varchar  | -------------| ------------- | Namens-Suffixe, z.B. PhD, MD, JD, etc. des Patienten / der Patientin
| Maiden  | Varchar  | -------------| ------------- | Geburtsname des Patienten / der Patientin
| Marital  | Char(1)  | -------------| ------------- | Familienstand des Patienten / der Patientin. M = Verheiratet, S = Single, D = Geschieden, W = Verwitwet
| Race  | Varchar  | -------------| ------------- | Rasse des Patienten / der Patientin - white, asian, black, native, other
| Ethnicity  | Varchar | -------------| ------------- | Ethnischer Hintergrund des Patienten / der Patientin - nonhispanic, hispanic
| Gender | Char(1) | -------------| ------------- | Geschlecht des Patienten / der Patientin - M = Männlich, F = Weiblich
| BirthPlace | Varchar| -------------| ------------- | Geburtsort des Patienten / der Patientin
| Address | Varchar | -------------| ------------- | Adresse des Patienten / der Patientin (ohne Kommata und Zeilenumbrüche)
| City | Varchar | -------------| ------------- | Wohnort des Patienten / der Patientin 
| State | Varchar | -------------| ------------- | Bundesstaat des Patienten / der Patientin 
| County | Varchar | -------------| ------------- | County des Patienten / der Patientin  
| Zip | Varchar | -------------| ------------- | US Zip Code (~PLZ) des Patienten / der Patientin 
| Lat | Float | -------------| ------------- | Breitengrad des Wohnortes des Patienten / der Patientin
| Lon | Float | -------------| ------------- | Längengrad des Wohnortes des Patienten / der Patientin
| Healthcare_Expenses | Float | -------------| ------------- | Gesamtkosten der medizinischen Versorgung (über die gesamte Lebensdauer des Patienten / der Patientin hinweg)
| Healthcare_Coverage | Float | -------------| ------------- | Gesamtkosten der medizinischen Versorgung (über die gesamte Lebensdauer des Patienten / der Patientin hinweg), die von einer Versicherung übernommen wurden

## Abweichungen zur Synthea-Dokumentation

In der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary#patients) wird eine Spalte "income" angegeben. In dem für dieses Projekt verwendeten, durch Synthea generierten [Breast-Cancer-Dataset](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Daten/Quelldaten) existiert in der entsprechenden [csv-Datentabelle "Patients"](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Daten/Quelldaten/patients.csv) diese Spalten nicht,  weswegen auf diese bei der Tabellenerstellung verzichtet wurde. 

Des Weiteren wurde, für die Spalte `Id`, bewusst der Datentyp von dem in der [Synthea Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary#patients) vorgegebenen Datentyp "UUID" in "varchar" geändert. Diese Änderung kann damit begründet werden, dass es für dieses Projekt nicht vorgesehen ist, neue Patientendaten zu der Tabelle hinzuzufügen. Somit spielt der Datentyp hier keine Rolle. 