# ETL-Prozess
##  Einleitung

ETL steht für **E**xtract, **T**ransform, **L**oad, ein dreischrittiger Prozess, welcher:
1. Daten aus verschiedenen Quellsystemen (Dateien, Datenbanken, etc.) extrahiert (**E**xtract-Schritt) und diese in einer gemeinsamen Datenbank (als **Staging Database** bezeichnet) zusammenfasst
2. Ebenjene Daten so transformiert (**T**ransform-Schritt), damit sie in einer Art und Weise vorbereitet sind, um mit ihnen gezielt Analysen durchführen zu können
3. Die Transformierten Daten lädt (**L**oad-Schritt), um mit ihnen dann beispielsweise grafische oder mathematische Auswertungsverfahren durchzuführen

Eine so erstellte Datenbank wird als "Data Warehouse"-Datenbank bezeichnet. ETL-Prozesse werden oft notwendig, wenn Daten von (potentiell mehreren) OLTP (**O**n**l**ine **T**ransactional **P**rocessing) für Auswertungen benötigt werden. Die resultierende Data Warehouse-Datenbank ist dann für Analysen und Auswertungen optimiert und wird als OLAP-Datenbank genutzt (**O**n**l**ine **A**nalytical **P**rocessing). 

Grafische Darstellung des ETL-Prozesses:

