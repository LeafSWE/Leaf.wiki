Una volta che si è posizionati nel repository nel branch `development`:

		1. Usare il comando `git checkout type/nome_feature development`, sostituendo con `type` la tipologia di branch e con `nome_feature` il nome della caratteristica da aggiungere che diventerà il nome del nuovo branch;

		2. Eseguire le modifiche necessarie nel branch appena creato per l'aggiunta della nuova caratteristica usando i comandi classici;

		3. Una volta che la modifica è stata completata e testata aprire la pagina github del repository ed eseguire una pull request specificando il branch `nome_feature` come _base_ e il branch `development` come _compare_. Infine selezionare il pulsante `Create pull request`;

		4. Successivamente alla _pull request_ vengono eseguiti con lo strumento Travis CI tutti i test, se il risultato è positivo il Responsabile è incaricato di accettare la _pull request_ e chiudere così il branch `nome_feature` altrimenti la _ull request_ non è accettata e si torna al punto 2.

1. Usare il comando `git checkout type/nome_feature development`, sostituendo con `type` la tipologia di branch e con `nome_feature` il nome della caratteristica da aggiungere che diventerà il nome del nuovo branch;
2. Eseguire le modifiche necessarie nel branch appena creato per l'aggiunta della nuova caratteristica usando i comandi classici;
3. Una volta che la modifica è stata completata e testata aprire la pagina github del repository ed eseguire una pull request specificando il branch `nome_feature` come _base_ e il branch `development` come _compare_. Infine selezionare il pulsante `Create pull request`;
4. Successivamente alla _pull request_ vengono eseguiti con lo strumento Travis CI tutti i test, se il risultato è positivo il Responsabile è incaricato di accettare la _pull request_ e chiudere così il branch `nome_feature` altrimenti la _ull request_ non è accettata e si torna al punto 2.