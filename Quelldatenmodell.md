# Quelldatenmodell

Die im Projekt verwendeten synthetischen [Quelldaten](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Daten/Quelldaten) aus dem bereitgestellten "Breast Cancer" Datensatz wurden mit [Synthea](https://github.com/synthetichealth/synthea) generiert. Diese werden in Form von CSV-Dateien bereitgestellt. 

Für jeden fiktiven Patienten (`patients`) gibt es ein oder mehrere Fälle (`encounters`); innerhalb eines Falls gibt es verschiedene weitere Ressourcen, z.B. Diagnosen, Prozeduren oder Medikationen. Patienten und Fälle haben dabei jeweils eine eindeutige Id, über die andere Ressourcen (z.B. Diagnosen, Prozeduren, Medikationen) zugeordnet werden können. 

Außerdem enthält der Datensatz Daten zu den Organisationen (z.B. Krankenhäuser), den behandelnden Ärzten und Krankenversicherungen, die aus anderen Tabellen referenziert werden. 


## Überblick Datensatz

Die Beschreibungen der einzelnen Tabellen wurden aus dem _[CSV File Data Dictionary](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary)_ im Wiki des [Synthea Github Repositories](https://github.com/synthetichealth/synthea) übernommen und übersetzt. Im verwendeten Datensatz nicht vorhandene Tabellen wurden aus der Auflistung gelöscht. 

Im verwendeten "Breast Cancer" Datensatz von Synthea sind die folgenden CSV-Dateien enthalten:

| Datei | Beschreibung |
|------|-------------|
| [`careplans.csv`](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Quelldaten/careplans.csv) | patientenbezogene Daten zum Behandlungsplan, inklusive Ziele |
| [`conditions.csv`](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Quelldaten/conditions.csv) | patientenbezogene Daten zu Erkrankungen oder Diagnosen |
| [`devices.csv`](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Quelldaten/devices.csv) | patientenbezogene Daten zu Medizinprodukten |
| [`encounters.csv`](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Quelldaten/encounters.csv) | fallbezogene Daten |
| [`imaging_studies.csv`](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Quelldaten/imaging_studies.csv) | Metadaten zur bildgebenden Diagnostik |
| [`immunizations.csv`](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Quelldaten/immunizations.csv) | patientenbezogene Daten zu Immunisierungen |
| [`medications.csv`](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Quelldaten/medications.csv) | patientenbezogene Daten zur Medikation |
| [`observations.csv`](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Quelldaten/observations.csv) | patientenbezogene Daten zu Messwerten, inklusive Vitalzeichen und Laborparameter |
| [`organizations.csv`](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Quelldaten/organizations.csv) | organisationsbezogene Daten zu Gesundheitsdienstleistern, inklusive Krankenhäuser |
| [`patients.csv`](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Quelldaten/patients.csv) | patientenbezogene Stammdaten |
| [`payer_transitions.csv`](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Quelldaten/payer_transitions.csv) | patientenbezogene Versicherungsdaten |
| [`payers.csv`](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Quelldaten/payers.csv) | organisationsbezogene Daten zu Krankenversicherungen |
| [`procedures.csv`](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Quelldaten/procedures.csv) | patientenbezogene Daten zu Prozeduren, inklusive Operationen |
| [`providers.csv`](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Quelldaten/providers.csv) | organisationsbezogene Daten zu den behandelnden Ärzten/Ärztinnen |
| [`supplies.csv`](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Quelldaten/supplies.csv) | Verbrauchsmaterialien für die Patientenversorgung. |

## Data Dictionary Tabellen
Im Folgenden sind Informationen zu den Inhalten jeder CSV-Datei der [Quelldaten](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Daten/Quelldaten)zu finden. Spalten aus der [Synthea-Dokumentation](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary), die in den bereitgestellten Dateien nicht enthalten sind, sind durchgestrichen. 

### CarePlans
| | Column Name | Data Type | Required? | Description |
|-|-------------|-----------|-----------|-------------|
| :key: | Id | UUID | `true` | Primary Key. Unique Identifier of the care plan. |
| | Start | Date (`YYYY-MM-DD`) | `true` | The date the care plan was initiated. |
| | Stop | Date (`YYYY-MM-DD`) | `false` | The date the care plan ended, if applicable. |
| :old_key: | Patient | UUID | `true` | Foreign key to the Patient. |
| :old_key: | Encounter | UUID | `true` | Foreign key to the Encounter when the care plan was initiated. |
| | Code | String | `true` | Code from SNOMED-CT |
| | Description | String | `true` | Description of the care plan. |
| | ReasonCode | String | `true` | Diagnosis code from SNOMED-CT that this care plan addresses. |
| | ReasonDescription | String | `true` | Description of the reason code. |

_Kommentar: Quelldatei enthält keine Daten_

### Conditions
| | Spaltenname | Datentyp | Erforderlich? | Beschreibung |
|-|-------------|-----------|-----------|-------------|
| | Start | Date (`YYYY-MM-DD`) | `true` | The date the condition was diagnosed. |
| | Stop | Date (`YYYY-MM-DD`) | `false` | The date the condition resolved, if applicable. |
| :old_key: | Patient | UUID | `true` | Foreign key to the Patient. |
| :old_key: | Encounter | UUID | `true` | Foreign key to the Encounter when the condition was diagnosed. |
| | Code | String | `true` | Diagnosis code from SNOMED-CT |
| | Description | String | `true` | Description of the condition. |

### Devices
| | Spaltenname | Datentyp | Erforderlich? | Beschreibung |
|-|-------------|-----------|-----------|-------------|
| | Start | iso8601 UTC Date (`yyyy-MM-dd'T'HH:mm'Z'`) | `true` | The date and time the device was associated to the patient. |
| | Stop | iso8601 UTC Date (`yyyy-MM-dd'T'HH:mm'Z'`) | `false` | The date and time the device was removed, if applicable. |
| :old_key: | Patient | UUID | `true` | Foreign key to the Patient. |
| :old_key: | Encounter | UUID | `true` | Foreign key to the Encounter when the device was associated. |
| | Code | String | `true` | Type of device, from SNOMED-CT |
| | Description | String | `true` | Description of the device. |
| | UDI | String | `true` | [Unique Device Identifier](https://www.fda.gov/medical-devices/unique-device-identification-system-udi-system/udi-basics) for the device. |

### Encounters
| | Spaltenname | Datentyp | Erforderlich? | Beschreibung |
|-|-------------|-----------|-----------|-------------|
| :key: | Id | UUID | `true` | Primary Key. Unique Identifier of the encounter. |
| | Start | iso8601 UTC Date (`yyyy-MM-dd'T'HH:mm'Z'`) | `true` | The date and time the encounter started. |
| | Stop | iso8601 UTC Date (`yyyy-MM-dd'T'HH:mm'Z'`) | `false` | The date and time the encounter concluded. |
| :old_key: | Patient | UUID | `true` | Foreign key to the Patient. |
| :old_key: | Organization | UUID | `true` | Foreign key to the Organization. |
| :old_key: | Provider | UUID | `true` | Foreign key to the Provider. |
| :old_key: | Payer | UUID | `true` | Foreign key to the Payer. |
| | EncounterClass | String | `true` | The class of the encounter, such as `ambulatory`, `emergency`, `inpatient`, `wellness`, or `urgentcare` |
| | Description | String | `true` | Description of the type of encounter. |
| | Base_Encounter_Cost | Numeric | `true` | The base cost of the encounter, **not** including any line item costs related to medications, immunizations, procedures, or other services. |
| | Total_Claim_Cost | Numeric | `true` | The total cost of the encounter, including all line items. |
| | Payer_Coverage | Numeric | `true` | The amount of cost covered by the Payer. |
| | ReasonCode | String | `false` | Diagnosis code from SNOMED-CT, **only if** this encounter targeted a specific condition. |
| | ReasonDescription | String | `false` | Description of the reason code. |

### Imaging Studies
| | Spaltenname | Datentyp | Erforderlich? | Beschreibung |
|-|-------------|-----------|-----------|-------------|
| | Id | UUID | `true` | Non-unique identifier of the imaging study. An imaging study may have multiple rows. |
| | Date | iso8601 UTC Date (`yyyy-MM-dd'T'HH:mm'Z'`) | `true` | The date and time the imaging study was conducted. |
| :old_key: | Patient | UUID | `true` | Foreign key to the Patient. |
| :old_key: | Encounter | UUID | `true` | Foreign key to the Encounter where the imaging study was conducted. 
| | ~~Series UID~~ | ~~UUID~~ | ~~`true`~~ | ~~Imaging Study series DICOM UID.~~ |
| | Body Site Code | String | `true` | A SNOMED Body Structures code describing what part of the body the images in the series were taken of. |
| | Body Site Description | String | `true` | Description of the body site. |
| | Modality Code | String | `true` | A [DICOM-DCM](https://github.com/synthetichealth/synthea/wiki/Generic-Module-Framework%3A-Basics#dicom-dcm-codes) code describing the method used to take the images. |
| | Modality Description | String | `true` | Description of the modality. |
| | ~~Instance UID~~ | ~~UUID~~ | ~~`true`~~ | ~~Imaging Study instance DICOM UID.~~ |
| | SOP Code | String | `true` | A [DICOM-SOP](https://github.com/synthetichealth/synthea/wiki/Generic-Module-Framework%3A-Basics#dicom-sop-codes) code describing the Subject-Object Pair (SOP) that constitutes the image. |
| | SOP Description | String | `true` | Description of the SOP code. |
| | ~~Procedure Code~~ | ~~String~~ | ~~`true`~~ | ~~Procedure code from SNOMED-CT.~~ |

_Kommentar: Quelldatei enthält keine Daten_

### Immunizations
| | Spaltenname | Datentyp | Erforderlich? | Beschreibung |
|-|-------------|-----------|-----------|-------------|
| | Date | iso8601 UTC Date (`yyyy-MM-dd'T'HH:mm'Z'`) | `true` | The date the immunization was administered. |
| :old_key: | Patient | UUID | `true` | Foreign key to the Patient. |
| :old_key: | Encounter | UUID | `true` | Foreign key to the Encounter where the immunization was administered. 
| | Code | String | `true` | Immunization code from CVX. |
| | Description | String | `true` | Description of the immunization. |
| | Base_Cost | Numeric | `true` | The line item cost of the immunization. |

### Medications
| | Spaltenname | Datentyp | Erforderlich? | Beschreibung |
|-|-------------|-----------|-----------|-------------|
| | Start | iso8601 UTC Date (`yyyy-MM-dd'T'HH:mm'Z'`) | `true` | The date and time the medication was prescribed. |
| | Stop | iso8601 UTC Date (`yyyy-MM-dd'T'HH:mm'Z'`) | `false` | The date and time the prescription ended, if applicable. |
| :old_key: | Patient | UUID | `true` | Foreign key to the Patient. |
| :old_key: | Payer | UUID | `true` | Foreign key to the Payer. |
| :old_key: | Encounter | UUID | `true` | Foreign key to the Encounter where the medication was prescribed. 
| | Code | String | `true` | Medication code from RxNorm. |
| | Description | String | `true` | Description of the medication. |
| | Base_Cost | Numeric | `true` | The line item cost of the medication. |
| | Payer_Coverage | Numeric | `true` | The amount covered or reimbursed by the Payer. |
| | Dispenses | Numeric | `true` | The number of times the prescription was filled. |
| | TotalCost | Numeric | `true` | The total cost of the prescription, including all dispenses. |
| | ReasonCode | String | `false` | Diagnosis code from SNOMED-CT specifying why this medication was prescribed. |
| | ReasonDescription | String | `false` | Description of the reason code. |

### Observations
| | Spaltenname | Datentyp | Erforderlich? | Beschreibung |
|-|-------------|-----------|-----------|-------------|
| | Date | iso8601 UTC Date (`yyyy-MM-dd'T'HH:mm'Z'`) | `true` | The date and time the observation was performed. |
| :old_key: | Patient | UUID | `true` | Foreign key to the Patient. |
| :old_key: | Encounter | UUID | `true` | Foreign key to the Encounter where the observation was performed. |
| | ~~Category~~ | ~~String~~ | ~~`false`~~ | ~~Observation category.~~ |
| | Code | String | `true` | Observation or Lab code from LOINC |
| | Description | String | `true` | Description of the observation or lab. |
| | Value | String | `true` | The recorded value of the observation. |
| | Units | String | `false` | The units of measure for the value. |
| | Type | String | `true` | The datatype of `Value`: `text` or `numeric` |

# Organizations
| | Spaltenname | Datentyp | Erforderlich? | Beschreibung |
|-|-------------|-----------|-----------|-------------|
| :key: | Id | UUID | `true` | Primary key of the Organization. |
| | Name | String | `true` | Name of the Organization. |
| | Address | String | `true` | Organization's street address without commas or newlines. |
| | City | String | `true` | Street address city. |
| | State | String | `false` | Street address state abbreviation. |
| | Zip | String | `false` | Street address zip or postal code. |
| | Lat | Numeric | `false` | Latitude of Organization's address. |
| | Lon | Numeric | `false` | Longitude of Organization's address. |
| | Phone | String | `false` | Organization's phone number. |
| | Revenue | Numeric | `true` | The monetary revenue of the organization during the entire simulation. |
| | Utilization | Numeric | `true` | The number of Encounters performed by this Organization. |

### Patients
| | Spaltenname | Datentyp | Erforderlich? | Beschreibung |
|-|-------------|-----------|-----------|-------------|
| :key: | Id | UUID | `true` | Primary Key. Unique Identifier of the patient. |
| | BirthDate | Date (`YYYY-MM-DD`) | `true` | The date the patient was born. |
| | DeathDate | Date (`YYYY-MM-DD`) | `false` | The date the patient died. |
| | SSN | String | `true` | Patient Social Security identifier. |
| | Drivers | String | `false` | Patient Drivers License identifier. |
| | Passport | String | `false` | Patient Passport identifier. |
| | Prefix | String | `false` | Name prefix, such as `Mr.`, `Mrs.`, `Dr.`, etc. |
| | First | String | `true` | First name of the patient. |
| | Last | String | `true` | Last or surname of the patient. |
| | Suffix | String | `false` | Name suffix, such as `PhD`, `MD`, `JD`, etc. |
| | Maiden | String | `false` | Maiden name of the patient. |
| | Marital | String | `false` | Marital Status. `M` is married, `S` is single. Currently no support for divorce (`D`) or widowing (`W`) |
| | Race | String | `true` | Description of the patient's primary race. |
| | Ethnicity | String | `true` | Description of the patient's primary ethnicity. |
| | Gender | String | `true` | Gender. `M` is male, `F` is female. |
| | BirthPlace | String | `true` | Name of the town where the patient was born. |
| | Address | String | `true` | Patient's street address without commas or newlines. |
| | City | String | `true` | Patient's address city. |
| | State | String | `true` | Patient's address state. |
| | County | String | `false` | Patient's address county. |
| | Zip | String | `false` | Patient's zip code. |
| | Lat | Numeric | `false` | Latitude of Patient's address. |
| | Lon | Numeric | `false` | Longitude of Patient's address. |
| | Healthcare_Expenses | Numeric | `true` | The total lifetime cost of healthcare to the patient (i.e. what the patient paid). |
| | Healthcare_Coverage | Numeric | `true` | The total lifetime cost of healthcare services that were covered by Payers (i.e. what the insurance company paid). |
| | ~~Income~~ | ~~Numeric~~ | ~~`true`~~ | ~~Annual income for the Patient~~ |

### Payer Transitions
| | Spaltenname | Datentyp | Erforderlich? | Beschreibung |
|-|-------------|-----------|-----------|-------------|
| :old_key: | Patient | UUID | `true` | Foreign key to the Patient. |
| | ~~Member ID~~ | ~~UUID~~ | ~~`false`~~ | ~~Member ID for the Insurance Plan.~~ |
| | Start_Year | Date (`YYYY`) | `true` | The year the coverage started (inclusive). |
| | End_Year | Date (`YYYY`) | `true` | The year the coverage ended (inclusive). |
| :old_key: | Payer | UUID | `true` | Foreign key to the Payer. |
| | ~~Secondary Payer~~ | ~~UUID~~ | ~~`false`~~ | ~~Foreign key to the Secondary Payer.~~ |
| | Ownership | String | `false` | The owner of the insurance policy. Legal values: `Guardian`, `Self`, `Spouse`. |
| | ~~Owner Name~~ | ~~String~~ | ~~`false`~~ | ~~The name of the insurance policy owner.~~ |

### Payers
| | Spaltenname | Datentyp | Erforderlich? | Beschreibung |
|-|-------------|-----------|-----------|-------------|
| :key: | Id | UUID | `true` | Primary key of the Payer (e.g. Insurance). |
| | Name | String | `true` | Name of the Payer. |
| | Address | String | `false` | Payer's street address without commas or newlines. |
| | City | String | `false` | Street address city. |
| | State_Headquartered | String | `false` | Street address state abbreviation. |
| | Zip | String | `false` | Street address zip or postal code. |
| | Phone | String | `false` | Payer's phone number. |
| | Amount_Covered | Numeric | `true` | The monetary amount paid to Organizations during the entire simulation. |
| | Amount_Uncovered | Numeric | `true` | The monetary amount not paid to Organizations during the entire simulation, and covered out of pocket by patients. |
| | Revenue | Numeric | `true` | The monetary revenue of the Payer during the entire simulation. |
| | Covered_Encounters | Numeric | `true` | The number of Encounters paid for by this Payer. |
| | Uncovered_Encounters | Numeric | `true` | The number of Encounters not paid for by this Payer, and paid out of pocket by patients. |
| | Covered_Medications | Numeric | `true` | The number of Medications paid for by this Payer. |
| | Uncovered_Medications | Numeric | `true` | The number of Medications not paid for by this Payer, and paid out of pocket by patients. |
| | Covered_Procedures | Numeric | `true` | The number of Procedures paid for by this Payer. |
| | Uncovered_Procedures | Numeric | `true` | The number of Procedures not paid for by this Payer, and paid out of pocket by patients. |
| | Covered_Immunizations | Numeric | `true` | The number of Immunizations paid for by this Payer. |
| | Uncovered_Immunizations | Numeric | `true` | The number of Immunizations not paid for by this Payer, and paid out of pocket by patients. |
| | Unique_Customers | Numeric | `true` | The number of unique patients enrolled with this Payer during the entire simulation. |
| | QOLS_Avg | Numeric | `true` | The average Quality of Life Scores (QOLS) for all patients enrolled with this Payer during the entire simulation. |
| | Member_Months | Numeric | `true` | The total number of months that patients were enrolled with this Payer during the simulation and paid monthly premiums (if any). |

### Procedures
| | Spaltenname | Datentyp | Erforderlich? | Beschreibung |
|-|-------------|-----------|-----------|-------------|
| | Date | iso8601 UTC Date (`yyyy-MM-dd'T'HH:mm'Z'`) | `true` | The date and time the procedure was performed. |
| | ~~Stop~~ | ~~iso8601 UTC Date (`yyyy-MM-dd'T'HH:mm'Z'`)~~ | ~~`false`~~ | ~~The date and time the procedure was completed, if applicable.~~ |
| :old_key: | Patient | UUID | `true` | Foreign key to the Patient. |
| :old_key: | Encounter | UUID | `true` | Foreign key to the Encounter where the procedure was performed. 
| | Code | String | `true` | Procedure code from SNOMED-CT |
| | Description | String | `true` | Description of the procedure. |
| | Base_Cost | Numeric | `true` | The line item cost of the procedure. |
| | ReasonCode | String | `false` | Diagnosis code from SNOMED-CT specifying why this procedure was performed. |
| | ReasonDescription | String | `false` | Description of the reason code. |

### Providers
| | Spaltenname | Datentyp | Erforderlich? | Beschreibung |
|-|-------------|-----------|-----------|-------------|
| :key: | Id | UUID | `true` | Primary key of the Provider/Clinician. |
| :old_key: | Organization | UUID | `true` | Foreign key to the Organization that employees this provider. |
| | Name | String | `true` | First and last name of the Provider. |
| | Gender | String | `true` | Gender. `M` is male, `F` is female. |
| | Speciality | String | `true` | Provider speciality. |
| | Address | String | `true` | Provider's street address without commas or newlines. |
| | City | String | `true` | Street address city. |
| | State | String | `false` | Street address state abbreviation. |
| | Zip | String | `false` | Street address zip or postal code. |
| | Lat | Numeric | `false` | Latitude of Provider's address. |
| | Lon | Numeric | `false` | Longitude of Provider's address. |
| | Utilization | Numeric | `true` | The number of Encounter's performed by this provider. |

### Supplies
| | Spaltenname | Datentyp | Erforderlich? | Beschreibung |
|-|-------------|-----------|-----------|-------------|
| | Date | Date (`YYYY-MM-DD`) | `true` | The date the supplies were used. |
| :old_key: | Patient | UUID | `true` | Foreign key to the Patient. |
| :old_key: | Encounter | UUID | `true` | Foreign key to the Encounter when the supplies were used. |
| | Code | String | `true` | Code for the type of supply used, from SNOMED-CT |
| | Description | String | `true` | Description of supply used. |
| | Quantity | Numeric | `true` | Quantity of supply used. |

_Kommentar: Quelldatei enthält keine Daten_

## Weiterverarbeitung

Zunächst wurden aus den bereitgestellten CSV-Dateien die für die Beantwortung der definierten Forschungsfrage relevanten Dateien identifiziert. Diese wurden mithilfe eines im Rahmen des Projekts erstellten Python Skripts [Setup_and_fill_Database.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Setup_and_fill_Database.ipynb) ([Direktlink Google Colab](https://colab.research.google.com/drive/17IdUgHlXu3w-wavF39_HzXBNMvKY2slT))
in die entsprechenden Tabellen der Quelldatenbank [source_breast_cancer.db](https://drive.google.com/file/d/1-5MLvQL65EestbJTTv_U8Sv75suGuJF-) geladen. 

Weitere Informationen zur Erstellung der Quelldatenbank und dem Import der Quelldaten sowie Details zu Abweichungen zur Synthea-Dokumentation finden sich im Wiki unter [Erstellung Quelldatenbank](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Erstellung-Quelldatenbank) und den Seiten zu den einzelnen Datenbanktabellen. 