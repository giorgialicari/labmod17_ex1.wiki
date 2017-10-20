# Modellazione di un contenitore per il sapone
## Hotkeys essenziali
 *  F: vista front
* Alt+X: trasparenza
 *  W: move
 * R: scale
 * X: cerca comando
 * F: vista front
 * extrude
* comando cap
 * attach
 * edit poly modifier


# **1°step: inserimento immagine**
Creare un piano avente come **height** e **weith** le dimensioni relative all'immagine, in seguito importare l'immagine desiderata che favorisce la modellazione
 
![](https://raw.githubusercontent.com/giorgialicari/labmod17_ex1/master/img/tutorial/1.PNG)

# **2°step: Inizio modellazione**
Partendo da un cono con dimensioni orientative in base all'immagine guida, inserire da _parameters_ pochi _rings_ e _loops_ di partenza. Digitare il comando **Alt+X** per conferire trasparenza all'oggetto di modo da lavorare meglio.
Nella _modifier list_, ricercare l'opzione **editable poly** per incominciare la modellazione.
Tramite il comando **move (W)** estrudere il _bordo_ inferiore lungo _l'asse x _, in seguito  ****scalare** (R)** lungo il _piano xy_ per ricreare la base curva e rientrante. Dopo aver selezionato il _bordo inferiore_, digitare il comando **cap** tramite il ricerca comando **X** per creare una _faccia_ di chiusura per la base.

![](https://raw.githubusercontent.com/giorgialicari/labmod17_ex1/master/img/tutorial/2.PNG)

# **3°step: Inclinazione dell'oggetto**
Partendo dal basso, selezionare un singolo loop (**shift+doppio clic** su un singolo segmento) e spostare con comando _move_ attivo verso sinistra rispetto ad _asse x_. **Scalare** gradualmente i singolo loop per ricreare
       le due diverse inclinazioni del contenitore sui due lati.
 `consiglio: inserire di volta in volta i loop a seconda della necessità`


![](https://raw.githubusercontent.com/giorgialicari/labmod17_ex1/master/img/tutorial/3.PNG)

## Modellazione corpo superiore 
4°step: Creazione cilindro di base. Scalatura rispetto a piano xy del bordo superiore per ricreare la prima rientranza. 
        Estrusione rispetto all'asse y. (stesso procedimento per due volte).
        Scalatura del bordo rispetto ai 3 assi di modo da ricondursi ad un cono tagliato rovesciato.
Aggiunta di loop in corrispondenza dei lati di modo da accentuarne la spigolosità.
        Creazione del piano superiore con comando "cap".
![](https://raw.githubusercontent.com/giorgialicari/labmod17_ex1/master/img/tutorial/4.PNG)

## Modellazione beccuccio
5° step: Accostamento di un cerchio inclinato al cono inclinato. 
        Estrusione del cerchio su piani diversi.
        Sezione del cilindro formatosi con un piano di taglio per ricreare il buco del beccuccio a forma di ellisse.
        Unione degli oggetti disegnati tramite il comando "attach".
![](https://raw.githubusercontent.com/giorgialicari/labmod17_ex1/master/img/tutorial/5.PNG)
