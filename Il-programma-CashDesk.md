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

![](https://github.com/steluis/cashdesk/blob/master/Immagini/issyssmall.jpg)

Potete anche inserire delle note a fianco di ogni piatto mentre spuntando la voce _Per asporto_ comparirà la scritta ASPORTO sullo scontrino.  
Riempendo il campo _Importo ricevuto_ nella finestra di conferma emissione scontrino sarà anche visualizzato il resto da dare al cliente.  

Se la stampa è andata a buon fine significa che le stampanti sono state installate correttamente e siete già a buon punto. Potete passare al paragrafo successivo per l'aggiornamento dell'elenco dei piatti e altri setup.

# Impostazioni  
Selezionando la voce _Impostazioni_ del gruppo SETUP nel menu principale, avrete accesso alla pagina seguente.

![](https://github.com/steluis/cashdesk/blob/master/Immagini/setupimpostazioni1.png)

La parte in alto di questa sezione consente di inserire o rimuovere i piatti disponibili. Per rimuovere un piatto premere il pulsante con la croce, mentre per inserirlo posizionarsi sulla riga al di sotto della quale inserire il nuovo piatto e premere il pulsante con la freccia Blu.  
Il significato dei campi **Descrizione** e **Importo** è ovvio, mentre il campo **Posizione** può assumere i valori _Alto_ o _Basso_. Se un piatto ha il campo **Posizione** impostato al valore _Alto_ allora comparirà nel primo subtotale, se invece ha il campo **Posizione** impostato al valore _Basso_ allora comparirà nel secondo subtotale dello scontrino.  
Questa suddivisione trova la sua utilità ad esempio se cucina e bar sono divisi. Attenzione che se uno scontrino contiene SOLO piatti che stanno nella posizione _Basso_ (quindi BAR) non uscirà in cucina ma solo in cassa in quanto non contiene piatti che può preparare la cucina.  
Facciamo un esempio tanto per chiarire:  
se una persona ordina un caffè e niente altro, lo scontrino esce solo in cassa perché si presuppone che il singolo caffé sia preparato non dalla cucina ma dal bar. Il cliente va con lo scontrino in zona bar e si fa dare il caffé.  
Se per voi questa distinzione non ha utilità e vi va bene che tutti gli scontrini vengano stampati sia in bar che in cucina allora lasciato il campo **Posizione** al valore _Alto_ per tutti i piatti.  

La colonna **Tipo** permette di definire la tipologia di piatto (primo, secondo, contorno, ....) ed ha solo fini statistici che troverete nei report finali.  

Infine togliete la spunta dalla colonna **Disponibile** se volete che il piatto compaia nella lista ma sia disabilitato e quindi non ordinabile. Utile ad esempio se un piatto è terminato ma non volete toglierlo dalla lista perché potrebbe tornare disponibile a breve.  

Terminato l'aggiornamento del listino piatti passiamo alla parte in basso delle Impostazioni.  

![](https://github.com/steluis/cashdesk/blob/master/Immagini/setupimpostazioni2.png)

Mettete la spunta su **Azzera numero scontrino** se volete che gli scontrini ripartano da 1.  
Se per qualche ragione volete disabilitare l'uscita degli scontrini dalla stampante in cucina (ad esempio per fare delle prove o perché nella vostra organizzazione una stampante è sufficiente o per qualsiasi altro motivo) allora togliete la spunta dalla voce **Abilita stampante cucina**.  
Scrivete nel campo **Intestazione** qualsiasi testo che volete fare apparire sotto al logo.  

Passiamo ora alla definizione del logo. Nel menu a tendina compaiono i nomi dei logo che sono già nella directory _/home/pi/public_html/cashdesk/logos_, se è la prima volta che utilizzate il programma vedrete solo gli esempi pre caricati. Premete il pulsante Sfoglia... e selezionate dal vostro supporto il file immagine da utilizzare come logo quindi premete il pulsante Carica. Tornate al menu a tendina e a questo punto il file comparirà nella lista, selezionatelo e premete il tasto CONFERMA. Dovreste ora vederlo in piccolo a fianco del pulsante Carica.  


# Menu Carica/Salva archivio
Questa funzionalità, che sta nel gruppo SETUP, consente di salvare il listino dei piatti con i relativi prezzi e gli altri parametri impostati. Utile per salvare i dati di un evento e riprenderli la volta successiva che lo stesso evento si ripropone, senza dover ogni volta riscrivere tutto il listino. Date un nome  epremete il pulsante Salva.  
Una volta salvato l'archivio è disponibile tra quelli selezionabili nel menu a tendina per essere ricaricato all'occorrenza.  

![](https://github.com/steluis/cashdesk/blob/master/Immagini/CaricaSalvaArchivi.png)


# Funzione Annulla Scontrino  
Selezionando la voce Annulla scontrino nel gruppo FUNZIONI del menu proncipale si accede ad una schermata nella quale, inserendo il numero di uno scontrino già emesso, è possibile inviare un messaggio in cucina per annullare la richiesta.

![](https://github.com/steluis/cashdesk/blob/master/Immagini/AnnullaScontrino.png)
  
Lo scontrino sarà anche marcato come "annullato" nel database e quindi non conteggiato tra le statistiche dei piatti venduti.

![](https://github.com/steluis/cashdesk/blob/master/Immagini/Annulla18.jpg)

# Funzione Ristampa Scontrino  
Può tornare utile dover ristampare uno scontrino, ad esempio se la carta è finita o si è verificato qualche problema che ha impedito la normale procedura di stampa.  

![](https://github.com/steluis/cashdesk/blob/master/Immagini/RistampaScontrino.png)

Selezionare dal menu a tendina lo scontrino che si desidera ristampare e mettere la spunta sulla stamante attraverso la quale dovrà uscire.  
ATTENZIONE: gli scontrini per stampanti POS vengono salvati con il formato _nn_gg-mm-aaaa_ dove  
nn è il numero dello scontrino;  
gg il giorno  
mm il mese  
aaaa l'anno  
Ad esempio _10_24.12.2018_ è lo scontrino n.12 emesso il 24/12/2018.  
Invece gli scontrini generati per le stampanti di sistema (inkjet, laser, ...) sono dei normali pdf e vengono salvati con il nome formattato come: scontrinoNN_A5.pdf  
dove NN è il numero dello scontrino.  
Premere il pusante STAMPA è lo scontrino selezionato verrà ristampato nella stampante o nelle stampanti scelte.

# Report finale
Selezionando _Report Finale_ dal menu principale nel gruppo FUNZIONI si otterrà la seguente schermata.  

![](https://github.com/steluis/cashdesk/blob/master/Immagini/ReportFinale.png)

Impostare le date iniziale e finale quindi premere il pulsante Produzione Rapporto.  
Verrà generato un file PDF contenente informazioni sul numero di coperti, piatti prodotti, ricavo ecc.  

![](https://github.com/steluis/cashdesk/blob/master/Immagini/EsempioReport.png)

