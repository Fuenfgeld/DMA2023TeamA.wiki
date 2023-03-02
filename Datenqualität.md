# Datenqualität

## Duplikate in ausgeleiteten Daten
Wie bereits in [Datenausleitung und Datenaufbereitung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenausleitung-und-Datenaufbereitung) erklärt wurde, wurden im Skript [Data_Analysis.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Data_Analysis.ipynb) ([Direktlink Google Colab](https://drive.google.com/file/d/1F0DytIrP1wFyX_VWXLF6XbpN0koFkzN4)) doppelte Werte in Bezug auf die einzelnen Kostenposten entfernt und schließlich eine Analysetabelle ([patient_data](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Analyse/analysis_raw_data.csv)) erstellt, die jeweils nur einen Wert pro Attribut enthält.

## explorative Datenanalyse (EDA)

### Fehlende Werte
In der im Skript [Data_Analysis.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Data_Analysis.ipynb) ([Direktlink Google Colab](https://drive.google.com/file/d/1F0DytIrP1wFyX_VWXLF6XbpN0koFkzN4)) durchgeführten EDA der Analysetabelle ([patient_data](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Analyse/analysis_raw_data.csv)) zeigt sich dass v.a. Werte, die die Kosten für Medikamente beschreiben fehlen. Es sind hier lediglich 10% der Werte vorhanden - ob es sich um fehlende Daten handelt oder ob die betroffenen Patienten tatsächlich keine Medikation erhalten haben, lässt sich nicht beurteilen. Auch die Kosten der Untersuchungen / Prozeduren, die ein Patient selber tragen muss, lassen sich aus den angegebenen Attributen und Werten nicht berechnen, da keine Informationen zur Erstattung dieser Kosten durch die Versicherungen vorliegen.

### Beschreibung Datensatz / Patientenkohorte

Inhaltlich zeigt sich in ein bezüglich des Geschlechts ausgewogener Datensatz. 

![Gender_Distribution](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Ergebnisse/Plots_EDA/02_gender_distribution.png)

_Figure 1: Analyse der Geschlechtsverteilung der im Datensatz enthaltenen Patienten. Erstellt mithilfe von [seaborn v0.11.2](https://doi.org/10.21105/joss.03021) und [matplotlib v3.7.0](https://doi.org/10.5281/zenodo.7637593) im folgenden [Codeblock](https://vscode.dev/github.com/Fuenfgeld/DMA2023TeamA/blob/7153666830d61fe6f05396bd51c63ce66c425775/Code/Data_Analysis.ipynb#C82:L1-L13) im Skript [Data_Analysis.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Data_Analysis.ipynb) ([Direktlink Google Colab](https://drive.google.com/file/d/1F0DytIrP1wFyX_VWXLF6XbpN0koFkzN4))_

Die Analyse der Ethnien weist auf ein Überwiegen von Patient:innen mit kaukasischem Hintergrund hin. Alle übrigen Ethnien werden unterrepräsentiert. 

![Ethnicity_Distribution](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Ergebnisse/Plots_EDA/04_ethnicity.png)

_Figure 2: Analyse der Ethnien der im Datensatz enthaltenen Patienten. Erstellt mithilfe von [seaborn v0.11.2](https://doi.org/10.21105/joss.03021) und [matplotlib v3.7.0](https://doi.org/10.5281/zenodo.7637593) im folgenden [Codeblock](https://vscode.dev/github.com/Fuenfgeld/DMA2023TeamA/blob/7153666830d61fe6f05396bd51c63ce66c425775/Code/Data_Analysis.ipynb#C86:L1-L13) im Skript [Data_Analysis.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Data_Analysis.ipynb) ([Direktlink Google Colab](https://drive.google.com/file/d/1F0DytIrP1wFyX_VWXLF6XbpN0koFkzN4))_

Auch ist die Gruppe der Patient:innen  mit der Diagnose Brustkrebs sehr klein (11 Patient:innen); der Großteil der Patient:innen hat keine im Datensatz definierte Diagnose.

![Diagnosis_Groups](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Ergebnisse/Plots_EDA/01_patients_by_diagnosis.png)

_Figure 3: Verteilung der definierten Diagnosegruppen (breast_cancer, other, none) der im Datensatz enthaltenen Patienten. Erstellt mithilfe von [seaborn v0.11.2](https://doi.org/10.21105/joss.03021) und [matplotlib v3.7.0](https://doi.org/10.5281/zenodo.7637593) im folgenden [Codeblock](https://vscode.dev/github.com/Fuenfgeld/DMA2023TeamA/blob/7153666830d61fe6f05396bd51c63ce66c425775/Code/Data_Analysis.ipynb#C79:L1-L13) im Skript [Data_Analysis.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Data_Analysis.ipynb) ([Direktlink Google Colab](https://drive.google.com/file/d/1F0DytIrP1wFyX_VWXLF6XbpN0koFkzN4))_
