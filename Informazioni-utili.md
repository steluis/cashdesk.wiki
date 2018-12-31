# Informazioni sugli account di default  
Se installate CashDesk copiando l'immagine iso in una scheda di memoria micro SD per utilizzarla in un Raspberry, vi troverete con una serie di impostazioni di default che riepilogo per comodità qui sotto.  

**Utenti SO Linux**
Utente: root - Password: cashdesk
Utente: pi - Password: cashdesk

**Utenti database MySQL (MariaDB)**
Utente: cashdesksql - Password: cashdesksql

**Directory e file per il funzionamento del programma**  
/home/pi/Accounts_MySql/datilogin.txt - Questo file contiene gli account per la connessione al database.  
/home/pi/public_html/cashdesk/ - Questa directory contiene i file PHP e Python del webserver. E' impostata come directory principale del web server Apache.  
/home/pi/public_html/cashdesk/backup/ - Questa directory contiene i file sql di backup del database.  
/home/pi/public_html/cashdesk/logos/ - Questa directory contiene i file con i logo.  
/home/pi/public_html/cashdesk/scontrini/ - Questa directory contiene i file delle ricevute. Va ripulita manualmente per elminare le ricevute che non servono più.  


