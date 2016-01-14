##  Premessa
Sono necessari i seguenti package:
\usepackage{booktabs}
\usepackage{caption}

Inoltre per una più corretta visualizzazione della didascalia ridefinire il comando \caption:

\captionsetup{format=hang,labelfont={sf,bf}}     % Definisce lo stile dei caratteri nella didascalia

\captionsetup[table]{position=bottom}            % Permette di ottenere una corretta distanza tra didascalia e tabella

## Comandi necessari
### Ambienti
\begin{table}[] ... \end{table}  = Definisce l'ambiente che contiene una tabella, LaTeX riconoscerà il contenuto come tabella **fuori testo**. All'interno di [] possono essere definiti i comportamenti di LaTeX. 
1. [h]: dice a latex di impaginare la tabella nella posizione in cui è definita (se possibile);
2. [t]: impagina la tabella al top della pagina che la contiene;
3. [b]: impagina la tabella al bottom;
4. [p]: impagina la tabella in una pagina dedicata;
4. [H]: forza LaTeX a impaginare la tabella nell'esatto punto in cui è definita;
5. [h!]: l'aggiunta del simbolo '!' forza LaTeX a seguire il comportamento anche a costo di sacrificare le sue euristiche di impaginazione.

\begin{tabular}{l c r} ... \end{table} = Definisce una tabella con le colonne l-c-r, ogni l-c-r scritta corrisponde a una colonna e la lettere corrisponde al comportamento del testo all'interno di quella colonna (nell'esempio avremo 3 colonne: una con testo a sinistra, una con testo centrato, una con testo a destra). Possiamo anche avere una dimensione definita: per esempio m{1cm} definisce la dimensione della colonna.

### Comandi
\centering = Rende l'ambiente in cui è definito centrato rispetto alla pagina.

\toprule \midrule \bottomrule = Definiscono le linee orizzontali da inserire nella tabella nell'ordine: linee per l'intestazione, linee d'intermezzo, linea di chiusura tabella. (Sostituiscono il comando standard LaTeX \hline che differisce solo per il non avere padding)

\cmidrule{x-y} = Definisce una linea di intermezzo che comprende le colonne definite nell'intervallo x-y. Per esempio con {2-4} avremo una linea orizzontale che parte dalla 2° colonna e finisce alla 4°.

\caption{} = All'interno di {} va inserito il testo che farà da didascalia (Comparirà anche nell'indice delle tabelle).

\label{tab:nomeTab} = Rende la tabella referenziabile all'interno del documento con il comando \ref{tab:nomeTab}.

\multicolumn{4}{c}{text} = La cella contiene 'text'centrato ([c]) e si allarga occupando 4 colonne della tabella.


Per semplici esempi di tabelle si veda https://it.sharelatex.com/learn/Tables#Creating_a_simple_table_in_LaTeX ricordandosi di usare i comandi di booktabs al posto di \hline.