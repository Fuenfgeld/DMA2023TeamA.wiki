# ETL-Prozess
##  Einleitung

ETL steht für **E**xtract, **T**ransform, **L**oad, ein dreischrittiger Prozess, welcher:
1. Daten aus verschiedenen Quellsystemen (Dateien, Datenbanken, etc.) extrahiert (**E**xtract-Schritt) und diese in einer gemeinsamen Datenbank (als **Staging Database** bezeichnet) zusammenfasst
2. Ebenjene Daten so transformiert (**T**ransform-Schritt), damit sie in einer Art und Weise vorbereitet sind, um mit ihnen gezielt Analysen durchführen zu können
3. Die transformierten Daten in eine Zieldatenbank lädt (**L**oad-Schritt), beispielsweise ein Data Warehouse, um mit ihnen dann beispielsweise grafische oder mathematische Auswertungsverfahren durchzuführen

Eine so erstellte Datenbank wird als "Data Warehouse"-Datenbank bezeichnet. ETL-Prozesse werden oft notwendig, wenn Daten von (potentiell mehreren) auf OLTP (**O**n**l**ine **T**ransactional **P**rocessing) ausgerichtete Systemen für Auswertungen benötigt werden. Die resultierende Data Warehouse-Datenbank ist dann für Analysen und Auswertungen optimiert und wird als OLAP-Datenbank genutzt (**O**n**l**ine **A**nalytical **P**rocessing). 

Grafische Darstellung des ETL-Prozesses:

