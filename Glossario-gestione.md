Quando si aggiunge una voce a Glossario.xml eseguire la seguente procedura:

1. eseguire lo script glossario.pl attraverso shell e comando 'perl glossario.pl', questo genererà in automatico il codice latex necessario;
2. sempre da shell eseguire il comando 'pdflatex Glossario.tex', verrà prodotto un pdf vuoto;
3. sempre da shell dare il comando 'makeglossaries Glossario.tex', questo genererà dei file temporanei utili per il glossario;
4. sempre da shell ridare il comando 'pdflatex Glossario.tex', ora il pdf in output contiene il glossario;

Su **Ubuntu** è possibile utilizzare AutomaticGlossaryGenerator.sh, bash script che automaticamente fa tutto ciò che è descritto sopra in più eliminando i file non necessari creati nella compilazione.

**NEW** su **Windows** è possibile utilizzare AutomaticGlossaryGenerator.bat