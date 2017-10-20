# Modellazione di un contenitore per il sapone
## Hotkeys essenziali
 *  F: vista front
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
Partendo da un cono con dimensioni orientative in base all'immagine guida, inserire da _parameters_ pochi _rings_ e _loops_ di partenza.  **estrudere** il _bordo_ inferiore, in seguito  **scalare** per ricreare la base curva e rientrante. Dopo aver selezionato il bordo inferiore, digitare il comando **cap** tramite il ricerca comando **X** per creare una _faccia_ di chiusura per la base.

![](https://raw.githubusercontent.com/giorgialicari/labmod17_ex1/master/img/tutorial/2.PNG)

3°step:Spostamento verso sinistra rispetto ad asse x e scalatura graduale dei loop inseriti di volta in volta per ricreare
       le due diverse inclinazioni del contenitore.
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
