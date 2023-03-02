# Home

## Einführung und Informationen zum Projekt

Herzlich willkommen auf der Wiki-Seite des DMA2023DataProjectA-Teams. Das vorgestellte Projekt **KraS - Krebs als Schuldenfalle** basiert auf synthetischen Patientendaten, die mithilfe von [Synthea](https://synthetichealth.github.io/synthea/) generiert wurden, und soll beispielhaft die Durchführung und umfassende Dokumentation eines datenbasierten Forschungsprojekts illustrieren. Ziel ist es durch eine möglichst transparente und nachvollziehbare Dokumentation und Bereitstellung der verwendeten und erstellten Forschungsdaten sowie der einzelnen Schritte der Datenaufbereitung und -verarbeitung die _[FAIR Prinzipien](https://doi.org/10.1038/sdata.2016.18)_ zu erfüllen, um die Daten auffindbar (_**F**indable_), zugänglich (_**A**ccessible_), interoperabel (_**I**nteroperable_) und wiederverwendbar (_**R**eusable_) zu machen.

![FAIR Prinzipien von forschungsdaten.info](https://forschungsdaten.info/fileadmin/kooperationen/bwfdm/fdm/4-veroeffentlichung-archivieren/FAIR.PNG)

_Quelle: [forschungsdaten.info](https://forschungsdaten.info/themen/veroeffentlichen-und-archivieren/faire-daten/)_

Die Durchführung des Projekts erfolgte im Modul _[Datenmanagement und Archivierung im Umfeld der Forschung](https://www.master-bids.hs-mannheim.de/studienangebot/datenmanagement-und-archivierung-im-umfeld-der-forschung.html)_ im Wintersemester 2022/23 des berufsbegleitenden Masterstudiengangs _[Biomedizinische Informatik und Data Science](https://www.master-bids.hs-mannheim.de/)_ der [Hochschule Mannheim](https://www.hs-mannheim.de/), in Kooperation mit der [Graduate School Rhein-Neckar](https://gsrn.de/) und dem [MIRACUM Konsortium](https://www.miracum.org/) der [Medizininformatik-Initative](https://www.medizininformatik-initiative.de/). 

## Überblick Wiki

Dieses Wiki dient der Dokumentation des Projekts und seiner Ergebnisse und umfasst Informationen zur Projektplanung, zu den verwendeten und erstellten Daten, zur technischen Implementierung  und zur Datenverarbeitung sowie -analyse. Der _**[Datenmanagementplan](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenmanagementplan)**_ spielt dabei eine zentrale Rolle, um den Umgang mit Daten im Rahmen des Projekts zu beschreiben und laufend zu dokumentieren, und verweist in den einzelnen Abschnitten auf weitere relevante Seiten innerhalb des Wikis. Die weitere Struktur des Wikis orientiert sich dabei zum besseren Überblick grob an den Phasen des [Forschungsdatenlebenszyklus](https://forschungsdaten.info/themen/informieren-und-planen/datenlebenszyklus/) und umfasst die Abschnitte **_Planung_**, **_Datenerhebung_**, **_Datenverarbeitung_**, **_Datenanalyse_** und **_Datenarchivierung_**.

## Inhaltsverzeichnis
**[Datenmanagementplan](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenmanagementplan)**

* **Planung**
    * [Forschungsfrage](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Forschungsfrage)
    * [Datenschutz-Folgenabschätzung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenschutz-Folgenabsch%C3%A4tzung)
    * [Systemumgebung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Systemumgebung)

* **Datenerhebung**
    * [Quelldatenmodell](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Quelldatenmodell)

* **Datenverarbeitung**
    * [Erstellung Quelldatenbank](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Erstellung-Quelldatenbank)
    * [Datenbankschema Quelldatenbank](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema)
      * [Tabelle "conditions"](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Conditions%22)
      * [Tabelle "encounters"](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Encounters%22)
      * [Tabelle "medications"](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22medications%22)
      * [Tabelle "patients"](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22patients%22)
      * [Tabelle "payer_transitions"](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Payer-Transitions%22)
      * [Tabelle "payers"](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Payers%22)
      * [Tabelle "procedures"](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Tabelle-%22Procedures%22)
    * [ETL-Prozess](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/ETL-Prozess)
    * [Anonymisierung und Pseudonymisierung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Anonymisierung-und--Pseudonymisierung)
    * [Datenbankschema Data Warehouse](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenbankschema-Datawarehouse)
      * [Mapping-Tabelle "F_encounter_costs"](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Faktentabelle-%22F_encounter_costs%22)
      * [Mapping-Tabelle "D_patients"](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_patients%22)
      * [Mapping-Tabelle "D_payers"](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_payers%22)
      * [Mapping-Tabelle "D_snomedct"](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_snomedct%22)
      * [Mapping-Tabelle "D_rxnorm"](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Dimensionstabelle-%22D_rxnorm%22)

* **Datenanalyse**
    * [Datenausleitung und Datenaufbereitung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenausleitung-und-Datenaufbereitung)
    * [Datenqualität](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenqualit%C3%A4t)
    * [Analyseergebnisse](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Analyseergebnisse)

* **Datenarchivierung**
    * [Archivierungskonzept](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Archivierungskonzept)
    * [Überblick GitHub Repository](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/%C3%9Cberblick-GitHub-Repository)

## Überblick Projekt 
![Projektschema](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Dokumentation/Readme_Figure_v3.png)
