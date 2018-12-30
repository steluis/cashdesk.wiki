# Introduzione
A questo punto avete installato il software sulla vostra scheda Raspberry PI, configurato le stampanti o quanto meno preso nota dei parametri quali indirizzo IP, Product ID e Vendor ID che vi serviranno successivamente.  
Il vostro Raspberry in questo momento è un web server, per accedere al programma CashDesk dovete aprire un browser e digitare l'indirizzo IP del Raspberry.  
D'ora in poi chiameremo PC client o semplicemente client la postazione che tramite il browser (explorer, firefox, opera, chrome, ...) accede al programma sul Raspberry.  
Chiameremo web server il Raspberry.  
Se volete potete utilizzare lo stesso Raspberry, il web server, come client. Aprite Chrome e digitate sulla barra indirizzi http://localhost.  
Se invece il client è un altro PC collegato nella stessa rete, aprite il browser del PC e accedete al web server digitando sulla barra degli indirizzi http://192.168.1.100 (o l'indirizzo da voi impostato qualora abbiate modificato quello di default).  

# Finestra di login
Se tutto è stato svolto correttamente vi si aprirà la finestra di login.

![](https://github.com/steluis/cashdesk/blob/master/Immagini/login.png)

Ci sono 3 utenti pre impostati, chiamati utente1, utente2 e utente3 con password uguale alla user id.
Nella stessa finestra potete scegliere la stampante sulla quale l'utente che si sta collegando dovrà stampare gli scontrini da lui generati. Al primo accesso non avete ancora impostato le stampanti pertanto per il momento lasciate perdere questa selezione. Premete Login per entrare.

# Schermata principale

![](https://github.com/steluis/cashdesk/blob/master/Immagini/schermataprincipale.png)

Nella schermata principale sono visibili:  
* In alto a fianco dell'icona del programma il nome dell'utente collegato e la stampante selezionata.  
* La barra di menu grigia con le voci Home (ritorno alla pagina principale), Sconnetti (per uscire) e Cambio Password per modificare la password dell'utente connesso.
* Il menu blu a sinistra le cui voci sono divise nei due gruppi FUNZIONI e SETUP.
* Infine nella parte centrale della schermata il messaggio di benvenuto con il nome dell'utente e il profilo. Da notare che al momento tutti gli utenti hanno profilo admin, questa opzione è stata introdotta nell'ottica di rendere disponibili in futuro funzioni diverse ad utenti con profili differenti.

Nota scontata ma doverosa: gli utenti del programma e il relativo profilo admin non hanno nulla a che vedere con gli utenti del sistema operativo.

# Menu Stampanti
Questa voce di menù, che sta sotto al gruppo SETUP, vi consente di definire le stampanti disponibili per gli operatori di cassa e quella che sarà invece la stampante in cucina.  
Selezionate la voce di menù e vi comparirà una schermata molto simile alla seguente.

![](https://github.com/steluis/cashdesk/blob/master/Immagini/setupstampanti.png)

Se avete installato l'immagine iso per Raspberry sono già presenti delle stampanti di default, che non sono quasi sicuramente quelle che avrete voi pertanto potete tranquillamente rimuoverle.  
Nel riquadro STAMPANTI DISPONIBILI premete sulla croce sotto la colonna Rimuovi per rimuovere la stampante.  
## Aggiunta di una stampante  
Guardate il riquadro AGGIUNGI STAMPANTE, nel memu a tendina sotto la colonna "Tipo o stampante" selezionate ESC-POS se quella che volete aggiungere è una stampante ESC/POS, oppure una delle stampanti tradizionali già configurate a sistema che dovrebbero comparirvi nel menu a tendina.  
Se selezionate una delle stampanti installate a sistema tutti gli altri campi si disabiliteranno, il formato della carta è di default A5 e vi resta solo da dare una nome a piacere alla stampante. Premete il pulsante Aggiungi ed avete finito.  
Se invece volete aggiungere una stampante ESC-POS dovrete specificare il tipo di connessione USB o Rete ethernet, nel caso scegliate Rete dovete indicare l'indirizzo IP della stampante mentre se la stampante è collegata allaporta USB del Raspberry dovete indicate i parametri Product ID e Vendor ID che si ricavano come spiegato in precedenza.  
Date infine un nome alla stampante e scegliete la dimensione della carta.  
Come ultimo parametro il tipo di codifica, questo serve per il riconoscimento delle lettere accentate e del simbolo euro (€). Varia a seconda del modello di stampante, se non conoscete il tipo di codifica sceglietene uno e verificate se funziona.  
Proseguite in maniera analoga per le altre stampanti da aggiungere.  
## Scelta della stampante in cucina  
Quando avete terminato di aggiungere le stampanti tornate a guardare il riquadro STAMPANTI DISPONIBILI, sotto la colonna Cucina selezionate quella che sarà posizionata in cucina e premete il tasto Imposta.  
Le stampanti sono finalmente configurate, è il momento di fare qualche prova di stampa.  

# Emissione degli scontrini  
Prima di aggiornare l'elenco dei piatti, è il caso di verificare se le stampanti funzionano correttamente.  
Come prima cosa scollegatevi dalla sessione di lavoro premendo la voce Sconnetti dal menu in alto. Quindi rifate il login ma stavolta selezionate la stampante che utilizzarete come stampante di cassa per l'operatore che sta facendo il login in questo momento.  
Scegliete la voce _Emetti scontrini_ nel gruppo FUNZIONI del menu di sinistra.  

![](https://github.com/steluis/cashdesk/blob/master/Immagini/emettiscontrini.png)

Selezionate per qualche piatto tra quelli elencati una quantità diversa da zero e premete il pulsante Stampa.  
Se tutto ha funzionato correttamente dovreste vedere uscire due scontrini, prima quello nella stampante di cassa e successivamente quello nella stampante di cucina. Saranno identici e riportaranno lo stesso numero progressivo.  

![](https://github.com/steluis/cashdesk/blob/master/Immagini/issyscontrino.jpg)

