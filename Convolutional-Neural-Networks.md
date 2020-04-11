# Convolutional Neural Networks

![alt text](https://miro.medium.com/max/2000/1*vkQ0hXDaQv57sALXAJquxA.jpeg)

### Computer Vision
Computer Vision ist ein Teilgebiet des Machine Learnings bei dem man versucht den Computer Objekte erkennen zu lassen, dabei hat sich ein bestimmter Algorithmus durchgesetzt und zwar der des Convolutional Neural Networks  (CNN/ConvNet)

## Wie funktioniert das ganze jetzt ? 
Nehmen wir an wir haben ein RGB Bild, die aufgabe des CNN ist jetzt dieses Bild in seine einzelnen layer zu unterteilen sodass es einfacher zu verarbeiten ist, gleichzeitig ist es aber wichtig dass keine Wichtigen Bilddaten verloren gehen 
![alt text](https://miro.medium.com/max/1000/1*15yDvGKV47a0nkf5qLKOOQ.png)  

### Convolution Layer
Unser Convolutional Layer (CL) benutzt jetzt ein Filter (Kernel) womit er das bild 'abscant' 
![](https://miro.medium.com/max/1000/1*GcI7G-JLAQiEoCON7xFbhg.gif)  
in dem Gif hat unser Kernel eine 3x3x1 Matrix die wiefolgt aussieht  
K =   
1 0 1  
0 1 0  
1 0 1  

Als Python Script würde das ganze so aussehen [Klick me](https://github.com/Splashpixx/Mathe2NN/blob/master/Programms/Python/ConvolutuonLayerExample.py)
  
### Pooling Layer

![](https://miro.medium.com/max/792/1*uoWYsCV5vBU8SHFPAPao-w.gif)
Ähnlich wie der Convolutional Layer verkleinert der Pooling layer die Größe des Objekts.  
Das passiert um die benötigte Rechenpower zu minimieren.   
Es gibt 2 Varianten wie der Pooling layer angewendet werdenkann
1. Max Pooling:
gibt den maximalen wert des Bildes wieder, gleichzeitig hat es auch noch eine Denoiseing Funktion
2. Average Pooling
gibt den Durchschnitts wert des Bildes wieder

over all Performt Max Pooling besser als Average Pooling
![alt text](https://miro.medium.com/max/1000/1*KQIEqhxzICU7thjaQBfPBQ.png)

## Fully Connected Layer (FC Layer)
![alt text](https://miro.medium.com/max/1400/1*kToStLowjokojIQ7pY2ynQ.jpeg)

Das Hinzufügen eines Fully Connected Layers ist eine günstige Methode zum Lernen nichtlinearer Kombinationen.  
Der Fully Connected Layer lernt in diesem Raum eine möglicherweise nichtlineare Funktion.


## Quellen

- https://towardsdatascience.com/a-comprehensive-guide-to-convolutional-neural-networks-the-eli5-way-3bd2b1164a53
- https://de.wikipedia.org/wiki/Convolutional_Neural_Network