# Novità

## 1.5.2

- **Chiusura sul Mac**: chiudere l'app (Cmd+Q) dopo una trascrizione non fa più comparire l'avviso «Lezioni si è chiusa inaspettatamente».

## 1.5.1

- **Immagini nel PDF**: le immagini della sintesi si adattano alla larghezza del foglio invece di uscire a destra, con la didascalia centrata sotto; quelle molto alte restano in una pagina.
- **Export senza riferimenti**: non resta più uno spazio prima del punto dove c'era un riferimento come [F1 00:12:30].

## 1.5.0

- **Export uguale all'app**:
  - le immagini messe nella sintesi, anche le foto HEIC dell'iPhone, ora entrano nel PDF e nella pagina web; prima, sul Mac, potevano restare fuori lasciando solo la didascalia. Se un'immagine non si riesce a leggere, l'app dice quale;
  - flashcard, domande d'esame e glossario tengono formule e grassetti;
  - la pagina web disegna la mappa come nell'app;
  - con trascrizioni e segnaposti spuntati, i paragrafi con un segnaposto sono evidenziati.
- **Sintesi del corso nell'export del corso**: in PDF, pagina web e Markdown, prima delle lezioni, con le domande d'esame del corso.

## 1.4.0

- **Immagini nella sintesi a mano**: una foto aggiunta nelle Fonti dopo l'elaborazione si mette nel punto che vuoi della sintesi, senza rielaborare. Passa sopra un paragrafo e premi **Immagine**, oppure usa **Inserisci immagine** in Modifica. Le immagini della sintesi, anche quelle messe dal modello, si spostano su o giù e si tolgono con i pulsanti che compaiono passandoci sopra. Compaiono anche nelle esportazioni HTML, PDF e Markdown.

## 1.3.0

- **Esportare in PDF o come pagina web**: scegli cosa mettere nella dispensa. Flashcard, domande d'esame e glossario si scelgono uno per uno; si aggiungono gli **appunti a mano** letti da slide e foto, raccolti in una sezione, **tutte le foto** della lezione con titolo, descrizione e minuto, e le **slide del docente** in appendice (due per pagina in stampa). Le parti personali, cioè **le tue note** e **i tuoi segnaposti** con il punto della trascrizione, restano escluse se non le spunti. Si possono togliere i **riferimenti alle fonti** come [F1 00:12:30] per una dispensa più pulita, e le foto inserite nella sintesi. L'app ricorda le scelte per la volta dopo.

## 1.2.0

- **Inglese**: l'app si può usare in inglese. Di default segue la lingua del sistema; si cambia da **Impostazioni → Lingua**.
- Ogni corso ha una **lingua delle lezioni** (quella in cui parla il docente, per la trascrizione) e una **lingua dei materiali** (sintesi, mappa, studio, chat ed esportazioni). Un corso in inglese può avere i materiali in italiano, e viceversa.
- Una singola lezione può avere una **lingua diversa** da quella del corso: si sceglie dal pulsante ⋯ in alto nella lezione.
- I pacchetti `.lezione` portano con sé le lingue del corso; una lezione importata in un corso di un'altra lingua tiene la sua.
- Le istruzioni date al modello non presumono più un corso di Ingegneria gestionale: valgono per qualunque corso universitario.

## 1.1.0

- Le **sintesi** non mostrano più `\n` e `##` al posto di a capo e titoli, né formule spezzate su più righe («mu», «sqrt2g»): succedeva quando il modello rovinava il testo a metà risposta. Le sintesi già salvate si vedono di nuovo bene senza rielaborare la lezione; vale anche per glossario, flashcard, domande d'esame e sintesi del corso.
- I riferimenti alle pagine dei PDF nella sintesi, come **[F1 pag. 2]**, diventano cliccabili e aprono la fonte, come gli altri.
- Le **foto** (lavagna, appunti) vengono **agganciate al minuto** della registrazione in cui il docente ne parla: dall'orario di scatto quando c'è, altrimenti con il modello. Nella Trascrizione compaiono nel paragrafo giusto e accanto al testo, come le slide; nelle Fonti ogni foto mostra il suo minuto, o **non agganciata** con il motivo.
- Ogni foto può avere un **titolo** e una **descrizione breve**, scritti da te: aiutano l'aggancio e compaiono al posto del nome del file.
- **Aggancio a mano**: dal pulsante su un paragrafo della trascrizione (anche al minuto che stai ascoltando) o dalla scheda della foto nelle Fonti, dove si può anche sganciare.
- L'elaborazione trascrive sempre prima le **registrazioni** e poi legge foto e PDF, in qualunque ordine li hai aggiunti.
- La **sintesi** può mostrare le foto nel punto in cui aiutano a capire, anche nelle esportazioni HTML, PDF e Markdown.

## 1.0.3

- La **mappa** non resta più con il solo argomento della lezione: il modello di riserva (Gemini Flash-Lite su OpenRouter) a volte rispondeva senza i concetti sotto la radice.
- Se una slide non si riesce a disegnare accanto alla trascrizione, sotto la pagina compare il motivo invece di un riquadro bianco.

