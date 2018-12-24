# Introduzione
Cashdesk è nato qualche anno fa come strumento di supporto per la gestione delle casse alle sagre paesane o per eventi simili. 
Con semplici modifiche è adattabile laddove sia necessario rilasciare delle ricevute numerate.
Il software è scritto in PHP e Python pertanto è portabile in qualsiasi piattaforma, inizialmente veniva installato in un PC con Linux Ubunto e così può essere ancora utilizzato, tuttavia risulta più comodo ed immediato copiare l'immagine del sistema in una SD card per Raspberry ed avere così un sistema funzionante in pochi secondi.

# Principio di funzionamento
La figura seguente riporta lo schema generale di connessione e funzionamento.

1. Scheda Raspberry PI o PC con funzione di WebServer e software CashDesk;
2. Switch/Hub per la connessione dei PC/Server/Stampanti;
3. Una o più stampanti posizionate nella postazione di cassa, connesse al WebServer via USB o in rete;
4. Uno o più PC in zona cassa facende funzione di postazione operatore. Anche il WebServer può funzionare da postazione operatore;
5. Una stampante in zona cucina che per questioni di distanza dalle postazioni di cassa sarà quasi sempre obbligatoriamente connessa via rete;

Il principio generale di funzionamento è il seguente. 
In zona cassa si ricevono le comande dei clienti e tramite interfaccia web inserite a sistema. Il numero di operatori in cassa è illimitato, è sufficiente un PC/Tablet/>Telefono o qualsiasi apparato dotato di interfaccia web, connesso alla rete, che possa accedere alla pagina principale del WebServer.
**Non è necessaria l'installazione di alcun software** nelle workstation in cassa, è sufficiente siano dotate di un qualsiasi browser: Internet Explorer, Firefox, Opera, Chrome ecc.


# Installazione su scheda Raspberry PI
L'installazione su scheda Raspberry PI è la modalità preferita e fortemente consigliato per l'utilizzazione più semplice e immediata del software.
## Occorrente
1. Scheda Raspberry PI, meglio se l'ultima versione rilasciata PI3 modello B. 
2. Scheda micro SD da almeno 8GB
3. Stampanti per la stampa delle ricevute/scontrini

 