![ETL-Prozess Grafik](https://user-images.githubusercontent.com/122642723/216593393-b0a5a9cf-b9b5-41b9-a008-e8a6485540f8.png)

HINWEIS: In der Abbildung sind drei Quellen dargestellt. Dies ist rein schematisch und dient lediglich der Illustration, dass mehrere Quellen möglich sind. In unserem Beispiel gibt es nur eine Quelldatenbank. 

# Schritte des ETL-Prozesses im Projekt
Im Projekt wurde der ETL-Prozess mit folgenden Schritten druchgeführt:

1. Identifikation der relevanten Spalten aus den Tabellen aus der Quelldatenbank [source_breast_cancer.db](https://drive.google.com/file/d/1-5MLvQL65EestbJTTv_U8Sv75suGuJF-/view?usp=share_link), welche für die Beantwortung der [Forschungsfrage](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Forschungsfrage) notwendig waren. Das Datenbankschema der Quelldatenbank und Informationen über Quelldaten, welche in die Quelldatenbank geladen wurden, sind ebenfalls im Wiki dokumentiert (siehe [Quelldatenmodell](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Quelldatenmodell), [Datenbankschema Quelldatenbank](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema)). 
2. Identifikation der fehlenden Daten. In unserem Fall fehlten Tabellen für die [SNOMED CT-Codes](https://browser.ihtsdotools.org/?) und die [RxNorm Codes](https://www.nlm.nih.gov/research/umls/rxnorm/index.html).
3. Untersuchen der Informationen auf kritische Daten. Dies beinhaltete die Analyse, welche Daten aus Datenschutzgründen anonymisiert, pseudonymisiert oder gelöscht werden müssen.. Der Schritt war notwendig um die Sicherheit der verwendeten Daten zu gewährleisten und Datenmissbrauch zu verhindern. Sie finden zusätzliche Informationen in der [Datenschutzfolgenabschätzung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenschutz-Folgenabsch%C3%A4tzung). 
4. Abhängigkeiten zwischen den für die Extraktion identifizierten Daten feststellen, Schema der Mappingtabellen festlegen und die Informationen in einem Datenbankschema für die Data Warehouse-Datenbank festhalten
5. Durchführung des ETL-Prozesses mittels des Skriptes [ETL_Process.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/4cb60fa76bda2b18756bfd363151ce4d80362e8d/Code/ETL_Process.ipynb) um die [Data Warehouse-Datenbank](https://drive.google.com/file/d/1l-HcqCezubHnR737DkbiRzdHanP7_g_D/view?usp=share_link) zu erstellen. Im Skript selbst soll eine [Anonymisierung und Pseudonymisierung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Anonymisierung-und--Pseudonymisierung) der zuvor in Schritt 3. identifizierten, kritischen Daten, erfolgen. 

## Dokumentation der Schritte

1. Für die Beantwortung der [Forschungsfrage](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Forschungsfrage) wurde bestimmt, dass die Quelltabellen
 * [patients](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22)
 * [payers](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Payers%22)
 * [encounters](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Encounters%22)
 * [procedures](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22procedures%22)
 * [medications](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22medications%22)
 * [conditions](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Conditions%22)
 extrahiert und transformiert werden müssen. 

Die Tabellen sind im [Datenbankschema](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema) der Quelldatenbank miteinander verbunden: 
* [encounters](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Encounters%22) und [patients](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22) sind über die Patienten-ID (patients_Id bzw. encounters_patient) miteinander verbunden.
* [payers](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Payers%22) und [encounters](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Encounters%22) bzw. [medications](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22medications%22) sind über die Payer-ID (payers_Id bzw. encounters_payer / medications_payer) miteinander verbunden.
* [procedures](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Procedures%22), [medications](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22medications%22) und [conditions](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Conditions%22) sind über die Encounter-ID und Patienten-ID mit [encounters](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Encounters%22) bzw. [patients] (https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22)

2. Für den Zweck des Projekts wurde darauf verzichtet, eine komplette Liste der [SNOMED CT-Codes](https://browser.ihtsdotools.org/?) ([D_snomedct](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_snomedct%22)) und [RxNorm Codes](https://www.nlm.nih.gov/research/umls/rxnorm/index.html) ([D_rxnorm](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_rxnorm%22)) im Data Warehouse zu hinterlegen. Stattdessen wurde ein für das Projekt relevanter Ausschnitt der Terminologien erstellt, indem die entsprechende Datenbanktabelle aus den in den Tabellen der [Quelldatenbank](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema) verwendeten Codes und zugehörigen Descriptions erstellt wurde.

3. Eine Anonymisierung und Pseudonymisierung der kritischen Daten wurde vorgenommen. Das genaue Vorgehen können Sie der Wiki-Seite zur [Anonymisierung und Pseudonymisierung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Anonymisierung-und--Pseudonymisierung) entnehmen. Kurzum wurden personenbezogene Informationen, welche in der [Datenschutz-Folgenabschätzung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenschutz-Folgenabsch%C3%A4tzung) identifiziert wurden und welche nicht zur Beantwortung der [Forschungsfrage](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Forschungsfrage) gebraucht werden, nicht in die DWH-Datenbank übernommen. Des Weiteren wurde die Patienten-Id pseudonymisiert. 

4. Die Mappingtabellen und die Abhängigkeiten zwischen den Mappingtabellen im Data Warehouse wurden festgelegt und ein [Datenbankschema](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema-Datawarehouse) für die [Data Warehouse-Datenbank](https://drive.google.com/file/d/1l-HcqCezubHnR737DkbiRzdHanP7_g_D/view?usp=share_link) wurde erstellt. Die Tabelle [encounters](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Encounters%22) soll als zentrale Tabelle im Transformationsprozess in die Faktentabelle [F_encounter_costs](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Faktentabelle-%22F_encounter_costs%22) transformiert werden. Alle Faktentabellen wurden des weiteren mit dem Präfix "F_" versehen, die Dimensionstabellen mit dem Präfix "D_". 
Folgende Mappingtabellen wurden festgelegt: 
 * [F_encounter_costs](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Faktentabelle-%22F_encounter_costs%22)
 * [D_patients](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_patients%22)
 * [D_payers](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_payers%22)
 * [D_snomedct](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_snomedct%22)
 * [D_rxnorm](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_rxnorm%22)
    
    Wie die Tabellen miteinander verknüpft wurden können Sie der Wiki-Page [Datenbankschema-Datawarehouse](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema-Datawarehouse) entnehmen. 
5. Der gesamte ETL-Prozess wurde im Skript [ETL_Process.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/4cb60fa76bda2b18756bfd363151ce4d80362e8d/Code/ETL_Process.ipynb) programmiert und mit diesem durchgeführt. 
