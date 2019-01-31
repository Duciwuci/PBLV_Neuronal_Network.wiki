# Messdatenvariation

In dieser Analyse wird das Verhältnis der Anzahl von Sensoren auf die Anzahl an Dimensionen untersucht. Als Vergleichsmaß wird die Kostenfunktion im Lauf des Trainings verwendet.

Ein erste Analyse ergibt folgendes Ergebnis:
**Fixe Anzahl an Sensoren**   
*Parameter:*  

| Name | Wert |  
| --------- | ------ |  
| Anzahl Dimensionen | div. |  
| Anzahl Sensoren    | 5 |
| Trainingsdaten | 10000 |
| Epochen | 5 |

![image](https://github.com/Duciwuci/PBLV_Neuronal_Network/blob/master/wiki/Loss_sensors5_dimVariable.JPG)  
Es ist zu beobachten, dass die erste Epoche den größen Lerneffekt hat. Danach ist nur eine sehr geringe Verbesserung in der Schätzgenauigkeit zu erkennen. Die erhöhte Ungenauigkeit am Anfang, welche proportional zur Anzahl an Dimensionen größer ist, lässt sich dadurch erklären, dass es pro Dimension mehr mögliche Schnittpunkte gibt und dadurch die Lerngenauigkeit verschlechtert wird.  
Der größte Unterschied allerdings ist, dass  sich die Ungenauigkeit bei fester Sensorzahl und steigender Dimension um einen nahezu gleichmäßigen Offset erhöht.  

**Proportionaler Anstieg an Sensoren**  
Wird die Anzahl der Sensoren jeweils auf die gleiche Anzahl an Dimensionen erhöht, so lässt sich folgendes Ergebnis beobachten:  
![image](https://github.com/Duciwuci/PBLV_Neuronal_Network/blob/master/wiki/Loss_sensorsVariable_dimVariable.JPG) 

Bei doppeltem Anstieg an Sensoren:  
![image](https://github.com/Duciwuci/PBLV_Neuronal_Network/blob/master/wiki/Loss_sensorsVariableDouble_dimVariable.JPG)   

Bei quadratischem Anstieg an Sensoren:  
![image](https://github.com/Duciwuci/PBLV_Neuronal_Network/blob/master/wiki/Loss_sensorsVariableQuadr_dimVariable.JPG)  
  
Es ist zu beobachten, dass der Lerneffekt bei linearem Anstieg an Sensoren im Bezug auf die Epochenzahl deutlich effektiver ist als bei einer fixen Sensorzahl. Desweiteren wird die Lerngenauigkeit verbessert.  
Bei quadratischem Anstieg an Sensoren lässt sich der Abstandswert schon so genau erlernen, dass alle weiteren Epochen keinen deutlichen Mehrwehrt erbringen.

**Erhöhung der Epochen**  
Das folgende Beispiel zeigt bei linearem Anstieg an Sensoren den Effekt der Erhöhung der Epochenzahl.  
![image](https://github.com/Duciwuci/PBLV_Neuronal_Network/blob/master/wiki/Loss_sensorsVariable_dimVariable_epochsDouble.JPG)  
Es ist zu sehen, dass kein deutlich verbesserter Effekt erzielt wird. lediglich bei einer hohen Anzahl an Dimensionen erhöht sich vermehrt die Genauigkeit.

**Fazit:**  
*Die Kostenfunktion besitzt die Form einer Hyperbel.  
Durch die Erhöhung der Anzahl der Sensoren werden  weniger Epochen benötigt um eine bestimmte Genauigkeit zu erzielen.
Der Abstand der Hyperbel zum Nullpunkt wird dadurch verringert.  
  
Die Anzahl der Sensoren mindestens in etwa der der Dimensionen entsprechen, da die Lerngenauigkeit sonst  stark darunter leidet.  
Die Epochenzahl hat aufgrund der Form der Hyperbel wenig Effekt.*
