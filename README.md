# Bocedi Project Tracker

Mini web app personale per tenere sotto controllo le informazioni essenziali delle commesse. È realizzata con HTML, CSS e JavaScript standard: non richiede Python, installazioni, librerie esterne o un processo di compilazione.

## Funzioni

- Una riga per ogni commessa.
- Nome commessa e collegamento/percorso della cartella Project Manager.
- Cliente, macchina, Overall Stage, FAT Date e Total Price.
- Diario Latest Notes / Activities con data e ora inserite automaticamente.
- Diario scorrevole direttamente nella riga della commessa.
- Ricerca e ordinamento cliccando sulle intestazioni.
- Salvataggio automatico nel browser.
- Esportazione e ripristino di un backup JSON.

## IMPORTANTE: dove vengono salvati i dati

I dati sono conservati nel `localStorage` del browser, per lo specifico indirizzo GitHub Pages e per lo specifico profilo del browser. **Non vengono caricati nel repository GitHub e non vengono sincronizzati con altri PC o browser.**

Se apri l'app su un altro computer o con un altro browser, vedrai un archivio vuoto. Per trasferire i dati usa **Export backup** sul primo PC e **Import backup** sul secondo.

Esporta periodicamente un backup JSON e conservalo in una cartella sicura. Se cancelli i dati dei siti dal browser, usi una finestra anonima o cambi l'indirizzo del sito, potresti non ritrovare i dati salvati.

### Riservatezza

GitHub Pages pubblica un sito raggiungibile da Internet. Con un account GitHub Free personale, il repository deve essere pubblico per usare Pages. Anche quando il repository è privato (nei piani che lo consentono), il sito Pages pubblicato è comunque pubblico. Il codice non contiene i dati delle commesse, ma chiunque abbia il link può aprire l'app e vedere la schermata vuota sul proprio browser.

Prima di inserire nomi clienti, importi o informazioni aziendali reali, verifica che l'utilizzo di GitHub Pages sia consentito dalle regole IT e di sicurezza di Bocedi. Non inserire mai dati reali nel repository o nel codice HTML.

## Collegamento alla cartella della commessa

Il pulsante con la freccia accanto al nome commessa permette di inserire un URL o un percorso Windows:

- Un indirizzo `https://...` viene aperto in una nuova scheda.
- Un percorso di rete, ad esempio `\\SERVER\share\folder\project`, viene copiato negli appunti, così puoi incollarlo nella barra di Esplora file di Windows.

Per ragioni di sicurezza, un normale sito HTTPS non può aprire in modo affidabile una cartella locale o di rete direttamente in Esplora file. Per i percorsi Windows è quindi previsto il comando di copia.

## Pubblicazione su GitHub Pages — istruzioni per principianti

1. Vai su <https://github.com/> e accedi al tuo account.
2. In alto a destra clicca sul simbolo **+** e scegli **New repository**.
3. Come nome del repository scrivi `bocedi-project-tracker`.
4. Se hai un account personale GitHub Free, scegli **Public** per poter usare GitHub Pages.
5. Clicca **Create repository**.
6. Nel nuovo repository scegli **Add file → Upload files**.
7. Trascina dentro il file `index.html` contenuto in questa cartella. Puoi caricare anche `README.md`.
8. Clicca **Commit changes**.
9. Apri la scheda **Settings** del repository.
10. Nel menu a sinistra seleziona **Pages**.
11. Nella sezione **Build and deployment**, alla voce **Source**, scegli **Deploy from a branch**.
12. In **Branch** seleziona `main` e, come cartella, `/(root)`. Clicca **Save**.
13. Attendi qualche minuto. Nella stessa pagina GitHub Pages comparirà il link del sito, simile a `https://TUO-USERNAME.github.io/bocedi-project-tracker/`.
14. Apri quel link in Edge o Chrome sul PC aziendale e aggiungilo ai Preferiti.

Guida ufficiale GitHub: <https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site>.

## Come aggiornare il programma

Quando prepareremo una nuova versione:

1. Apri il repository su GitHub.
2. Scegli **Add file → Upload files** e carica il nuovo `index.html`, sostituendo quello esistente (in alternativa apri `index.html` e usa l'icona della matita per modificarlo).
3. Clicca **Commit changes**.
4. Ricarica il sito. Se vedi ancora la versione precedente, prova `Ctrl + F5`.

Prima di ogni aggiornamento esporta comunque un backup JSON.

## Possibile evoluzione futura

La versione attuale è pensata per un solo utente e un solo browser. Per far lavorare più PM sugli stessi dati servirà un backend con autenticazione e database condiviso. Per una futura versione EXE si potrà riutilizzare l'interfaccia HTML, collegandola a un archivio locale: il `localStorage` del browser non viene trasferito automaticamente nell'EXE.
