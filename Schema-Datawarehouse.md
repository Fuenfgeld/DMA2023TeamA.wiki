# Datenbankschema Datawarehouse

## Sternschema
Als zentrale Faktentabelle für das Datawarehouse wurde eine Tabelle "[F_encounter_costs](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/F_encounter_costs)" erstellt, mit relevanten Daten, inklusive Abrechnungsdaten und Diagnosen, zu den einzelnen Behandlungsfällen. Diese Tabelle kombiniert Informationen aus verschiedenen Tabellen der [Quelldatenbank](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema), die über Joins verknüpft werden ([encounters](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Encounters%22), [procedures](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Procedures%22), [medications](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22medications%22), [conditions](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Conditions%22)). 

Über die im Datenbankschema markierten Primär- bzw. Fremdschlüssel ist diese mit den folgenden Dimensionstabellen verknüpft:
* [D_patients](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/D_patients) mit Stammdaten zu den Patienten
* [D_payers](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/D_payers) mit organisatorischen Daten der Versicherungen
* [D_snomedct](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/D_snomedct) als Referenz zwischen SNOMED CT Codes und den zugehörigen SNOMED CT Terms
* [D_rxnorm](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/D_rxnorm) als Referenz zwischen RXNorm Codes und den zugehörigen Namen

![Sternschema_Detail](https://github.com/Fuenfgeld/DMA2023TeamA/blob/update_etl_datenmodell/Dokumentation/Sternschema_DWH_v2.png)

_LEGENDE:_
* PK = Primary Key, Primärschlüssel
* FK = Foreign Key, Fremdschlüssel

## Mapping-Tabellen 

Details zum Aufbau der einzelnen Tabellen der Datawarehouse-Datenbank sowie der Zusammenhänge zwischen den Tabellen der Quelldatenbank und der Datawarehouse-Datenbank sind auf den folgenden Wiki-Pages zu finden:
* [F_encounter_costs](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/F_encounter_costs)
* [D_patients](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/D_patients)
* [D_payers](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/D_payers)
* [D_snomedct](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/D_snomedct)
* [D_rxnorm](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/D_rxnorm)


_work in progress - Schema und Skript werden noch angepasst_