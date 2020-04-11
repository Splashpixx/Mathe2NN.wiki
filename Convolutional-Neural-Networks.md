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
  




## Quellen

- https://towardsdatascience.com/a-comprehensive-guide-to-convolutional-neural-networks-the-eli5-way-3bd2b1164a53
- https://de.wikipedia.org/wiki/Convolutional_Neural_Network