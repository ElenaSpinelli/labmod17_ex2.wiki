# Modellazione digitale della vite numero 118331 IKEA
Creare una spring, regolare i valori Height (es. 20), Diameter (es. 10), Turns (es. 6) secondo le proprie necessità, portare il valore di seg/turn a 6, quello di sides a 4 e quello regolare diameter in base alle proprie esigenze (es. 1,5). Convertire l'oggetto in Editable Poly

![](https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex2/master/img/tutorial/vite_no_118331/1.PNG)
Selezionare con Edges tutti gli spigoli interni come nella foto ed eliminarli

![](https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex2/master/img/tutorial/vite_no_118331/2.PNG)
Selezionare gli spigoli mostrati in foto e cliccare sul comando Bridge

![](https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex2/master/img/tutorial/vite_no_118331/3.PNG)
Selezionare ora gli spigoli interni e fare nuovamente bridge

![](https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex2/master/img/tutorial/vite_no_118331/4.PNG)
Selezionare ora gli spigoli più in basso dell' oggetto come in foto, estruderli verso il basso e successivamente allinearli suull'asse z

![](https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex2/master/img/tutorial/vite_no_118331/5.PNG)
Selezionare la faccia come in foto ed eliminarla...

![](https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex2/master/img/tutorial/vite_no_118331/6.PNG)
... dopodichè con edges>>insert_vertex creare tre vertici come in  foto

![](https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex2/master/img/tutorial/vite_no_118331/7.PNG)
Estrudere i due edges modtrati nell foto  e dopo..

![](https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex2/master/img/tutorial/vite_no_118331/8.PNG)
...e collegarli ai tre vertici prima creati tramite il comando "target weld". A questo punto selezionare gli edges intorno e applicare il coomando bridge per ottenere il risultato della foto. 

Ripetere il procedimento per la parte superiore della vite.
A questo punto, selezionare il border superiore della vite ed estruderlo tenendo Shift premuto, mentre si usa il comando "scala lungo i pianixy" (scalare per ingrandire) e successivamente estrudere (per tre volte come nella seguente foto), tenendo Shift premuto, muovendo il bordo lungo l'asse z (in verso positivo all'asse)

![](https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex2/master/img/tutorial/vite_no_118331/9.PNG)
Così facendo dovreste ottenere il risultato in foto.

![](https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex2/master/img/tutorial/vite_no_118331/12.PNG)
A questo punto estrudere nuovamente il bordo scalandolo per farlo tornare allo spessore originale, estruderlo verso l'alto, allargare nuovamente con Shift+scala, estruderlo di nuovo verso l'alto e restringerlo (nuovamente) di poco con Shift+scala. (Basatevi su voto sopra) 

![](https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex2/master/img/tutorial/vite_no_118331/10.PNG)
Selezionate ora 4 dei rettangoli che costituiscono la parte centrale della vite (non adiacenti) come in foto ee eliminateli

![](https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex2/master/img/tutorial/vite_no_118331/11.PNG)
selezionate i bordi che si sono così creati e, mettendo il sistema di riferimento su "local" estrudete i bordi verso l'interno della vite e doi cliccate su "cap"

![](https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex2/master/img/tutorial/vite_no_118331/13.PNG)
Curate ora la testa della vite e collegate due spigoli opposti

![](https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex2/master/img/tutorial/vite_no_118331/14.PNG)
selezionate poi i bordi che si sono formati e cliccate sul comando "cap". Inserite poi quattro vertici  sui due spigoli al centro in modo da formare i vertici di un ipotetico quadrato centrale

![](https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex2/master/img/tutorial/vite_no_118331/15.PNG)
collegate poi i vertici centrali al bordo ottagonale come in foto e successivamente ..

![](https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex2/master/img/tutorial/vite_no_118331/16.PNG)
..eliminare i cinque quadrati centrali

![](https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex2/master/img/tutorial/vite_no_118331/17.PNG)
Estrudete poi il bordo così creato verso il basso (sistema di riferimento su view) e collegate con bridge gli spigoli in modo da riformare i cinque quadrati.

![](https://raw.githubusercontent.com/ElenaSpinelli/labmod17_ex2/master/img/tutorial/vite_no_118331/18.PNG)
La vostra vite è così finita!