# Analyse
Im folgenden wird das erstellte neuronale Netz auf verschiedene Szenarien untersucht, um das Verständnis und den Einfluss verschiedener Parameter zu verstehen.  
  
* Es wird immer im Koordinatensystem (0, 0) bis (1, 1) analysiert.
* Die Sensoren und Datenpunkte werden zufällig innerhalb des Koordinatensystems generiert
* Alle Netzattribute, sofern nicht anders genannt, bleiben identisch.
* Alle weiteren Analysen sind Abwandlungen des folgenden Beispiels. 

**Netzattribute**

| Name | Wert |  
| --------- | ------ |  
| Optimierer | Adam |
| Kostenfunktion | mean squared error |
| Architektur | Feedworward |
| Hidden Layer | 2 |
| Neuronen pro hidden Layer | 64 |
| Aktivierungsfunktionen für jeden hidden Layer | relU |
| Aktivierungsfunktion für Output | sigmoid | 

**Parameter**  

| Name | Wert |  
| --------- | ------ |  
| Anzahl Dimensionen | 2 |  
| Anzahl Sensoren    | 4 |
| Trainingsdaten | 10000 |
| Epochen | 5 |
| Testdaten | 100 |
  
**Ergebnis**  
Loss: 0.0010932756057  
  
![](https://github.com/Duciwuci/PBLV_Neuronal_Network/blob/master/wiki/Analyse_Testdata_xy.JPG)
![](https://github.com/Duciwuci/PBLV_Neuronal_Network/blob/master/wiki/Analyse_Testdata_scatter.JPG)

Zur Verdeutlichung der Abweichungen der Werte an den Extremen, können diese auch mit "Mengen" abgebildet werden.

![](https://github.com/Duciwuci/PBLV_Neuronal_Network/blob/master/wiki/Screen%20Shot%202019-01-30%20at%2014.48.34.png)

Die Äquivalenz der Trainings- und Testdaten (Auswertungen in reLU):
![](https://github.com/Duciwuci/PBLV_Neuronal_Network/blob/master/wiki/Screen%20Shot%202019-01-30%20at%2014.49.10.png)
![](https://github.com/Duciwuci/PBLV_Neuronal_Network/blob/master/wiki/Screen%20Shot%202019-01-30%20at%2014.49.17.png)

