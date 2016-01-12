1.Scaricare Tracy cliccando **"download Zip"** dal seguente link: [https://github.com/dontpanic-swe/tracy](https://github.com/dontpanic-swe/tracy) 

2.Estrarre **"Tracy-master.zip"** in una cartella.  

3.Aprire la cartella e copiare le cartelle **"tracy"** e **"yii"** nella cartella **"htdocs"** di xampp(se é in uso) altrimenti per altri pacchetti nella cartella dove risiedono i siti (es. cartella "www")

4.Controllare se in **httpd.conf** é abilitato il "LoadModule rewrite_module modules/mod_rewrite.so".

5.Ritornare nella estratta e importare i database **"redmine.sql"** e **"tracy.sql"** presenti nella cartella **"SQLScripts"** tramite "phpmyadmin" o da terminale con "mysql".

6.Spostarsi nella cartella **"tracy"** copiata prima e creare la cartella **"assets"**.

7.Spostarsi nella cartella **"protected"** e creare la cartella **"runtime"**.

(7a. Su Windows assicurarsi di aver aggiunto alla variabile d'ambiente "Path" il percorso dell'eseguibile di php-> php.exe)

8.Assicurarsi che l'utente **"root@localhost"** abbia una password , se si é possibile procedere in due modi:  
-modificare la password in "admin";  
-modificare la password presente nel file **"main.php"** nella cartella **"protected/config"** con la password dell' utente **"root@localhost"** nelle strutture **"db"**,**"db_redmine"**,**"db_pdca"**;

9.Portarsi nel sito tracy e tentare il login tramite le credenziali **"root"** e **"admin"**.
 
10.Se la pagina di login non viene mostrata e compaiono errori contatta **black2279**.

I presenti passaggi sono stati provati su piattaforma **Windows** con versione >= **Php 5.3.5**. Se la procedura viene eseguita su altre piattaforme procedere per analogie.