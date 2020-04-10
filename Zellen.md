
## Backfed input Cell
Bietet einen Punkt, an dem Feedback absichtlich eingeführt wird

## Input Cell
Bietet einen Eingabepunkt und verwendet häufig eine [Identitätsaktivierungsfunktion](https://www.ai-united.de/aktivierungsfunktionen-neuronale-netze/) (Ausgabe = Eingabe)

## Noisy input Cell
Bietet einen Punkt, an dem pseudozufälliges, thermisches oder Quantenrauschen eingeführt werden kann.

## Hidden Cell
Eine Zelle, die die Eingabe aller oder einen ausgewählten Bereich von Aktivierungsfunktionsausgaben der Zellen der unmittelbar vorhergehenden Schicht abschwächt.

## Probablistic Hidden Cell
Wendet eine radiale Basisfunktion auf die Differenz zwischen dem Testfall und dem Mittelwert der Zelle an

## Spiking Hidden Cell
Verwendet ein Spiking-Aktivierungsmodell anstelle eines Perzeptronmodells, um eine genauere Simulation biologischer Neuronen auf Zellebene zu erreichen

## Output Cell
Stellt einen Ausgabepunkt bereit und wendet den Bereich (min und max) oder die Ordinalität (binär, Kategorieindex) an.

## Match Input Output Cell
Wird in Auto-Encodern verwendet, um die Identitätsfunktion von Netzwerkeingabe zu Netzwerkausgabe zu konvergieren, normalerweise über einen verengten Datenpfad, über den Features nach der Konvergenz extrahiert werden.

## Recurrent Cell
Wird in RNN-Designs wie wiederkehrenden künstlichen Netzwerken als Methode zum Anwenden des historischen Signalzustands verwendet, um die Konvergenz zu verbessern, wenn der Zeitbereich als wichtige Dimension des Lernens angegeben wird.

## Memory Cell
Wird in LSTM-Designs (Long Short Term Memory) als Methode zum Anwenden des historischen Signalzustands verwendet, um die Konvergenz zu verbessern, wenn der Zeitbereich als wichtige Dimension des Lernens angegeben wird.

## Different Memory Cell
Wird in GRU-Designs (Gated Recurrent Unit) als Methode zum Anwenden des historischen Signalzustands verwendet, um die Konvergenz zu verbessern, wenn der Zeitbereich als wichtige Dimension des Lernens angegeben wird.

## Kernel


## Convolution / Pool cell
- Übergibt das Ergebnis eines Faltungskerns multipliziert mit einem relativen Bereich der Zellen der unmittelbar vorhergehenden Schicht an die nächste Schicht

-Aggregiert (normalerweise arithmatisch) die Ergebnisse der Zellen einer Faltungsschicht
