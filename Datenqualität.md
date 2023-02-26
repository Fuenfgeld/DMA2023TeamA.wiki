# Informationen und Dokumentation zur Datenqualität

Wie bereits in [Datenausleitung und Datenaufbereitung](https://github.com/Fuenfgeld/DMA2023TeamA/wiki/Datenausleitung-und-Datenaufbereitung) erklärt wurde, wurden im Skript [Data_Analysis.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Code/Data_Analysis.ipynb) ([Direktlink Google Colab](https://drive.google.com/file/d/1F0DytIrP1wFyX_VWXLF6XbpN0koFkzN4)) doppelte Werte in Bezug auf die einzelnen Kostenposten entfernt und schließlich eine Analysetabelle ([patient_data](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Analyse/analysis_raw_data.csv)) erstellt, die jeweils nur einen Wert pro Attribut enthält.
Inhaltlich zeigt sich in der explorativen Datenanalyse (EDA) der Analysetabelle ([patient_data](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Daten/Analyse/analysis_raw_data.csv)) ein bezüglich des Geschlechts ausgewogener Datensatz. 

![Gender_Distribution](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Ergebnisse/Plots_EDA/02_gender_distribution.png)

Die Analyse der Ethnien weist auf ein Überwiegen von Patient:innen mit kaukasischem Hintergrund hin. Alle übrigen Ethnien werden unterrepräsentiert. 

![Ethnicity_Distribution](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Ergebnisse/Plots_EDA/04_ethnicity.png)

Auch ist die Gruppe der Patient:innen  mit der Diagnose Brustkrebs sehr klein (11 Patient:innen).

![Diagnosis_Groups](https://github.com/Fuenfgeld/DMA2023TeamA/blob/main/Ergebnisse/Plots_EDA/01_patients_by_diagnosis.png)

