# Analyseergebnisse

## Einleitung und Überblick

Die Datenanalyse erfolgte mithilfe des Skript [Data_Analysis.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Data_Analysis.ipynb) ([Direktlink Google Colab](https://colab.research.google.com/drive/183bHht6WuwqKJTgEl2U4F0ys4JkRzK9v)). Als Datengrundlage diente die im Skript erstellte Analysetabelle [patient_data](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Analyse/analysis_raw_data.csv); die Erstellung der Analysetabelle wird unter [Datenausleitung und Datenaufbereitung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenausleitung-und-Datenaufbereitung) im Detail beschrieben.

Die Datenanalyse verfolgte die folgenden Ziele:
* Explorative Datenanalyse (EDA) als Überblick über die vorliegenden Daten und zur Beurteilung der Datenqualität
* Beschreibung der Patientenkohorte (Verteilung Geschlecht, ethnischer Hintergrund, Diagnosegruppen)
* vergleichende Analyse der Behandlungskosten in den definierten Diagnosegruppen (`breast_cancer`, `other`, `none`)
* Machine Learning Modelle, um anhand der gegebenen Behandlungskosten und Aufenthalte die Diagnose der Patienten vorherzusagen

## Explorative Datenanalyse (EDA)

Zunächst wurde eine sogenannte Explorative Datenanalyse (EDA) durchgeführt, um sich mit den vorliegenden Daten vertraut zu machen. Im Datensatz sind 1019 Patienten (rows) enthalten sind, die durch insgesamt 14 Attribute (columns) beschrieben werden. Die Patienten teilen sich in drei vordefinierte Diagnosegruppen ein: Patienten ohne eine Diagnose (`none`), Patienten mit einer Brustkrebs-Diagnose (`breast_cancer`) und Patienten, die irgendeine andere Diagnose (v.a. kardiovaskulärer Art) haben (`other`).

Im Datensatz sind die folgenden Informationen zu den einzelnen Patienten enthalten (Attribute, columns):
* Patient (pseudonymisierte Patienten-Id)
* Pat_Gender (Geschlecht)
* Pat_Race (Ethnie)
* Diagnosis (Diagnose)
* Overall_Enc_Base_Cost (Kosten aller Arztbesuche)
* Overall_Enc_Payer_Coverage (Kosten aller Arztbesuche, die von der Versicherung erstattet werden)
* Number_Encounters (Anzahl der Arztbesuche)
* Overall_Pro_Base_Cost (Kosten aller Untersuchungen / Prozeduren)
* Number_Procedures (Anzahl der Untersuchungen / Prozeduren)
* Overall_Med_Base_Cost (Kosten aller Medikamente)
* Overall_Med_Dispenses (Anzahl der ausgegebenen Medikamente)
* Overall_Med_Total_Cost (Kosten aller Medikamente)
* Overall_Med_Payer_Coverage (Kosten für Medikamente, die von der Versicherung erstattet werden)
* Number_Medications (Anzahl der Medikamente)

Weitere Informationen zur Datenqualität in Bezug auf Duplikate und fehlende Werte finden sich unter [Datenqualität](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenqualit%C3%A4t/).

## Forschungsergebnisse

Für die weitere Verarbeitung und Analyse des Datensatzes, die graphischen Darstellungen und die Machine Learning Modelle wurde eine Kopie des Datensatzes angelegt, um die im Notebook verwendeten Rohdaten zu sichern.

### Demographische Daten

Bei der Analyse der Geschlechtsverteilung zeigt sich, dass eine ausgeglichene Verteilung zwischen weiblichen und männlichen Patienten vorliegt.

![Gender_Distribution](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Ergebnisse/Plots_EDA/02_gender_distribution.png)

_Figure 1: Analyse der Geschlechtsverteilung der im Datensatz enthaltenen Patienten. Erstellt mithilfe von [seaborn v0.11.2](https://doi.org/10.21105/joss.03021) und [matplotlib v3.7.0](https://doi.org/10.5281/zenodo.7637593) im folgenden [Codeblock](https://vscode.dev/github.com/Fuenfgeld/DMA2023TeamA/blob/1bd4bb84842975f3548382d3ac57c5e5d0dd4ba1/Code/Data_Analysis.ipynb#C83:L1-L13) im Skript [Data_Analysis.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Data_Analysis.ipynb) ([Direktlink Google Colab](https://drive.google.com/file/d/1F0DytIrP1wFyX_VWXLF6XbpN0koFkzN4))_

Um zu sehen, ob das Patientenkollektiv einer normalen Bevölkerung der USA entspricht, wurde eine Analyse der Verteilung der Ethnien durchgeführt. Es zeigt sich, dass die allermeisten Patienten kaukasischen Ursprungs sind (n = 867) und dass alle anderen Ethnien in diesem Datensatz unterrepräsentiert werden.

![Ethnicity_Distribution](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Ergebnisse/Plots_EDA/04_ethnicity.png)

_Figure 2: Analyse der Ethnien der im Datensatz enthaltenen Patienten. Erstellt mithilfe von [seaborn v0.11.2](https://doi.org/10.21105/joss.03021) und [matplotlib v3.7.0](https://doi.org/10.5281/zenodo.7637593) im folgenden [Codeblock](https://vscode.dev/github.com/Fuenfgeld/DMA2023TeamA/blob/1bd4bb84842975f3548382d3ac57c5e5d0dd4ba1/Code/Data_Analysis.ipynb#C87:L1-L13) im Skript [Data_Analysis.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Data_Analysis.ipynb) ([Direktlink Google Colab](https://drive.google.com/file/d/1F0DytIrP1wFyX_VWXLF6XbpN0koFkzN4))_

Bei der Analyse der Verteilung der Diagnosen zeigt sich, dass der größte Teil der Patienten keine bekannte Diagnose hat (n = 884) und nur ein sehr kleiner Bruchteil (n = 11) an Brustkrebs erkrankt sind. Die übrigen Patienten (n = 124) haben eine Diagnose erhalten, die aber nicht Brustkrebs ist.

![Diagnosis_Groups](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Ergebnisse/Plots_EDA/01_patients_by_diagnosis.png)

_Figure 3: Verteilung der definierten Diagnosegruppen (breast_cancer, other, none) der im Datensatz enthaltenen Patienten. Erstellt mithilfe von [seaborn v0.11.2](https://doi.org/10.21105/joss.03021) und [matplotlib v3.7.0](https://doi.org/10.5281/zenodo.7637593) im folgenden [Codeblock](https://vscode.dev/github.com/Fuenfgeld/DMA2023TeamA/blob/1bd4bb84842975f3548382d3ac57c5e5d0dd4ba1/Code/Data_Analysis.ipynb#C80:L1-L13) im Skript [Data_Analysis.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Data_Analysis.ipynb) ([Direktlink Google Colab](https://drive.google.com/file/d/1F0DytIrP1wFyX_VWXLF6XbpN0koFkzN4))_

### Analyse der Aufenthalte und Kosten

Eine Analyse der gesamten Anzahl an Aufenthalten zeigte, dass Patienten mit Brustkrebs deutlich öfter einen Arzt aufsuchen, als Patienten mit keiner oder einer anderen Diagnose. 

![Number_Encounters](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Ergebnisse/Plots_EDA/09_healthcare_encounters_by_diagnosis.png)

_Figure 4: Durchschnittliche Anzahl der Aufenthalte pro Patient in den definierten Diagnosegruppen (breast_cancer, other, none). Erstellt mithilfe von [seaborn v0.11.2](https://doi.org/10.21105/joss.03021) und [matplotlib v3.7.0](https://doi.org/10.5281/zenodo.7637593) im folgenden [Codeblock](https://vscode.dev/github.com/Fuenfgeld/DMA2023TeamA/blob/1bd4bb84842975f3548382d3ac57c5e5d0dd4ba1/Code/Data_Analysis.ipynb#C119:L1-L11) im Skript [Data_Analysis.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Data_Analysis.ipynb) ([Direktlink Google Colab](https://drive.google.com/file/d/1F0DytIrP1wFyX_VWXLF6XbpN0koFkzN4))_

Die Kosten, die ein Patient selber tragen muss, also nicht von der Versicherung übernommen werden, sind bei Brustkrebspatienten ebenfalls deutlich höher sind als bei allen anderen Patienten, insbesondere wenn auch die Kosten für durchgeführte Prozeduren berücksichtigt werden. 

![Healthcare_Costs](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Ergebnisse/Plots_EDA/08_healthcare_cost_pro_by_diagnosis.png)

_Figure 5: Analyse der durchschnittlichen Gesundheitskosten pro Patient in den definierten Diagnosegruppen (breast_cancer, other, none). Erstellt mithilfe von [seaborn v0.11.2](https://doi.org/10.21105/joss.03021) und [matplotlib v3.7.0](https://doi.org/10.5281/zenodo.7637593) im folgenden [Codeblock](https://vscode.dev/github.com/Fuenfgeld/DMA2023TeamA/blob/1bd4bb84842975f3548382d3ac57c5e5d0dd4ba1/Code/Data_Analysis.ipynb#C113:L1-L12) im Skript [Data_Analysis.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Data_Analysis.ipynb) ([Direktlink Google Colab](https://drive.google.com/file/d/1F0DytIrP1wFyX_VWXLF6XbpN0koFkzN4))_

### Machine Learning

Die vorliegenden Daten wurden auch genutzt um Machine Learning Modelle zu konstruieren. Anhand der Kosten, die für die Patienten entstehen, und der Anzahl der Arztbesuche soll auf die Diagnose der einzelnen Patienten geschlossen werden.

Als erstes Modell wurde ein sogenannter Decision Tree versucht: Beim Aufteilen des Datensatzes in Trainings- und Test-Sets waren 713 vollständige Trainings- und 306 vollständige Test-Datensätze vorhanden. Das Modell wurde mit den Trainings-Daten trainiert und es ergab sich eine Accuracy von 94%. Mit den Test-Daten wurde sogar eine Accuracy von 99% erreicht.

![ML_Decision_Tree](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Ergebnisse/Plots_MachineLearning/01_decision_tree_cm.png)

_Figure 6: Konfusionsmatrix für die Vorhersage der Diagnosegruppe (breast_cancer, other, none) anhand der Gesundheitskosten mithilfe eines Decision Tree Modells. Erstellt mithilfe von [seaborn v0.11.2](https://doi.org/10.21105/joss.03021) und [matplotlib v3.7.0](https://doi.org/10.5281/zenodo.7637593) im folgenden [Codeblock](https://vscode.dev/github.com/Fuenfgeld/DMA2023TeamA/blob/1bd4bb84842975f3548382d3ac57c5e5d0dd4ba1/Code/Data_Analysis.ipynb#C134:L1-L7) im Skript [Data_Analysis.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Data_Analysis.ipynb) ([Direktlink Google Colab](https://drive.google.com/file/d/1F0DytIrP1wFyX_VWXLF6XbpN0koFkzN4))_

Als ein weiteres Modell wurde eine Analyse per Logistische Regression versucht: Hier betrug die Accuracy mit den Trainings-Daten 94% und mit den Test-Daten 95%. 

![ML_Logistic_Regression](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Ergebnisse/Plots_MachineLearning/02_logistic_regression_analysis_cm.png)

_Figure 7: Konfusionsmatrix für die Vorhersage der Diagnosegruppe (breast_cancer, other, none) anhand der Gesundheitskosten mithilfe einer Logistischen Regression. Erstellt mithilfe von [seaborn v0.11.2](https://doi.org/10.21105/joss.03021) und [matplotlib v3.7.0](https://doi.org/10.5281/zenodo.7637593) im folgenden [Codeblock](https://vscode.dev/github.com/Fuenfgeld/DMA2023TeamA/blob/1bd4bb84842975f3548382d3ac57c5e5d0dd4ba1/Code/Data_Analysis.ipynb#C140:L1-L7) im Skript [Data_Analysis.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Data_Analysis.ipynb) ([Direktlink Google Colab](https://drive.google.com/file/d/1F0DytIrP1wFyX_VWXLF6XbpN0koFkzN4))_

## Fazit

Insgesamt deuten unsere Ergebnisse auf einen Zusammenhang zwischen der jeweiligen Diagnose und den für Patienten entstandenen Gesundheitskosten hin; eine Brustkrebsdiagnose ist dabei mit einer höheren finanziellen Belastung verbunden. 

Es muss aber gesagt werden, dass v.a. das Kollektiv der an Brustkrebs erkrankten Patienten zu klein ist und noch deutlich mehr Daten hinzugefügt werden müssen, um die Analysen und die Machine Learning Modelle belastbarer zu machen.
