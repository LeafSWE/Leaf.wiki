Il pacchetto **MiKTeX** soffre di un problema con i font eseguendo un'installazione standard.
  
![problema font](http://i.stack.imgur.com/jvt4D.png)  

Per risolvere questo problema ed allineare il pacchetto **MiKTeX** a **TeX Live** bisogna seguire la seguente procedura:  
In ambiente **Windows**:

1. Portarsi al seguente percorso dal menu start: Tutti i programmi->MiKTeX 2.9->Maintenance(Admin)->MiKTeX Package Manager (Admin)
2. Aprire **MiKTeX Package Manager (Admin)**  
3. Installare il pacchetto **cm-super** se non ancora installato  

**Test**  
Per verificare di aver eseguito tutto correttamente aprire un pdf appena compilato e aumentare lo zoom fino a **6400%**.  
Il font non dovrebbe più sgranare.