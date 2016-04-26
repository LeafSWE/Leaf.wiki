### Premessa
È necessaria la private key SSH in formato .ppk, se la chiave non è in questo formato trasformarla attraverso il comando conversion in PuttyGen.
## Procedura
* Host name del server:
	`ubuntu@52.49.217.118` - dove:
		* 'ubuntu' è l'user.
		* il numero è l'indirizzo IP del server.
* Porta: solitamente usare la 22. (Miriade ci ha aperto le porte dalla 22 alla 80)
* Andare su `Data` e impostare auto-login `username = root`
* In `SSH` cliccare `Auth` copiare il path della `key.ppk` nell'area di testo segnalata `Private key...`
* Tornare a `Session` e fare `Save` ora fare `Open`
* Se tutto è impostato correttamente il terminale aperto chiederà la password della private-key.

### N.B. Per FileZilla usare il procedimento similare.