![ETL-Prozess Grafik](https://user-images.githubusercontent.com/122642723/216593393-b0a5a9cf-b9b5-41b9-a008-e8a6485540f8.png)

HINWEIS: In der Abbildung sind drei Quellen dargestellt. Dies ist rein schematisch und dient lediglich der Illustration, dass mehrere Quellen möglich sind. In unserem Beispiel gibt es nur eine Quelldatenbank. 

## Schritte des ETL-Prozesses im Projekt

Im Projekt wurde der ETL-Prozess mit folgenden Schritten durchgeführt:

1. Identifikation der relevanten Spalten aus den Tabellen der Quelldatenbank [source_breast_cancer.db](https://drive.google.com/file/d/1-5MLvQL65EestbJTTv_U8Sv75suGuJF-/view?usp=share_link), welche für die Beantwortung der [Forschungsfrage](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Forschungsfrage) notwendig waren. Das Datenbankschema der Quelldatenbank und Informationen über Quelldaten, welche in die Quelldatenbank geladen wurden, sind ebenfalls im Wiki dokumentiert (siehe [Quelldatenmodell](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Quelldatenmodell), [Datenbankschema Quelldatenbank](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema)). 
2. Identifikation der fehlenden Daten für die [modellierte Data Warehouse-Datenbank](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema-Datawarehouse). In unserem Fall fehlten Tabellen für die [SNOMED CT-Codes](https://browser.ihtsdotools.org/?) und die [RxNorm Codes](https://www.nlm.nih.gov/research/umls/rxnorm/index.html).
3. Untersuchen der Informationen auf kritische Daten. Dies beinhaltete die Analyse, welche Daten aus Datenschutzgründen anonymisiert, pseudonymisiert oder gelöscht werden müssen. Dieser Schritt ist notwendig um die Sicherheit der verwendeten personenbezogenen Daten zu gewährleisten und Datenmissbrauch zu verhindern. Sie finden zusätzliche Informationen in der [Datenschutz-Folgenabschätzung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenschutz-Folgenabsch%C3%A4tzung). 
4. Identifikation von Abhängigkeiten zwischen den für die Extraktion identifizierten Daten, Erstellung der Mappingtabellen und Modellierung der Informationen in einem Datenbankschema für die [Data Warehouse-Datenbank](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema-Datawarehouse)
5. Durchführung des ETL-Prozesses mittels des Skriptes [ETL_Process.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/ETL_Process.ipynb) ([Direktlink Google Colab](https://colab.research.google.com/drive/1P-eQi1vysr8FORgWgU3Qk2y2AploQfDt)) um die [Data Warehouse-Datenbank](https://drive.google.com/file/d/1l-HcqCezubHnR737DkbiRzdHanP7_g_D) zu erstellen. Im Skript selbst soll eine [Anonymisierung und Pseudonymisierung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Anonymisierung-und--Pseudonymisierung) der zuvor in Schritt 3 identifizierten, kritischen Daten erfolgen. 
6. Verifikation der extrahierten Daten vor der Transformation per Checksum-Analyse im Rahmen des ETL-Prozesses, um die Datengrundlage zu überprüfen.

## Dokumentation der Schritte

1. Für die Beantwortung der [Forschungsfrage](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Forschungsfrage) wurde bestimmt, dass Daten aus den folgenden Quelltabellen extrahiert und transformiert werden müssen. 
 * [patients](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22)
 * [payers](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Payers%22)
 * [encounters](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Encounters%22)
 * [procedures](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22procedures%22)
 * [medications](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22medications%22)
 * [conditions](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Conditions%22)

Die Tabellen sind im [Datenbankschema](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema) der Quelldatenbank miteinander verbunden: 
* [encounters](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Encounters%22) und [patients](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22) sind über die Patienten-ID (patients_Id bzw. encounters_patient) miteinander verbunden.
* [payers](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Payers%22) und [encounters](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Encounters%22) bzw. [medications](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22medications%22) sind über die Payer-ID (payers_Id bzw. encounters_payer / medications_payer) miteinander verbunden.
* [procedures](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Procedures%22), [medications](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22medications%22) und [conditions](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Conditions%22) sind über die Encounter-ID und Patienten-ID mit [encounters](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Encounters%22) bzw. [patients](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22) verbunden.

2. Für den Zweck des Projekts wurde darauf verzichtet, eine komplette Liste der [SNOMED CT-Codes](https://browser.ihtsdotools.org/?) ([D_snomedct](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_snomedct%22)) und [RxNorm Codes](https://www.nlm.nih.gov/research/umls/rxnorm/index.html) ([D_rxnorm](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_rxnorm%22)) im Data Warehouse zu hinterlegen. Stattdessen wurde ein für das Projekt relevanter Ausschnitt der Terminologien erstellt, indem die entsprechende Datenbanktabelle aus den in den Tabellen der [Quelldatenbank](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema) verwendeten Codes und zugehörigen Descriptions erstellt wurde.

3. Eine Anonymisierung (Deidentifizierung) und Pseudonymisierung der kritischen Daten wurde vorgenommen. Das genaue Vorgehen wird auf der Wiki-Seite zur [Anonymisierung und Pseudonymisierung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Anonymisierung-und--Pseudonymisierung) erläutert. Kurzum wurden personenbezogene Informationen, welche in der [Datenschutz-Folgenabschätzung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenschutz-Folgenabsch%C3%A4tzung) identifiziert wurden und welche nicht zur Beantwortung der [Forschungsfrage](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Forschungsfrage) gebraucht werden, nicht in die Data Warehouse-Datenbank übernommen. Des Weiteren wurde die Patienten-Id durch ein Pseudonym ersetzt. 

4. Die Mappingtabellen und die Abhängigkeiten zwischen den Mappingtabellen im Data Warehouse wurden festgelegt und ein [Datenbankschema](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema-Datawarehouse) für die [Data Warehouse-Datenbank](https://drive.google.com/file/d/1l-HcqCezubHnR737DkbiRzdHanP7_g_D) erstellt. Die Tabelle [encounters](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Encounters%22) soll im Transformationsprozess mit relevanten Informationen aus den Tabellen [medications](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22medications%22), [procedures](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Procedures%22) und [conditions](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Conditions%22) ergänzt und in die zentrale Faktentabelle [F_encounter_costs](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Faktentabelle-%22F_encounter_costs%22) transformiert werden. Alle Faktentabellen wurden des weiteren mit dem Präfix "F_" versehen, die Dimensionstabellen mit dem Präfix "D_". 
Folgende Tabellen der Data Warehouse-Datenbank wurden festgelegt: 
 * [F_encounter_costs](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Faktentabelle-%22F_encounter_costs%22)
 * [D_patients](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_patients%22)
 * [D_payers](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_payers%22)
 * [D_snomedct](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_snomedct%22)
 * [D_rxnorm](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_rxnorm%22)
    
Wie die Tabellen miteinander verknüpft sind, können Sie dem [Datenbankschema des Data Warehouse](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema-Datawarehouse) entnehmen. Informationen zum Ursprung der enthaltenen Daten (Quelldatenbank, Tabelle der Quelldatenbank, Spalte) sind auf den einzelnen Seiten der Mapping-Tabellen enthalten. 

5. Der gesamte ETL-Prozess wurde im Skript [ETL_Process.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/ETL_Process.ipynb) ([Direktlink Google Colab](https://colab.research.google.com/drive/1P-eQi1vysr8FORgWgU3Qk2y2AploQfDt)) programmiert und mit diesem durchgeführt. 

6. Im Rahmen des ETL-Prozesses wurden die aus der Quelldatenbank extrahierten Daten mittels Checksum-Analyse verifiziert. Ziel hierbei ist es zu überprüfen, dass bei einer erneuten Durchführung des Skripts die gleiche Datengrundlage verwendet wird wie im Rahmen des Projekts. Dies trägt dazu bei die Reproduzierbarkeit der weiteren Datenverarbeitung und der Analyseergebnisse sicherzustellen. Für jede Zeile der aus den extrahierten Daten erzeugten DataFrames wurde mithilfe der [hash_pandas_object](https://pandas.pydata.org/docs/reference/api/pandas.util.hash_pandas_object.html) Methode ein Hashwert erstellt. Aus den resultierenden Hashwerten wurde die Summe gebildet als sogenannte Checksumme. Diese sollte für ein gegebenes DataFrame ohne Änderungen immer identisch sein. Der zu erwartende Wert für die einzelnen aus der Quelldatenbank extrahierten Datentabellen wurde im Skript hinterlegt und im Rahmen des ETL-Prozesses überprüft. Auch die im Rahmen der [Anonymisierung und Pseudonymisierung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Anonymisierung-und--Pseudonymisierung) generierten DataFrames wurden analog dazu per Checksummen-Analyse verifiziert, wobei die pseudonymisierte Patienten-ID nicht mit in die Berechnung der Hashwerte eingeht. 