Modifiche da effettuare per il corretto funzionamento dello script [HookDiary](https://github.com/OctaTux/HookDiary).

## post-commit.txt

- Aggiungere questa riga `PERL=/c/Perl64/bin/perl.exe` dopo la 5 riga (`MESSAGE=$(git log -1 HEAD --pretty=format:%s) #retrieve commit message`);
- Cercare 'perl' nel file e sostituirlo con `$PERL`.


## manualDiaryGenerator.sh
- Aggiungere questa riga `PERL=/c/Perl64/bin/perl.exe` dopo la 2 riga;
- Cercare 'perl' nel file e sostituirlo con `$PERL`.

**Attenzione** il file _manualDiaryGenerator.sh_ non deve essere aggiunto ad eventuali commit.