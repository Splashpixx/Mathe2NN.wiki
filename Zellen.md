
## Backfed input Cell
Bietet einen Punkt, an dem Feedback absichtlich eingeführt wird

## Input Cell
Bietet einen Eingabepunkt und verwendet häufig eine [Identitätsaktivierungsfunktion](https://www.ai-united.de/aktivierungsfunktionen-neuronale-netze/) (Ausgabe = Eingabe)

## Noisy input Cell
Bietet einen Punkt, an dem pseudozufälliges rauschen eingeführt werden kann.

## Hidden Cell
Eine Zelle, die die Eingabe aller oder einen ausgewählten Bereich von Aktivierungsfunktionsausgaben der Zellen der unmittelbar vorhergehenden Schicht abschwächt.

## Probablistic Hidden Cell
Wendet eine radiale Basisfunktion auf die Differenz zwischen dem Testfall und dem Mittelwert der Zelle an

## Spiking Hidden Cell
Gepulste neuronale Netze (kurz: SNN, englisch: Spiking neural networks) sind eine Variante künstlicher neuronaler Netzwerke, die näher an biologischen neuronalen Netzen sind als beispielsweise das mehrlagige Perzeptron.
- Gepulste neuronale Netze können zur Modellierung biologischer neuronaler Netze verwendet werden.

## Output Cell
Stellt einen Ausgabepunkt bereit und wendet den Bereich (min und max) an.

## Match Input Output Cell
Wird in Auto-Encodern verwendet, um die Identitätsfunktion von Input zu Output zu konvergieren, normalerweise über einen verengten Datenpfad.

## Recurrent Cell | Memory Cell | Different Memory Cell
Wird in RNN-Designs wie wiederkehrenden künstlichen Netzwerken als Methode zum Anwenden des vorherigen Signalzustands verwendet, um die Konvergenz zu verbessern.

Ermöglicht im Gegensatz zur herkömmlichen rekurrenten neuron eine Art Erinnerung an frühere Erfahrungen: Ein Kurzzeitgedächtnis, das lange anhält.

## Kernel

## Convolution / Pool Layer
Der layer zerteilt ein bild in kleine Pixel Vektoren (24x24 -> 12x12 -> 8x8 -> 4x4)im fall eines RGB Bildes wird  es in 24x24x3 aufgeteilt.
Eine genauere Beschreibung gibt es beim [Convolutional Neural Network(CNN)](https://github.com/Splashpixx/Mathe2NN/wiki/Convolutional-Neural-Networks) 

## Quellen

- [Convolutional Neural Networks](https://towardsdatascience.com/a-comprehensive-guide-to-convolutional-neural-networks-the-eli5-way-3bd2b1164a53)