## 1.0.2

- Su Mac l'app non chiede più a ogni avvio l'accesso alla cartella Documenti e la password del Portachiavi: rispondi una volta (**Consenti**, e **Consenti sempre** per il Portachiavi) e se ne ricorda. Dopo un aggiornamento macOS può chiederlo ancora una volta.
- Le chiavi di Gemini e OpenRouter stanno in un solo elemento del Portachiavi: al massimo una richiesta invece di due.

## 1.0.1

- Installer per **Windows**: nella 1.0.0 mancava perché la compilazione su Windows non riusciva. Su Mac e Linux non cambia niente.

## 1.0.0

### Trascrizione
- **Correzioni a mano** di trascrizioni e testi letti, con **trova e sostituisci**; il testo di **Whisper** prima della ripulitura si vede con l'interruttore *Ripulita | Whisper*.
- **Ripulisci di nuovo un pezzo**: selezioni un passaggio venuto male e un modello (anche un altro) lo rifà dal testo di Whisper; scegli tu se sostituirlo.
- **Pause**: le parole che Whisper inventa durante un silenzio o un intervallo («grazie grazie grazie…») diventano una riga grigia «Pausa 00:12:23 – 00:16:19» e non arrivano al modello. Per le lezioni già fatte c'è il pulsante «pause da sistemare»; a mano, *Segna come pausa*.
- **Segnaposti mentre ascolti**: *Importante* (tasto I), *Non ho capito* (D) e *Nota* (N) segnano il minuto; il paragrafo è evidenziato e la sintesi ne tiene conto.
- **Cerca nella lezione** (⌘F / Ctrl+F) e, con più documenti, la riga **In questa lezione** e il menu sul nome per passare dall'uno all'altro.
- Dalla ricerca, dalla sintesi e dalla mappa la trascrizione va al paragrafo di quel minuto.

