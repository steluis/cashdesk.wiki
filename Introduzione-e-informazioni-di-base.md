# Introduzione
Cashdesk è nato come strumento di supporto per la gestione delle casse negli stand gastronomici. 
 
Con semplici modifiche è adattabile laddove sia necessario rilasciare delle ricevute numerate per gestire delle code di clienti in attesa.
Il software è scritto in PHP e Python pertanto è portabile in qualsiasi piattaforma con web server, in linea di principio può essere installato in qualsiasi PC con sistema operativo Linux. Tuttavia risulta più comodo ed immediato copiare l'immagine del sistema in una SD card per Raspberry ed avere così il tutto funzionante e già configurato in pochi secondi.

# Principio di funzionamento
La figura seguente riporta lo schema generale di connessione e funzionamento.
![](https://github.com/steluis/cashdesk/blob/master/Immagini/presentazione1.jpg)

1. Scheda Raspberry PI o PC con funzione di WebServer e software CashDesk;
2. Switch/Hub per la connessione di PC/Raspberry/Stampanti;
3. Una o più stampanti di cassa, connesse al WebServer via USB o in rete;
4. Uno o più PC in zona cassa facenti funzione di postazione operatore. Anche il WebServer può funzionare da postazione operatore basta collegarci un monitor, tastiera e mouse.
5. Una stampante in zona cucina che per questioni di distanza dalle postazioni di cassa e quindi dal Rspberry sarà connessa via rete;

Il principio generale di funzionamento è piuttosto semplice. 
Gli operatori in cassa ricevono le ordinazioni dei clienti che tramite interfaccia web vengono inserite a sistema. Il numero di operatori in cassa è illimitato, è sufficiente un PC/Tablet/Smartphone o qualsiasi dispositivo con un browser web, connesso alla rete, che possa quindi accedere alla pagina principale del WebServer.
**Non è necessaria l'installazione di alcun software** dedicato nelle workstation in cassa. Come detto basta un comune browser: Internet Explorer, Firefox, Opera, Chrome ecc.
Una volta inseriti i dati dell'ordine verrà generato uno scontrino nella stampante di cassa e la copia dello stesso uscirà nella stampante in cucina.
A questo punto il cliente può sedersi e mettersi comodo in attesa che la sua richiesta venga elaborata in cucina. Il suo numero sarà chiamato una volta che i piatti richiesti sono pronti.

# Installazione su scheda Raspberry PI
L'installazione su scheda Raspberry PI è la modalità preferita e fortemente raccomandata per l'utilizzazione più semplice e immediata del software.
## Occorrente
1. Scheda Raspberry PI, meglio se l'ultima versione rilasciata (ad oggi PI3 modello B). 
2. Memoria micro SD da almeno 8GB
3. Stampanti per la stampa delle ricevute/scontrini. Vedere il paragrafo [Stampanti](https://github.com/steluis/cashdesk/wiki#stampanti) per la scelta e la configurazione.
## Procedura di installazione
1. Scaricatevi il [file immagine]([IMMAGINE RASPBIAN](https://drive.google.com/file/d/1UzciTpTYch22d9UtBo2OSTKGJ9HJ2qG5/view?usp=sharing)) .img del sistema operativo Raspbian contenente il software già installato e configurato
2. Copiate l'immagine nella scheda micro SD, una guida semplice e veloce in italiano si trova [qui](https://www.raspberrypi.org/app/uploads/2012/12/Raspberry_Pi_-_Guida_veloce.pdf) oppure il sito raspberrypi.org contiene innumerevoli [guide](https://www.raspberrypi.org/help/).
3. Inserite la SD nel Raspberry e iniziare ad utilizzare l'applicazione. Il primo passo da fare è quello di configurare le [stampanti](https://github.com/steluis/cashdesk/wiki#stampanti)

# Installazione su hardware diverso da Raspberry
Come detto in precedenza, l'installazione su Raspberry è la più immediata in quanto non richiede alcuna laboriosa configurazione del software.
Se tuttavia qualcuno volesse cimentarsi nell'installazione su di un hardware differente la cosa è possibile, fornisco per il momento i macropassi da seguire, una guida più completa sarà sviluppata in futuro:
1. Dotarsi di un PC con SO Linux, io ho sempre lavorato con Debian o derivate ma in linea di massima qualsiasi distribuzione va bane.
2. Installare Apache2, MySQL, PHP7 e PHPMyAdmin. Installare Python 2.7 e la libreria [Python ESC/POS](https://github.com/python-escpos/python-escpos) con le relative dipendenze.
3. Nella directory dell'utente principale che chiamiamo User /home/User copiare la struttura e i file scaricabili dal repository, andremo così a creare la struttura /home/User/public_html/cashdesk. 
4. Configurare Apache2 affinchè la directory di lavoro contenente le pagine web sia /home/User/public_html/cashdesk
5. Configurare MySQL (MariaDB) con un utente root e un utente chiamato 'cashdesksql' con password 'cashdesksql'
6. Tramite PHPMyadmin creare il database che servirà al programma. E' sufficiente creare un nuovo database chiamato cashdesk e successivamente importare le tabelle che trovate nel file cashdesk.sql disponibile in repository
7. Accedete localmente al programma aprendo un browser e digitando http://localhost.
Se avete fatto tutto correttamente si aprirà la pagina di login. Entrate con uno degli utenti configurati, ad esempio 'utente1' con password 'utente1' e iniziate ad usare il programma.

# Utilizzo del programma
Se avete installato il software nel Raspberry flashando una memory card a partire dall'[immagine]([IMMAGINE RASPBIAN](https://drive.google.com/file/d/1UzciTpTYch22d9UtBo2OSTKGJ9HJ2qG5/view?usp=sharing)), inserite la memoria nel Raspberry e accendete la schedina. Questa avrà l'indirizzo IP preimpostato a 192.168.1.100. Se vi va bene in quanto rientra nel range di indirizzi della vostra rete potete lasciarlo così, diversamente editate il file /etc/dhcpcd.conf e modificatelo con gli indirizzi che preferite.
Gli utenti predefiniti sono:
* _root_ con password _cashdesk_
* _pi_ con password _cashdesk_

Il database MySQL (MariaDB) ha invece l'utente _cashdesksql_ con password _cashdesksql_
Per accedere al programma aprite il browser sul Raspberry e digitate l'indirizzo http://localhost se invece vi collegate da un altro PC nella stessa rete digitate http://192.168.1.100 o l'indirizzo che avete impostato in precedenza.
A questo punto si aprirà la pagina di login.
Ci sono 3 account predefiniti:
_utente1_ con password _utente1_
_utente2_ con password _utente2_
_utente3_ con password _utente3_
Entrate con uno degli account.
Prima di continuare con la spiegazione del funzionamento del programma vanno configurate le stampanti, senza le quali il programma non funziona ... o meglio funziona me non avrebbe alcun senso utilizzarlo.

# Stampanti
Immaginate una normale situazione in un qualsiasi stand gastronomico, dove decine o centinaia di ordinazioni devono essere gestite nell'arco di un paio d'ore a pranzo o a cena. Per ogni ordinazione dovete stampare uno scontrino in cassa da consegnare al cliente e uno in cucina, è evidentemente poco conveniente sia in termini di tempo che economicamente affidarsi ad una stampante laser o peggio ancora a getto di inchiostro. I costi per i ricambi di toner e cartucce sarebbero davvero esorbitanti e i tempi di stampa non compatibili con quelli richiesti per smaltire velocemente le code di clienti in attesa.
E' molto più conveniente l'utilizzo di stampanti a carta termica. Tuttavia il software è stato progettato per gestire entrambe le tipologia di stampanti:
* Stampante tradizionale (laser, inkjet ...) installata come stampante di sistema. In questo caso la stampa avviene su fogli di formato A5 (un A4 tagliato a metà nel senso della larghezza);
* Stampante per carta termica di larghezza 56mm o 80mm, collegata via USB o via rete. **Non è necessario installare alcun driver**, le stampanti devono essere ESC/POS compatibili (quasi tutte lo sono).

## Configurazione di una stampante tradizionale
Come detto sopra l'utilizzo di stampanti inkjet o laser per la stampa degli scontrini non è conveniente, tuttavia il software Cashdesk non le esclude a priori e se volete potete comunque utilizzarle.
Occorre innanzi tutto configurarle in Raspbian, il sistema operativo del Raspberry. Procuratevi i driver e seguite le istruzioni del produttore, dovete arrivare ad avere la stampante installata e funzionante, stampate una pagina di prova per sicurezza e impostate il formato della carta su A5.
Non posso darvi indicazioni specifiche perché ogni stampante fa storia a se'. Vi suggerisco di utilizzare CUPS, l'utility web per cofigurare le stampanti. Per accadervi aprite il browser dal Raspberry e digitate http://localhost:631 quindi seguite le istruzioni.

## Scelta e configurazione di una stampante POS
Le stampanti POS sono stampanti specificatamente dedicate alla stampa degli scontrini e ricevute. Non utilizzano cartucce di inchiostro ma stampano su rotoli di carta termica. Un rotolo di carta lungo 20m costa qualche decina di centesimi di euro e basta per circa 200 scontrini, la convenienza economica rispetto al toner è evidente.
Potete trovare online una vastità di stampanti POS a prezzi veramente irrisori. Le caratteristiche principali da considerare sono:
* Larghezza della carta, in genere 58mm oppure 80mm;
* Connettività: USB e/o Ethernet, talvolta anche wireless. Qualche stampante supporta anche la connessione seriale ma il software non la gestisce pertanto lasciate perdere questa caratteristica.
* Taglierina automatica o manuale. Questa è una funzione utile, il taglio automatico è gestito da Cashdesk ed è una vera comodità. Da tenere presente specialmente per la stampante che deve andare in cucina, nel caos delle ore di punta quando gli scontrini escono come se piovesse, mettersi a dividerli uno per uno è una follia. Il taglio parziale ha il vantaggio di poterli mantenere collegati assieme senza vederli svolazzare in giro per la cucina e nel contempo si possono dividere in una frazione di secondo.

![](https://github.com/steluis/cashdesk/blob/master/Immagini/scontrini.jpg)


**Qualsiasi stampante scegliate dovete ASSOLUTAMENTE verificare che supporti il protocollo ESC/POS.**
E' un protocollo sviluppato da Epson specificatamente per stampanti POS al quale praticamente tutte le stampanti di questo genere si sono adeguate. Assicurtevi che quella che andrete ad acquistare lo supporti.
Il range di costo va da poco più di 20€ (incluse spese di spedizione) per una stampante come quella di figura, con taglio manuale, larghezza della carta 58mm e collegamento USB.

![](https://github.com/steluis/cashdesk/blob/master/Immagini/issy1.jpg)

A circa 70€ per quella riportata qui sotto, dotata di presa USB, ethernet, taglierina automatica e larghezza carta 80mm.

![](https://github.com/steluis/cashdesk/blob/master/Immagini/pos80.jpg)

Se avete un budget superiore, una stampante di marca darà sicuramente garanzie maggiori anche in termini di affidabilità.

Qualora abbiate scelto di utilizzare una stampante POS con protocollo ESC/POS sappiate che non dovrete preoccuparvi di scaricare e installare alcun driver. L'invio dei dati avviene in modalità RAW senza passare per lo spool (il buffer di stampa) del sistema operativo, CashDesk si occuperà di gestire la priorità della coda di stampa in caso di invii di richieste simultanee garantendo la massima velocità di stampa. Velocità che vi assicuro non otterrete mai passando tramite lo spool del sistema operativo.  
La sola cosa che vi dovete annotare sono due parametri, chiamati Product ID e Vendor ID, relativi alle stampanti collegate alle porte USB. Ricavare questi due prametri è molto semplice, vi spiego subito come fare.

* Per prima cosa accendete la stampante, collegate il cavo USB lato stampante **ma non collegatelo lato Raspberry**.
* Aprite una shell di comandi e digitate il comando _sudo lsusb_. Vedrete comparire tutti i dispositivi USB collegati al Raspberry, come mouse, tastiera ecc.

![](https://github.com/steluis/cashdesk/blob/master/Immagini/lsusb-1.png)

* Ora collegate la stampante POS all'USB del Raspberry e ridate il comando _sudo lsusb_. Cosa notate ? E' apparsa una riga in più, quella della stampante che ora è collegata. Prendete nota dei due numerini dopo la scritta ID e separati dai due punti, il primo si chiama Product ID e il secondo Vendor ID, nell'esempio sotto sono 0416 e 5011.

![](https://github.com/steluis/cashdesk/blob/master/Immagini/lsusb-2.png)

E' tutto, non serve altro.

Se invece la stampante POS è collegata via rete, la cosa è ancora più semplice perché vi basta sapere l'indirizzo IP.

E' tutto, possiamo ora passare al [programma CashDesk](https://github.com/steluis/cashdesk/wiki/Il-programma-CashDesk).



