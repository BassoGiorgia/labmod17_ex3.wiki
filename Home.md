# MODELLAZIONE DI UN LAVANDINO
## Forma
### Partendo da un parallelepipedo modello gli 8 vertici per creare una forma più allungata e stretta, fedele alla forma del lavandino, attraverso i comandi di sposta e scala.
https://github.com/BassoGiorgia/labmod17_ex3/blob/master/img/tutorial/1.jpg?raw=true
https://github.com/BassoGiorgia/labmod17_ex3/blob/master/img/tutorial/2.jpg?raw=true
### Ammorbidisco i lati, per creare forme più curve attraverso l'aggiunta di loop.
## Griglia
### Attraverso il comando swiftloop e lavorando su vertici, spigoli e facce, infittisco la griglia, per formare quel che sarà poi la concavità del lavandino.
https://github.com/BassoGiorgia/labmod17_ex3/blob/master/img/tutorial/3.jpg?raw=true
## Concavità
### Attraverso i comandi d sposta, selezionando i vertici, creo la concavità del lavandino, abbassando le 3 "fasce" di vertici. Un dettaglio è nel mettere sullo stesso piano (Y) i vertici delle facce sul lato vicino al rubinetto, e questo è reso possibile dal comando "Make planar Y".
https://github.com/BassoGiorgia/labmod17_ex3/blob/master/img/tutorial/4.jpg?raw=true
## Scarichi
### Prendendo 2 cilindri a 8 facce, ed eliminando tutte le facce ada eccezione di quella superiore, ottengo una faccia che sarà la base per lo scarico. Posiziono le facce(ottagoni) sulle superfici adatte, e attraverso il comando attach, le attacco al lavandino.Cancellando le facce che vanno sopra li ottagoni, ricollego tramite bride, i bordi del lavabo ai bordi degli ottagoni. attraverso il comando extrude, estrudo verso il basso a creare un tubo. Aggiungo loop per definire meglio la struttura.
https://github.com/BassoGiorgia/labmod17_ex3/blob/master/img/tutorial/5.jpg?raw=true
