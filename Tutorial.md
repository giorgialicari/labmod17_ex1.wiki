# Modellazione di un contenitore per il sapone
## Hotkeys essenziali
 *  F: vista front
* Alt+X: trasparenza
 *  W: move
 * R: scale
* Shift+X: creare loop/ring
 * X: cerca comando
 * F: vista front
 * extrude
* comando cap
* slice plane e slice
 * attach
 * edit poly modifier


# **1°step: inserimento immagine**
Creare un piano avente come **height** e **weith** le dimensioni relative all'immagine, in seguito importare l'immagine desiderata che favorisce la modellazione
 
![](https://raw.githubusercontent.com/giorgialicari/labmod17_ex1/master/img/tutorial/1.PNG)

# **2°step: Inizio modellazione del corpo inferiore**
Partendo da un cono con dimensioni orientative in base all'immagine guida, inserire da _parameters_ pochi _rings_ e _loops_ di partenza. Digitare il comando **Alt+X** per conferire trasparenza all'oggetto di modo da lavorare meglio.
Nella _modifier list_, ricercare l'opzione **editable poly** per incominciare la modellazione.
Tramite il comando **move (W)** estrudere il _bordo_ inferiore lungo _l'asse x _, in seguito  ****scalare** (R)** lungo il _piano xy_ per ricreare la base curva e rientrante. Dopo aver selezionato il _bordo inferiore_, digitare il comando **cap** tramite il ricerca comando **X** per creare una _faccia_ di chiusura per la base.

![](https://raw.githubusercontent.com/giorgialicari/labmod17_ex1/master/img/tutorial/2.PNG)

# **3°step: Inclinazione dell'oggetto**
Partendo dal basso, selezionare un singolo loop (**shift+doppio clic** su un singolo segmento) e spostare con comando _move_ attivo verso sinistra rispetto ad _asse x_. **Scalare** gradualmente i singolo loop per ricreare
       le due diverse inclinazioni del contenitore sui due lati.
***
 `consiglio: inserire di volta in volta i loop a seconda della necessità`


![](https://raw.githubusercontent.com/giorgialicari/labmod17_ex1/master/img/tutorial/3.PNG)

# 4°step: Modellazione corpo superiore
Creare un cilindro di base, _Scalare_ rispetto a _piano xy_ del _bordo superiore _per ricreare la prima rientranza. 
     _Estrudere__,poi, rispetto all'asse y. (stesso procedimento per due volte).
        _Scalare_ del bordo rispetto ai _3 assi_ di modo da ricondursi ad un cono tagliato rovesciato.
Aggiungere loop **(shift+X)** in corrispondenza dei lati di modo da accentuarne la _spigolosità_.
      Creare il piano superiore con comando "cap".

![](https://raw.githubusercontent.com/giorgialicari/labmod17_ex1/master/img/tutorial/4.PNG)

## Modellazione beccuccio
: creare un cerchio accostabile ai due loop presenti sul cono inclinato, creati orientativamente guardando l'altezza effettiva del beccuccio stesso sull'immagine. _Inclinare_ il cerchio tramite il comando** ruota ** rispetto al _piano yz_.
     _   Estrudere_ il cerchio seguendo l'immagine, quindi _inclinare_ rispetto al _piano xy_.
     _   Sezionare _il cilindro formatosi con un piano di taglio (**comandi slice plane e slice**) per ricreare il buco del beccuccio a forma di ellisse.
        _Accostare_ gli oggetti e _unire_ gli oggetti disegnati tramite il comando "attach".

![](https://raw.githubusercontent.com/giorgialicari/labmod17_ex1/master/img/tutorial/5.PNG)
