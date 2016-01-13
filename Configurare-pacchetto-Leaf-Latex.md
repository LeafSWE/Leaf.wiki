Questa guida descrive la procedura da seguire per poter utilizzare il paccheto Latex creato da Marco.

**Windows + TexLive** <br />
1. Aprire Risorse del Computer e posizionarsi in C:\texlive\2015\texmf-dist\web2c <br />
2. Aprire il file texmf.cnf con un editor di testo <br />
3. Cercare la stringa TEXMFHOME = ~/texmf (la parte a destra dell'uguale potrebbe essere differente)<br />
4. Trovata la stringa, sostituire "~/texmf" con "~/percorsoDellaCartellaTexmfSuGit". **N.B.** Il percorso dovrà essere specificato a partire dalla cartella C:\Users\NomeUtente. Ad esempio, se la cartella nella quale avete messo il progetto si trova in documenti, il percorso da specificare sarà: ~/Documents/Leaf/percorsoCartellaTexmf. **Attenzione:** il percorso dovrà essere scritto usando lo slash normale anzichè il backslash <br />
5. Avete finito e potete usare il pacchetto come un qualsiasi pacchetto di Latex <br />

**Windows + MikTex** <br />
1. Menu start -> MiKTeX 2.9 -> Maintenance (Admin) -> MiKTeX Settings (Admin) <br />
2. Spostarsi sulla tab "Roots". <br />
3. Aggiungere tramite il comando "add" la cartella texmf che si trova all'interno della cartella di progetto <br />
4. Premere "Applica" e "Ok" <br />
5. Avete finito e potete usare il pacchetto come un qualsiasi pacchetto di Latex <br />

**Ubuntu 14.04 + TexLive** <br />
1. Aprire il terminale e dare il comando:
<br />    **sudo gedit /usr/share/texlive/texmf-dist/web2c/texmf.cnf** <br />
2. Cercare la stringa TEXMFHOME = ~/texmf (la parte a destra dell'uguale potrebbe essere differente)
3. Sostituire ~/texmf con ~/percorsoCartellaTexmfsuGit. Il percorso parte dalla Home.
4. Avete finito e potete usare il pacchetto come un qualsiasi pacchetto di Latex <br />

Per eventuali problemi sulla parte TexLive contattare Oscar, per la parte MiKTex Cristian.