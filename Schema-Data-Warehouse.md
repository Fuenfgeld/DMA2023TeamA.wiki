# Sternschema Data Warehouse

Als zentrale Faktentabelle für das Data Warehouse wurde die Tabelle "F_encounters" gewählt (Daten zu den einzelnen Behandlungsfällen). Über die im Datenbankschema markierten Primär- bzw. Fremdschlüssel ist diese mit den folgenden Dimensionstabellen verknüpft:
* D_patients mit Stammdaten zu den Patienten
* D_payers mit organisatorischen Daten der Versicherungen
* D_conditions mit Daten zu den Diagnosen und Erkrankungen
* D_procedures mit Daten zu den durchgeführten Prozeduren und Behandlungen
* D_medications mit Daten zu den verabreichten Medikationen

![Sternschema_Overview](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Dokumentation/Sternschema_DWH_Overview_v1.png)
_Aufbau der DWH_Datenbank_

Im ersten Schritt wurden mithilfe des Skripts [Setup_and_fill_Database.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Setup_and_fill_Database.ipynb) ([Link Google Colab Notebook](https://colab.research.google.com/drive/1hEBFYWiAFUNKBRinhEY43eOEqXeaHohi)) alle Spalten aus den Tabellen der Quelldatenbank[source_breast_cancer.db](https://drive.google.com/file/d/1-5MLvQL65EestbJTTv_U8Sv75suGuJF-) in die DWH-Datenbank[DWH_breast_cancer.db](https://drive.google.com/file/d/1l-HcqCezubHnR737DkbiRzdHanP7_g_D) übertragen. 

![Sternschema_Detail](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Dokumentation/Sternschema_DWH_Detail_v1.png)

_work in progress - Schema und Skript werden voraussichtlich noch angepasst_
* Selektion von relevanten Spalten
* Berechnungen
* zusätzliche Dimensionstabellen (Conforming Dimensions), z.B. SNOMED, RXNORM