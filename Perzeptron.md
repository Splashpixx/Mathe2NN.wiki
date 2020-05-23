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

###  Propagation
Mit Propagation meint man dass man das netz Testet, also vom input layer über den hin layer bis zum Output layer  
Die Propagation kann man in 4 schritte aufteilen

1. Eingabe wird in den Input-Layer kopiert
2. Für jeden Hidden-Layer wird beginnend mit dem ersten, für jedes enthaltene Neuron mit der Vorschrift aus die Ausgabe bestimmt. Dabei dient die Ausgabe der berechneten Schicht als Eingabe der nächsten Schicht
3. Es wird für jedes Neuron im Output- Layer mit die Ausgabe bestimmt. Die Eingaben für die Berechnung sind entweder die berechnete Ausgabe des letzten Hidden-Layers, oder in einem einschichtigen Perzeptron die Werte des Input-Layers
4. Zuletzt kann die Netzausgabe am Output-Layer abgelesen werden.

## Und wie lernt das netz jetzt ?
Das Lernen in einem Perzeptron-Netz geschieht über die Manipulation der Gewichtungenmatrix. Da eine willkürliche Belegung der einzelnen Gewichte mit Sicherheit kein befriedigendes Ergebnis verspricht, muss mit System vorgegangen werden.  

### Fehler
Der Fehler des Netzes quantifitiert die Abweichung der tatsächlichen Netzausgabe zu einer gewünschten oder erwarteten Netzausgabe, nachdem die zugehörige Eingabe durch das Netz propagiert wurde. Als klassische Abweichungs- oder Fehlerfunktion wird der quadratische Fehler SSE (Sum of Square Error ) eingesetzt.  
![alt text](https://i.ibb.co/6YCLym1/IMG-DA8-D14-D39-C8-E-1.jpg)  
wobei pi den erwarteten Wert für das Output-Neuron ui und oi dessen tatsächlichen Wert angibt.  
Da ein Perzeptron i.d.R. nicht nur eine, sondern mehrere Eingaben kennen soll, wird Fehlerfunktion etwas erweitert  
Dafür ist T die Menge der Trainingsdatensätze
- oi(t) meint den Wert des Ausgabe Neurons ui, nachdem der Datensatz durch das Netz propagiert wurde
- pi(t) meint den erwarteten output wert der output neurons ui nach propagation von t.
somit ergibt sich
![alt text](https://i.ibb.co/GQ0V8n0/SSEt.jpg)

Das Ziel des Lernens ist nun, Fehler zu minimieren, denn je geringer der Fehlerwert ist, desto ähnlicher ist die tatsächliche Netzausgabe der erwarteten Netzausgabe.
Bei Perzeptronen verwendet man einen angestrebten minimalen Fehler- wert, der als ξ(Xi) bezeichnet wird.
Das Netz wird dann solange mit der Trainingsmenge T trainiert bis gilt SSEt ≤ ξ

### Delta-Regel
Die Delta-Regel oder auch Perzeptron-Lernregel ist nur für einschichtige Perzeptronen definiert. Die Delta-Regel berechnet eine Veränderung von Gewichtungen anhand des Einflusses der an der Verbindung beteiligten Neuronen auf den Fehler. Die Gewichtungsänderungen ergeben sich wie folgt:
1. Eine Eingabe dessen Ausgabe bekannt ist wird  durch das netz propagiert
2. Für jedes Ausgabe-Neuron Uj wird δj (Delta) berechnet: δj = (pj - oj)
3. Die Gewichtungsänderung ∆wij für je- de Gewichtung ergibt sich nun aus: ∆wie = δj oi ε, 
dabei ist ε ∈ R die sogenannte Lernrate, welche die Intensität des Trainings angibt. Die Gewichtungsanpassung selbst geschieht letztendlich durch:
Wij^neu = Wij + ∆Wij

## Bias-Neuron
Ein Bias-Neuron ist kein Neuron im eigentlichen Sinne, sondern hat immer einen konstanten Wert und kann jedem Nicht-Output-Layer beigefügt werden.
Da- durch, dass ein Bias-Neuron immer kon- stant ist, aber trotzdem variable Gewich- tungen hat, fungiert es als dynamischer Schwellenwert und kann die Ausgabe dadurch positiv beeinflussen.
Bias-Neuroren haben keine Eingänge, kön- nen also nicht das Ziel einer Verbindung sein


\subsection{Propagation}
Mit Propagation meint man dass man das Netz Testet, also vom input layer über den hiddn layer bis zum Output layer  
Die Propagation kann man in 4 schritte aufteilen\\
\hfill\break
1. Eingabe wird in den Input-Layer kopiert\\
2. Für jeden Hidden-Layer wird beginnend mit dem ersten, für jedes enthaltene Neuron mit der Vorschrift aus die Ausgabe bestimmt. Dabei dient die Ausgabe der berechneten Schicht als Eingabe der nächsten Schicht\\
3. Es wird für jedes Neuron im Output- Layer mit die Ausgabe bestimmt. Die Eingaben für die Berechnung sind entweder die berechnete Ausgabe des letzten Hidden-Layers, oder in einem einschichtigen Perzeptron die Werte des Input-Layers\\
4. Zuletzt kann die Netzausgabe am Output-Layer abgelesen werden.\\


%EinzRegel
\subsection{Delta-Regel}
Die Delta-Regel oder auch Perzeptron-Lernregel ist nur für einschichtige Perzeptronen definiert. Die Delta-Regel berechnet eine Veränderung von Gewichtungen anhand des Einflusses der an der Verbindung beteiligten Neuronen auf den Fehler. Die Gewichtungsänderungen ergeben sich wie folgt:\\
1. Eine Eingabe dessen Ausgabe bekannt ist wird  durch das netz propagiert\\
2. Für jedes Ausgabe-Neuron \(U_j wird\) \(\delta_j\) berechnet: $\delta_j = (p_j - o_j) $\\
3. Die Gewichtungsänderung \(\Delta w_{ij}\) für jede Gewichtung ergibt sich nun aus: 
\( \Delta w_{ij} = \delta_j o_i \varepsilon \) 
dabei ist \(\varepsilon \in R\) die sogenannte Lernrate, welche die Intensität des Trainings angibt.\\
\hfill\break
Die Gewichtungsanpassung selbst geschieht letztendlich durch:
\[
W_{ij}^{neu} = W_{ij} + \Delta W_{ij}\mathbb{N}
\]

### Quellen

- https://de.wikipedia.org/wiki/Perzeptron
- https://de.wikipedia.org/wiki/Hebbsche_Lernregel
- https://www.cs.hs-rm.de/~panitz/prog3WS08/perceptron.pdf
- https://de.wikipedia.org/wiki/Satz_von_Mercer
- [Skript der TU Dresden](https://tu-dresden.de/ing/informatik/ti/vlsi/ressourcen/dateien/dateien_studium/dateien_lehstuhlseminar/vortraege_lehrstuhlseminar/lehrstuhlseminar_ws17_18/KNN_Knoefel_Praesentation.pdf?lang=de)