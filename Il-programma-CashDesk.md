# Introduzione
A questo punto avete installato il software sulla vostra scheda, configurato le stampanti o quanto meno preso nota dei parametri quali indirizzo IP, Product ID e Vendor ID che vi serviranno successivamente.  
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
* La barra di menu grigia con le voci Home (ritorno alla pagina principale), Sconnetti (per uscire) e Campio Password per modificare la password dell'utente connesso.
* Il menu blu a sinistra le cui voci sono divise nei due gruppi FUNZIONI e SETUP.
* Infine nella parte centrale della schermata il messaggio di benvenuto con il nome dell'utente e il profilo. Da notare che al momento tutti gli utenti hanno profilo admin, questa opzione è stata introdotta nell'ottica di rendere disponibili in futuro funzioni diverse ad utenti con profili differenti.

Nota scontata ma doverosa: gli utenti del programma e il relativo profilo admin non hanno nulla a che vedere con gli utenti del sistema operativo.