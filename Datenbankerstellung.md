## Übersicht und generelle Informationen
In Datenbank source_breast_cancer.db, welche [hier](https://drive.google.com/file/d/1jZb16iCmmo5OEnyFe3yUNiTiiKmCOKUc/view?usp=share_link) gefunden werden kann, wurden mittels des Python Scripts [Setup_and_fill_Database.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Setup_and_fill_Database.ipynb) Tabellen eingefügt und mit synthetischen Daten aus einem breast-cancer [Datenset](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Daten/Quelldaten) gefüllt. 
Auf den Folgenden Wiki-Pages finden Sie Informationen, wie die Tabellen erstellt wurden (in Form von SQL-CREATE-TABLE-Statements) und detaillierte Informationen über den Tabellenaufbau. 

Die Informationen belaufen sich auf: 
1. Der Tabellenname
2. Die Bezeichnungen der in der Tabelle enthaltenen Spalten
3. Der Datentyp der Spalte
4. Informationen über den Inhalt der Spalte
5. Informationen, ob ein Index auf der Spalte gesetzt wurde
6. Eventuelle Fremdschlüsselbeziehungen
7. Abweichungen zur Synthea-Dokumentation

### Übersicht über die Tabellen und die synthetischen Daten

Hier finden Sie eine Übersicht über alle erstellten Tabellen und die synthetischen Daten, welche mittels [Skript](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Setup_and_fill_Database.ipynb) in die jeweiligen Tabellen geladen wurden. 
| Tabellenname  | synthetische Daten |
| ------------- | ------------- |
| [Patients](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen)  | [patients.csv](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Quelldaten/patients.csv) |
| [Payers](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Payers%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen) | [payers.csv](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Daten/Quelldaten/payers.csv) |
| [Encounters](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Encounters%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen)  | [encounters.csv](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Daten/Quelldaten/encounters.csv)  |
| [Procedures](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Procedures%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen)  | [procedures.csv](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Daten/Quelldaten/procedures.csv)  |
| [Conditions](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Conditions%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen)  | [conditions.csv](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Daten/Quelldaten/conditions.csv)  |
| [Payer Transitions](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Payer-Transitions%22#spalten--datentypen--index--und-schl%C3%BCsselinformationen)  | [payer_transitions.csv](https://github.com/Fuenfgeld/DMA2023TeamA/blob/1a212daa1b7215b331a07480299ffe0a2b41a442/Daten/Quelldaten/payer_transitions.csv)  |

