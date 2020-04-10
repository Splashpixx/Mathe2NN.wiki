# Perzeptron

### Geschichte 

1958 publizierte Frank Rosenblatt das Perzeptron-Modell, das bis heute die Grundlage künstlicher neuronaler Netze darstellt 

## Einlagiges Perzeptron

### Perzeptron Modell
Ein einfaches Perzeptron verfügt über n Eingänge, mit jeweils einer Gewichtung w1, ...  , wi, zudem   
gibt es einen Ausgang o, alle 'werte' sind element der Seelen Zahlen  

![alt text](https://i.ibb.co/pvxRPct/Bildschirmfoto-2020-04-10-um-18-29-47.png)

Um die Ausgabe zu berechnen wird zunächst die Gerichtete Summe der angelegten eingabewerte gebildet:
![alt text](https://i.ibb.co/2NpXmMX/IMG-0108.jpg)

nachdem klein sigma bekannt ist kann man die Aktivierungsfunktion Phi bestimmen:
![alt text](https://i.ibb.co/qxyNh7y/IMG-0109.jpg) 

Das coole an Phi ist dass eine ganze Reihe an unterschiedlichen Funktionen eingesetzt werden können.  

### Layer

Für die Vernetzung der einzelnen Neuronen benötigt man verschiedene arten von Layer, davon gibt over all 3 verschiedene arten:
- Input Layer: Hat an sich keine Neuronen sondern trägt zur Netzeingabe bei (Vergleichbar mit dem Mittlehirn)
- Output Layer: Präsentiert die Netzausgabe
- Hidden-Layer: Verarbeitet den input 
![alt text](https://i.ibb.co/BsVT7rW/Bildschirmfoto-2020-04-10-um-18-40-53.png)

### Formale Notation

Als erstes bezieht wir die Menge der Neuronen (Auch units genannt)  
U = {u1, u2, ..., un}  

Entsprechend der unterschiedlichen Arten von Layern definieren wir zusätzlich  
- Ui = Menge der Eingabeneuronen
- Uh = Menge der Hidden Neurons
- Uo = Menge der Ausgabe Neuronen

Die Verbindungen zwischen den Neuronen werden in der Menge C (Connections) erfasst:  
C = {(i,j)|ui -> uj}  
dabei ist -> "vorwärts verbun- den mit"  
Als nächstes Def. wir Cj als die Menge der Neuronen, die Eingang von Uj sind:
Cj = {i|(i,j) element C}  
des Weiteren ist C^j die Menge der Neuronen die uj als Eingang haben:
C^j = {K|(j,k) element C } 
![alt text](https://i.ibb.co/ssq8204/IMG-F87-C33-C9-BE41-1-2.jpg)
 
### Gewichtung der einzelnen Perzeptronen
Die Informationen die ein Perzeptionen-Netz enthält, wird in form von Faktoren kodier.  
Dabei gibt es zwischen 2 Neuronen einen Faktor:
![alt text](https://i.ibb.co/Zxjvg04/Bildschirmfoto-2020-04-10-um-19-52-58.png)

jetzt können wir das zeug von vorhin umschreiben
![alt text](https://i.ibb.co/pJyMPYB/IMG-0112.jpg)

## Mehrlagiges Perzeptron

### Quellen

- https://de.wikipedia.org/wiki/Perzeptron
- https://de.wikipedia.org/wiki/Hebbsche_Lernregel
- https://www.cs.hs-rm.de/~panitz/prog3WS08/perceptron.pdf
- https://de.wikipedia.org/wiki/Satz_von_Mercer
- [Skript der TU Dresden](https://tu-dresden.de/ing/informatik/ti/vlsi/ressourcen/dateien/dateien_studium/dateien_lehstuhlseminar/vortraege_lehrstuhlseminar/lehrstuhlseminar_ws17_18/KNN_Knoefel_Praesentation.pdf?lang=de)