### Slide e PDF
- **Slide collegate alla registrazione**: ogni PDF è *Slide della lezione* o *Altro materiale* (l'app lo propone). Le slide vengono collegate ai minuti della lezione e nella Trascrizione compare la **slide del momento accanto al testo**, che segue l'audio e lo scorrimento.
- Gli **appunti a mano** sopra slide e foto vengono trascritti e si vedono in blu, con una matita.
- Con OpenRouter i PDF possono pesare fino a 50 MB.

### Studio
- **Ripasso a intervalli** delle flashcard, per una lezione o per tutto il corso: quelle che sai tornano dopo 1, 3, 7, 14 e 30 giorni.
- Sintesi, flashcard, domande d'esame e glossario si correggono a mano; le **formule** si vedono come formule anche nelle flashcard.
- **Versioni precedenti**: le sintesi sostituite da Rigenera e le trascrizioni rifatte si confrontano con quella attuale e si ripristinano.
- **Mappa**: la freccia accanto a un concetto porta al punto della registrazione; **Esporta in PDF** la stampa disegnata su una pagina orizzontale (anche nel PDF della lezione).

### Corsi
- **Pagina del corso** (clic sul nome del corso): ripasso, **sintesi del corso** per argomenti con le domande d'esame più ricorrenti, **glossario** del corso e **costi** per mese e per lezione.
- **Parole del corso** e **parole per tutti i corsi** (Impostazioni): termini e nomi suggeriti a Whisper, alla ripulitura e alla sintesi.

### Interfaccia
- Menu **⋯** per corsi e lezioni, colonna dei corsi **nascondibile**, lezione **a tutto schermo** (Esc per tornare), pulsanti tutti della stessa altezza.
- In basso a sinistra la **versione** con le **novità** (un pallino blu quando ce ne sono di nuove).

### Affidabilità
- Se il modello della sintesi risponde vuoto o scrive una risposta troncata, l'app riprova (anche con il modello di riserva) e non sostituisce mai la sintesi salvata.
- Corretto: con OpenRouter, la ripresa dopo una ripulitura non riuscita provava a inviare l'audio («troppo grande per OpenRouter»); ora riparte dal testo di Whisper.
- I messaggi durante l'elaborazione non nominano più Gemini quando si usa OpenRouter.

## 0.7.0

- **OpenRouter** come alternativa a Gemini (Impostazioni → Servizio AI): una chiave per centinaia di modelli, pagati a consumo. Accanto a ogni modello l'app mostra il prezzo, se legge immagini e PDF e quanto costerebbe una lezione; a fine elaborazione dice il **costo reale**. Predefiniti: Gemini 3.5 Flash-Lite per ripulire e leggere, Claude Haiku 5.5 per la sintesi. Solo fornitori che non usano i dati per addestrare i modelli.
- Con Gemini, ripulitura e lettura delle fonti usano ora `gemini-3.5-flash-lite` (più veloce e meno spesso sovraccarico).
- Il pulsante si chiama ora **Elabora**.
- I titoli che alcuni modelli scrivono dopo il minuto vengono messi al posto giusto.

## 0.6.0

- **Trascrizione sul computer** con Whisper: gratuita, senza limiti di quota e senza inviare l'audio a Google. Il modello (574 MB) si scarica una volta sola, anche dalle Impostazioni; il download continua a Impostazioni chiuse e si può annullare. Gemini poi ripulisce il testo parte per parte (paragrafi, titoli, formule, interventi degli studenti); se non risponde resta il testo di Whisper con i minuti, e la ripulitura viene ritentata la volta dopo. La trascrizione con Gemini resta disponibile nelle Impostazioni.
- Se la scheda grafica del Mac non riesce a trascrivere, Whisper ripete la parte sul processore (più lento).
- **Modello di riserva**: quando Google risponde due volte che il modello è sovraccarico, la richiesta passa a `gemini-3.5-flash-lite` (modificabile nelle Impostazioni) e l'app lo segnala.

## 0.5.1

- **Elaborazione più chiara**: la barra avanza parte per parte e una seconda riga dice cosa sta succedendo (caricamento su Gemini con i MB inviati, attesa della risposta, nuovi tentativi quando Gemini è occupato) e da quanto tempo.
- Niente più attese senza fine: se Gemini non risponde in 10 minuti l'app riprova una sola volta, e un caricamento fermo per un minuto e mezzo si interrompe con un messaggio. Prima un'attesa poteva durare più di un'ora senza segnali.
- Un errore interno ora chiude l'elaborazione con un messaggio, invece di lasciare la barra ferma.
- Rimuovere una fonte spiega cosa succede: va nel Cestino la copia nell'archivio, l'originale resta dov'era.
- Corretto l'angolo destro di **Elabora con Gemini** accanto alla freccia del menu.
- **File di log** (Impostazioni → Diagnostica → Mostra il file di log) da allegare alle segnalazioni.

## 0.5.0

- **Guida** nell'app (pulsante *Guida* in basso a sinistra o <kbd>F1</kbd>): tutti i capitoli del manuale con indice, ricerca e screenshot, disponibile anche senza internet.

## 0.4.0

- **Domande**: una chat sulla lezione (risponde da trascrizioni, appunti e slide) o su tutto il corso (dalle sintesi delle lezioni). Le risposte citano le fonti: [F1 00:12:30] riapre la registrazione a quel minuto, [L3] apre la lezione. La conversazione resta salvata nella cartella della lezione e non viene mai inclusa nei pacchetti condivisi; le note personali vanno nel pacchetto solo se lo scegli.

## 0.3.0

- **Ricerca** in tutto l'archivio (titoli, note, trascrizioni, testi delle fonti, sintesi, flashcard), senza badare ad accenti e maiuscole. Un risultato in una trascrizione apre la lezione al minuto giusto.
- **Condividi** una lezione, o un intero corso dal menu del corso:
  - **pacchetto .lezione** per chi usa Lezioni: si apre con doppio clic o trascinandolo nella finestra, con fonti, trascrizioni e sintesi già pronte. Le registrazioni sono escluse di default (pesano e serve il permesso del docente): la trascrizione viaggia comunque;
  - **PDF**: dispensa con sintesi, mappa, flashcard, domande, glossario e, a scelta, le trascrizioni in appendice; si apre la stampa del browser, dove scegliere «Salva come PDF»;
  - **pagina web** in un solo file, leggibile anche dal telefono e senza internet;
  - **Markdown** per Obsidian e NotebookLM;
  - **flashcard per Anki**.
- **Importa lezioni…**: se una lezione c'è già si può lasciarla, sostituirla o tenerle entrambe.

## 0.2.0

- **Elabora con Gemini**: le registrazioni vengono divise dall'app in parti di 20 minuti e trascritte una parte alla volta (anche lezioni di più ore; ogni minuto si paga una volta sola). Se un'elaborazione si interrompe, ad esempio per la quota giornaliera, la successiva riprende dalle parti già fatte. Foto, appunti e PDF vengono letti con formule e descrizione dei grafici, e da tutte le fonti insieme si ottengono sintesi, mappa concettuale, glossario, flashcard e domande d'esame.
- Trascrizione con i minuti cliccabili: l'audio riparte da quel punto. Nella sintesi i riferimenti come [F1 00:12:30] portano alla trascrizione e alla registrazione.
- Una seconda elaborazione riusa le trascrizioni già fatte (si paga solo la sintesi); «Rielabora anche le fonti» rifà tutto. Le versioni precedenti restano in `generati/versioni`.
- Impostazioni: chiave API di Gemini (nel portachiavi), verifica della chiave, scelta dei modelli.
- Formule LaTeX e tabelle nelle trascrizioni e nelle sintesi.

## 0.1.0

- Archivio in una cartella a scelta, con una sottocartella per corso e una per lezione.
- Corsi: creazione, rinomina, eliminazione nel Cestino.
- Lezioni con titolo, data e note; elenco per data, filtro.
- Fonti: trascinamento di file dal Finder / Esplora file, scelta da finestra, incolla di immagini e screenshot, testo scritto o incollato. Anteprima delle foto e ascolto delle registrazioni nell'app.
