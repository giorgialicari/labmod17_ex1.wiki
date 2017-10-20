# Modellazione di un contenitore per il sapone
## Hotkeys essenziali
 *  F: vista front
* Alt+X: trasparenza
 *  W: move
 * R: scale
* Shift+X: creare loop/ring
 * X: cerca comando
 * extrude
* comando cap
* slice plane e slice
 * attach
 * edit poly modifier


# **1°step: inserimento immagine**
Creare un piano avente come **height** e **weith** le dimensioni relative all'immagine, in seguito importare l'immagine desiderata che favorisca la modellazione.
 
![](https://raw.githubusercontent.com/giorgialicari/labmod17_ex1/master/img/tutorial/1.PNG)

# **2°step: Inizio modellazione del corpo inferiore**
Partendo da un cono con dimensioni orientative in base all'immagine guida, inserire da _parameters_ pochi _rings_ e _loops_ di partenza. Digitare il comando **Alt+X** per conferire trasparenza all'oggetto di modo da lavorare meglio.
Nella _modifier list_, ricercare l'opzione **edit poly** per incominciare la modellazione.
Tramite il comando **move (W)** estrudere il _bordo_ inferiore lungo _l'asse x _, in seguito  ****scalare** (R)** lungo il _piano xy_ per ricreare la base curva e rientrante. Dopo aver selezionato il _bordo inferiore_, digitare il comando **cap** tramite il ricerca-comando **X** per creare una _faccia_ di chiusura per la base.

![](https://raw.githubusercontent.com/giorgialicari/labmod17_ex1/master/img/tutorial/2.PNG)

# **3°step: Inclinazione dell'oggetto**
Partendo dal basso, selezionare un singolo loop (**shift+doppio clic** su un singolo segmento) e spostare con comando** move** attivo verso sinistra rispetto ad _asse x_. **Scalare** gradualmente i singolo loop per ricreare
       le due diverse inclinazioni del contenitore sui due lati.
***
 `consiglio: inserire di volta in volta i loop a seconda della necessità`


![](https://raw.githubusercontent.com/giorgialicari/labmod17_ex1/master/img/tutorial/3.PNG)

# 4°step: Modellazione corpo superiore
**Creare** un _cilindro_ di base, **Scalare** rispetto a _piano xy_ del bordo superiore per ricreare la prima rientranza. 
    **Estrudere**, poi, rispetto all'_asse y_. (stesso procedimento per due volte).
    **Scalare** del bordo rispetto ai _3 assi x,y,z_ di modo da ricondursi ad un cono tagliato rovesciato.
Aggiungere loop **(shift+X)** in corrispondenza dei lati di modo da accentuarne la _spigolosità_.
      Digitare comando **cap** per creare il piano superiore.

 ![](https://raw.githubusercontent.com/giorgialicari/labmod17_ex1/master/img/tutorial/4.PNG)

## 5° step: Modellazione beccuccio
**Creare** un _cerchio_ accostabile ai due _loop_ presenti sul cono inclinato, creati orientativamente guardando l'altezza effettiva del beccuccio stesso sull'immagine. _Inclinare_ il cerchio tramite il comando **ruota** rispetto al _piano yz_. **Estrudere** il cerchio seguendo l'immagine, quindi **ruotare** rispetto al _piano xy_. **Sezionare** il _cilindro_ formatosi con un piano di taglio (**comandi slice plane e slice**) per ricreare il buco del beccuccio a forma di ellisse._Accostare_ gli oggetti con comando **move** e _unirli_ tramite il comando **attach**.

![](https://raw.githubusercontent.com/giorgialicari/labmod17_ex1/master/img/tutorial/5.PNG)
