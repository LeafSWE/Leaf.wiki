##  Premessa
La seguente wiki raccoglie tutti i comandi LaTeX per poter costruire tabelle e manipolarle alla fine un esempio di tabella da usare nei documenti.

## Package
I comandi sono contenuti nei seguenti package:

**\usepackage{booktabs}** = Comandi per un corretto padding con le linee separatorie (/toprule etc.)

**\usepackage{caption}**  = Comando **\caption{}** che fornisce la didascalia in ambiente **table**

**\usepackage{tabularx}** = Comandi per personalizzare al meglio la propria tabella tabularx

**\usepackage{longtable}** = Nuovo tipo di tabella fatta per essere lunga e continuare su più pagine


Di seguito comandi per allargare il padding delle tabelle (non usare)

\setlength{\tabcolsep}{8pt}        % Imposta il padding orizzontale delle colonne

\renewcommand{\arraystretch}{1.2}  % Imposta il padding verticale delle celle

Inoltre per una più corretta visualizzazione della didascalia ridefinire il comando \caption:

**\captionsetup{format=hang,labelfont={sf,bf}}**     % Definisce lo stile dei caratteri nella didascalia
Oppure
**\captionsetup{tableposition=bottom,figureposition=bottom,font=small}** 

**\captionsetup[table]{position=bottom}**            % Permette di ottenere una corretta distanza tra didascalia e tabella

## Istruzione Comandi
Qui di seguito i comandi con un tentativo di descrizione approfondita.
### Ambienti
**\begin{table}[] ... \end{table}**  = Definisce l'ambiente che contiene una tabella, LaTeX riconoscerà il contenuto come tabella **fuori testo**. All'interno di [] possono essere definiti i comportamenti di LaTeX. 
1. [h]: dice a latex di impaginare la tabella nella posizione in cui è definita (se possibile);
2. [t]: impagina la tabella al top della pagina che la contiene;
3. [b]: impagina la tabella al bottom;
4. [p]: impagina la tabella in una pagina dedicata;
4. [H]: forza LaTeX a impaginare la tabella nell'esatto punto in cui è definita;
5. [h!]: l'aggiunta del simbolo '!' forza LaTeX a seguire il comportamento anche a costo di sacrificare le sue euristiche di impaginazione.

**\begin{center} ... \end{center}** = Definisce un ambiente in cui il contenuto è centrato. Si può usare per le tabelle considerando però che tale comando creerà spazio bianco aggiuntivo prima e dopo la tabella. Se la tabella è già in ambiente **{table}** si consiglia l'uso di **\centering**.

**\begin{tabular}{l c r} ... \end{table}** = Definisce una tabella con le colonne l-c-r, ogni l-c-r scritta corrisponde a una colonna e la lettere corrisponde al comportamento del testo all'interno di quella colonna (nell'esempio avremo 3 colonne: una con testo a sinistra, una con testo centrato, una con testo a destra). Possiamo anche avere una dimensione definita: per esempio m{1cm} definisce la dimensione della colonna.

**\begin{tabularx}{\textwidth}{X X X}** = Definisce una tabella con dimensione impostata \textwidth (larghezza del testo). Le colonne X (in questo caso 3) si adatteranno per occupare lo spazio automaticamente. Inoltre è possibile modificare _l'allineamento verticale_ di una colonna X affiancandoli [m] (Es. X[m] centrerà in verticale il contenuto della cella, oltre ad m abbiamo t=top e b=bottom).
N.B. È possibile creare le proprie colonne personalizzate di tabular affidandoli una lettera maiuscola e usarle come fossero X (attenzione che l'allineamento deve essere anch'esso definito per poter funzionare). 

### Comandi
**\centering** = Rende l'ambiente in cui è definito centrato rispetto alla pagina. Non usare con l'ambiente **tabularx**

**\toprule \midrule \bottomrule** = Definiscono le linee orizzontali da inserire nella tabella nell'ordine: linee per l'intestazione, linee d'intermezzo, linea di chiusura tabella. (Sostituiscono il comando standard LaTeX \hline che differisce solo per il non avere padding)

**\cmidrule{x-y}** = Definisce una linea di intermezzo che comprende le colonne definite nell'intervallo x-y. Per esempio con {2-4} avremo una linea orizzontale che parte dalla 2° colonna e finisce alla 4°.

**\caption{didascalia qui}** = All'interno di {} va inserito il testo che farà da didascalia (Comparirà anche nell'indice delle tabelle).

**\label{tab:nomeTab}** = Rende la tabella referenziabile all'interno del documento con il comando \ref{tab:nomeTab}.

**\multicolumn{4}{c}{text}** = La cella contiene 'text'centrato ([c]) e si allarga occupando 4 colonne della tabella.

**[3ex]** = Questo comando allarga l'altezza della cella del valore impostato. Va a inserirsi al termine della riga della tabella ovvero dopo \\.

Per semplici esempi di tabelle si veda https://it.sharelatex.com/learn/Tables#Creating_a_simple_table_in_LaTeX ricordandosi di usare i comandi di booktabs al posto di \hline.


`\begin{table}[h]`
		`\centering`
		`\begin{tabular}{l * {2}{c}}`
			`\toprule`
			`\textbf{Ruolo} & \textbf{Ore} & \textbf{Costo (\euro{})} \\`
			`\midrule`
			`Responsabile &	41 &  1.230,00 \\`
			`%\midrule`
			`Amministratore & 24 & 480,00 \\`
			`%\midrule`
			`Progettista & 68 & 1.496,00 \\`
			`%\midrule`
			`Analista & 87 & 2.175,00 \\`
			`%\midrule`
			`Programmatore & 17 & 255,00 \\`
			`%\midrule`
			`Verificatore & 93 & 1.395,00 \\`
			`\midrule		`
			`\textbf{Totale} & 330 & 7.031,00 \\`
			`\bottomrule`
		`\end{tabular}`
		`\caption{Ore di investimento - Costo per ruolo}`
		`\label{tab:investimento_costo}`
	`\end{table}`
