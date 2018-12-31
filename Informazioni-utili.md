Se installate CashDesk copiando l'immagine iso in una scheda di memoria micro SD per utilizzarla in un Raspberry, vi troverete con una serie di impostazioni di default che riepilogo per comodità qui sotto.  

# Account di default  
**Utenti SO Linux**  
Utente: root - Password: cashdesk  
Utente: pi - Password: cashdesk  

**Utenti database MySQL (MariaDB)**  
Utente: cashdesksql - Password: cashdesksql  

# Directory e file  
_/home/pi/Accounts_MySql/datilogin.txt_ - Questo file contiene gli account per la connessione al database.  
_/home/pi/public_html/cashdesk/_ - Questa directory contiene i file PHP e Python del webserver. E' impostata come directory principale del web server Apache.  
_/home/pi/public_html/cashdesk/backup/_ - Questa directory contiene i file sql di backup del database.  
_/home/pi/public_html/cashdesk/logos/_ - Questa directory contiene i file con i logo.  
_/home/pi/public_html/cashdesk/scontrini/_ - Questa directory contiene i file delle ricevute. Va ripulita manualmente per elminare le ricevute che non servono più.  


