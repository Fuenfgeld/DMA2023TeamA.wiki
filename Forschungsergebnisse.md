Dokumentation der Forschungsergebnisse

Zunächst wurde eine sog. EDA (=Explorative Data Analysis) durchgeführt, um sich mit den vorliegenden Daten vertraut zu machen. Es zeigt sich, dass im Datensatz 1019 Patienten (rows) enthalten sind, die durch insgesamt 14 Attribute (columns) beschrieben werden. Die Patienten teilen sich in drei Diagnosegruppen ein: die Patienten ohne eine Diagnose, die Patienten mit einer Brustkrebs-Diagnose und die Patienten, die irgendeine andere Diagnose (v.a. kardiovaskulärer Art) haben.
Die Beschreibung der Patienten erfolgt durch die folgenden Attribute:
* Patient (Patienten-Id)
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

In der weiteren Analyse zeigt sich dass v.a. Werte, die die Kosten für Medikamente beschreiben fehlen. Es sind hier lediglich 10% der Werte vorhanden. Auch die Kosten der Untersuchungen / Prozeduren, die der Patient selber tragen muss, lassen sich aus den angegebenen Attributen und Werten nicht berechnen.

Für die weitere Analyse des Datensatzes, die graphischen Darstellungen und die Machine Learning Modelle wird eine Kopie des Datensatzes angelegt, um die "Grunddaten" des notebooks zu sichern.

Bei der Analyse der Geschlechtsverteilung zeigt sich, dass eine ausgeglichene Verteilung zwischen weiblichen und männlichen Patienten vorliegt.
Die Analyse der Verteilung der Diagnosen zeigt sich, dass der größte Teil der Patienten keine Diagnose erhalten hat und nur ein sehr kleiner Bruchteil (ca. 20 Patienten) an Brustkrebs leiden. Die übrigen Patienten haben eine Diagnose erhalten, die aber nicht Brustkrebs ist.
Um zu sehen, ob das Patientenkollektiv einer normalen Bevölkerung der USA entspricht, wird auch eine Analyse der Verteilung der Ethnien durchgeführt. Es zeigt sich, dass due allermeisten Patienten kaukasischen Ursprungs sind und dass alle anderen Ethnien in dieser Studie unterrepräsentiert werden.

Es zeigt sich, dass Patienten mit Brustkrebs deutlich öfter einen Arzt aufsuchen, als Patienten mit keiner, oder einer anderen Diagnose. Und dass die Kosten, die der Patient selber tragen muss, also nicht von der Versicherung übernommen werden, bei Krebspatienten ebenfalls deutlich höher sind als bei allen anderen Patienten. Bei den Kosten für Medikamente lässt sich zwischen den Diagnosen kein eindeutiger Unterschied erkennen.

Die vorliegenden Daten werden auch genutzt um Machine Learning Modelle zu konstruieren.
Anhand der Kosten, die für die Patienten entstehen und die Anzahl der Arztbesuche soll auf die Diagnose der einzelnen Patienten geschlossen werden.

Als erstes Modell wird ein sog. Decision Tree versucht:
Nachdem alle NaN-Werte aus dem Datensatz entfernt wurden, bleiben 68 Trainings- und 30 Test-Datensätze übrig. Das Modell wird mit den Trainings-Datensätzen trainiert und es ergibt sich eine Accuracy von 87%. Bei genauerer Betrachtung erkennt man, dass von dem Modell keine Patienten mit Brustkrebs erkannt wurden. Das liegt daran, dass in den Trainingsdaten keine Patienten mit Brustkrebs enthalten waren (zufällige Aufteilung in Trainings-und Test-Daten) und der Algorithmus daher die Daten der Brustkrebspatienten nicht "lernen" konnte, und daher beim Test diese nicht erkannt hat.

Als ein weiteres Modell wird eine Logistische Regressions Analyse versucht:
Hier beträgt die Accuracy 0,97. In diesem Modell werden alle Brustkerbspatienten erkannt und nur ein Patient mit einer anderen Diagnose falsch eingeordnet. Die Aufteilung der Trainings- und Testdaten war in diesem Modell ausgeglichener und so konnte der Algorithmus die Patienten besser einordnen.

Insgesamt muss aber gesagt werden, dass das Patientenkollektiv zu klein ist und noch deutlich mehr Daten hinzugefügt werden müssen.


