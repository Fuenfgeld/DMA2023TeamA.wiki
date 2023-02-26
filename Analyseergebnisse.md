# Analyseergebnisse

Die Datenanalyse erfolgte mithilfe des Skript [Data_Analysis.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Data_Analysis.ipynb) ([Direktlink Google Colab](https://colab.research.google.com/drive/183bHht6WuwqKJTgEl2U4F0ys4JkRzK9v)). Als Datengrundlage diente die im Skript erstellte Analysetabelle [patient_data](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Analyse/analysis_raw_data.csv); die Erstellung des Skripts wird unter [Datenausleitung und Datenaufbereitung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenausleitung-und-Datenaufbereitung) im Detail beschrieben.

Die Datenanalyse verfolgte die folgenden Ziele:
* Explorative Datenanalyse (EDA) als Überblick über die vorliegenden Daten und zur Beurteilung der Datenqualität
* Beschreibung der Patientenkohorte (Verteilung Geschlecht, ethnischer Hintergrund, Diagnosegruppen)
* vergleichende Analyse der Behandlungskosten in den definierten Diagnosegruppen (`breast_cancer`, `other`, `none`)
* Machine Learning Modelle, um anhand der gegebenen Behandlungskosten und Aufenthalte die Diagnose der Patienten vorherzusagen

## Explorative Datenanalyse (EDA)

Zunächst wurde eine sogenannte Explorative Datenanalyse (EDA) durchgeführt, um sich mit den vorliegenden Daten vertraut zu machen. Es zeigt sich, dass im Datensatz 1019 Patienten (rows) enthalten sind, die durch insgesamt 14 Attribute (columns) beschrieben werden. Die Patienten teilen sich in drei Diagnosegruppen ein: die Patienten ohne eine Diagnose (`none`), die Patienten mit einer Brustkrebs-Diagnose (`breast_cancer`) und die Patienten, die irgendeine andere Diagnose (v.a. kardiovaskulärer Art) haben (`none`).

Die Beschreibung der Patienten erfolgt durch die folgenden Attribute:
* Patient (pseudonymisierte Patienten-Id)
* Pat_Gender (Geschlecht)
* Pat_Race (Ethnie)
* Diagnosis (Diagnose)
* Overall_Enc_Base_Cost (Kosten aller Arztbesuche)
* Overall_Enc_Payer_Coverage (Kosten aller Arztbesuche, die von der Versicherung übernommen werden)
* Number_Encounters (Anzahl der Arztbesuche)
* Overall_Pro_Base_Cost (Kosten aller Untersuchungen / Prozeduren)
* Number_Procedures (Anzahl der Untersuchungen / Prozeduren)
* Overall_Med_Base_Cost (Kosten aller Medikamente)
* Overall_Med_Dispenses (Anzahl der ausgegebenen Medikamente)
* Overall_Med_Total_Cost (Kosten aller Medikamente)
* Overall_Med_Payer_Coverage (Kosten für Medikamente, die von der Versicherung übernommen werden)
* Number_Medications (Anzahl der Medikamente)

In der weiteren Analyse zeigt sich dass v.a. Werte, die die Kosten für Medikamente beschreiben fehlen. Es sind hier lediglich 10% der Werte vorhanden - ob es sich um fehlende Daten handelt oder ob die betroffenen Patienten tatsächlich keine Medikation erhalten haben, lässt sich nicht beurteilen. Auch die Kosten der Untersuchungen / Prozeduren, die ein Patient selber tragen muss, lassen sich aus den angegebenen Attributen und Werten nicht berechnen, da keine Informationen zur Erstattung dieser Kosten durch die Versicherungen vorliegen.

## Ergebnisse

Für die weitere Analyse des Datensatzes, die graphischen Darstellungen und die Machine Learning Modelle wurde eine Kopie des Datensatzes angelegt, um die "Grunddaten" des Notebooks zu sichern.

### Demographische Daten

Bei der Analyse der Geschlechtsverteilung zeigt sich, dass eine ausgeglichene Verteilung zwischen weiblichen und männlichen Patienten vorliegt.
Bei der Analyse der Verteilung der Diagnosen zeigt sich, dass der größte Teil der Patienten keine Diagnose erhalten hat und nur ein sehr kleiner Bruchteil (11 Patienten) an Brustkrebs leiden. Die übrigen Patienten haben eine Diagnose erhalten, die aber nicht Brustkrebs ist.

Um zu sehen, ob das Patientenkollektiv einer normalen Bevölkerung der USA entspricht, wurde auch eine Analyse der Verteilung der Ethnien durchgeführt. Es zeigt sich, dass die allermeisten Patienten kaukasischen Ursprungs sind und dass alle anderen Ethnien in dieser Studie unterrepräsentiert werden.

### Analyse der Kosten

Es zeigt sich, dass Patienten mit Brustkrebs deutlich öfter einen Arzt aufsuchen, als Patienten mit keiner, oder einer anderen Diagnose. Und dass die Kosten, die der Patient selber tragen muss, also nicht von der Versicherung übernommen werden, bei Krebspatienten ebenfalls deutlich höher sind als bei allen anderen Patienten. Bei den Kosten für Medikamente lässt sich zwischen den Diagnosen kein eindeutiger Unterschied erkennen.

### Machine Learning

Die vorliegenden Daten werden auch genutzt um Machine Learning Modelle zu konstruieren. Anhand der Kosten, die für die Patienten entstehen und die Anzahl der Arztbesuche soll auf die Diagnose der einzelnen Patienten geschlossen werden.

Als erstes Modell wird ein sogenannter Decision Tree versucht: Beim Aufteilen des Datensatzes in Trainings- und Test-Sets sind 713 vollständige Trainings- und 306 vollständige Test-Sets vorhanden. Das Modell wird mit den Trainings-Daten trainiert und es ergibt sich eine Accuracy von 94%. Mit den Test-Daten wird sogar eine Accuracy von 99% erreicht.

Als ein weiteres Modell wird eine Analyse per Logistische Regression versucht: Hier beträgt die Accuracy mit den Trainings-Daten 94% und mit den Test-Daten 95%. 

Insgesamt muss aber gesagt werden, dass v.a. das Kollektiv der Patienten, die an Brustkrebs erkrankt sind, zu klein ist und noch deutlich mehr Daten hinzugefügt werden müssen um die Machine Learning Modelle belastbarer zu machen.
