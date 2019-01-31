# Qualitätsanalyse

* Analyse von kleinen Feed-Forward-Netzen bis zu großen Feed-Forward-Netzen
* Qualitätsanalyse der Netze
* Veranschaulichung der Graphen
* Einschätzung der Cases

## Analyse
Folgende Tests werden mit 25 Epochen trainiert.

### 1 Layer & 8 Neurons
Mit einem kleinem Netz von einem Hidden Layer der Größe 8 bekommt man sehr einseitig gute Auswertungen.
Loss Funktion:
![](https://github.com/Duciwuci/PBLV_Neuronal_Network/blob/master/wiki/Layer%20size%20variable/1-8/Screen%20Shot%202019-01-31%20at%2009.45.16.png)
Gut erkennbar ist, dass die x-loss gar nicht mehr abnimmt.
y-prediction:
![](https://github.com/Duciwuci/PBLV_Neuronal_Network/blob/master/wiki/Layer%20size%20variable/1-8/Screen%20Shot%202019-01-31%20at%2009.45.52.png)
Auch die y-prediction ist relativ ungenau.

### 1 Layer & 32 Neurons
Loss Funktion:
![](https://github.com/Duciwuci/PBLV_Neuronal_Network/blob/master/wiki/Layer%20size%20variable/1-32/Screen%20Shot%202019-01-31%20at%2009.47.35.png)
Diese Auswertung ist auf den ersten Blick besser, allerdings erkennt man auch hier, dass die losses hier in den ersten Epochen konstant sind. Bei einer Größe von 32 auf einem Layer braucht das Neuronale Netz länger zum lernen.
![](https://github.com/Duciwuci/PBLV_Neuronal_Network/blob/master/wiki/Layer%20size%20variable/1-32/Screen%20Shot%202019-01-31%20at%2009.48.06.png)
Am Beispiel von y sind die predictions am Test durch den schwierigen Lernprozess schlecht bis falsch.
![](https://github.com/Duciwuci/PBLV_Neuronal_Network/blob/master/wiki/Layer%20size%20variable/1-32/Screen%20Shot%202019-01-31%20at%2009.48.02.png)
allerdings predicted er hier beide Variablen und nicht wie vorherigen Beispiel nur eines der beiden.

### 2 Layer & 32 Neurons
Da die Größe von 32 nur leichte Verbesserungen auf einem Layer vorweist, wird im Folgendem die Layerzahl erhöht.
Loss Funktion:
![](https://github.com/Duciwuci/PBLV_Neuronal_Network/blob/master/wiki/Layer%20size%20variable/2-32/Screen%20Shot%202019-01-31%20at%2010.01.32.png)
Hier erkennt man einen besseren Lernprozess des Neuronalen Netzes.
![](https://github.com/Duciwuci/PBLV_Neuronal_Network/blob/master/wiki/Layer%20size%20variable/2-32/Screen%20Shot%202019-01-31%20at%2010.02.01.png)
![](https://github.com/Duciwuci/PBLV_Neuronal_Network/blob/master/wiki/Layer%20size%20variable/2-32/Screen%20Shot%202019-01-31%20at%2010.01.57.png)
Die Predictions sind nicht mehr so verstreut, allerdings sind sie auch nicht deutlich besser.
![](https://github.com/Duciwuci/PBLV_Neuronal_Network/blob/master/wiki/Layer%20size%20variable/2-32/Screen%20Shot%202019-01-31%20at%2010.02.06.png)
Auch die Punkteverteilung im insgesamten mangelt es an der Prediction der Punkte an den Rändern.


### 2 Layers & 64 Neurons
Erhöht man die Zahl der Layergrößen weiter, erkennt man nun eine klassische Lernkurve.
![](https://github.com/Duciwuci/PBLV_Neuronal_Network/blob/master/wiki/Layer%20size%20variable/2-64/Screen%20Shot%202019-01-31%20at%2009.55.28.png)
Die losses konvergieren hier gegen 0, durch welche man nun eine gute Evaluierung erwarten kann.
![](https://github.com/Duciwuci/PBLV_Neuronal_Network/blob/master/wiki/Layer%20size%20variable/2-64/Screen%20Shot%202019-01-31%20at%2009.55.03.png)
![](https://github.com/Duciwuci/PBLV_Neuronal_Network/blob/master/wiki/Layer%20size%20variable/2-64/Screen%20Shot%202019-01-31%20at%2009.55.07.png)
Die Predictions sind deutlich näher am Erwartungswert.
![](https://github.com/Duciwuci/PBLV_Neuronal_Network/blob/master/wiki/Layer%20size%20variable/2-64/Screen%20Shot%202019-01-31%20at%2009.54.59.png)
Die Randpunkte können besser geschätzt werden.


### 2 Layers & 500 Neurons
![](https://github.com/Duciwuci/PBLV_Neuronal_Network/blob/master/wiki/Layer%20size%20variable/2-500/Screen%20Shot%202019-01-31%20at%2009.56.56.png)
Die Loss Funktion ist hier deutlich besser dargestellt, denn die Ebene der Darstellung ist auf einem deutlich kleinerem Bereich. Bedeutet in diesem Fall, dass das Netz hier deutlich schneller gelernt hat. Auf Laufzeit der Epochen konvergiert auch dieser gegen 0.
![](https://github.com/Duciwuci/PBLV_Neuronal_Network/blob/master/wiki/Layer%20size%20variable/2-500/Screen%20Shot%202019-01-31%20at%2009.56.40.png)
![](https://github.com/Duciwuci/PBLV_Neuronal_Network/blob/master/wiki/Layer%20size%20variable/2-500/Screen%20Shot%202019-01-31%20at%2009.56.45.png)
![](https://github.com/Duciwuci/PBLV_Neuronal_Network/blob/master/wiki/Layer%20size%20variable/2-500/Screen%20Shot%202019-01-31%20at%2009.56.49.png)
Die Predictions sind nahezu genau mit einer gewissen Varianz geschätzt.

### Vergleich zu 3 Layers
Zum kurzen Anschneiden ein Vergleich der Lossfunktionen zwischen den vorherigen Beispielen, von 3 Layers & 128 Neurons und 3 Layers & 500 Neurons:
3 Layers & 128 Neurons
![](https://github.com/Duciwuci/PBLV_Neuronal_Network/blob/master/wiki/Layer%20size%20variable/3-128.png)
3 Layers & 500 Neurons
![](https://github.com/Duciwuci/PBLV_Neuronal_Network/blob/master/wiki/Layer%20size%20variable/3-500.png)

### Fazit
Wir erwarten hier einen output der Dimensionsgröße, in diesem Fall zwei. Mit einem Layer hat man Schwierigkeiten gesehen, diese zu predicten. bei einem kleinem Layer war es sogar wahrscheinlich, dass er nur einen output richtig predicten kann.

Mit zwei Layern waren die Auswertungen feingranularer, allerdings mit kleinen Layern immer noch ungenau.