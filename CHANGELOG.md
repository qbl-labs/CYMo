# Novità delle versioni di CYMo

Cosa cambia a ogni versione di Control Your Money, dalla più recente. Ogni versione ha anche la sua pagina in [Releases](https://github.com/qbl-labs/CYMo/releases), con il file da scaricare e le cose da sapere prima di usarla.

## 0.6.4, 24 dicembre 2026

Cosa cambia rispetto alla 0.6.2. Il file da scaricare è nella [pagina della versione 0.6.4](https://github.com/qbl-labs/CYMo/releases/tag/v0.6.4).

Questa versione contiene anche tutte le novità della 0.6.3.

- **L'aggiornamento non lascia più CYMo a metà.** Finché non ha finito, la finestra resta sullo schermo e lo dice. Se un file resta bloccato per più di 30 secondi, CYMo resta intero alla versione di prima.
- **Quando CYMo non si apre o non riesce ad aprire i dati, compare una finestra per segnalare il problema.** Mostra il testo che viene inviato, che non contiene il tuo nome, i tuoi importi, i nomi dei file né il registro del programma.
- **Se al posto dei dati protetti trova un file non protetto, CYMo si ferma, lo dice e lo apre solo dopo la tua conferma.**
- **Se i dati sono spariti o vuoti e il portachiavi del computer è chiuso, CYMo dice che la copia di sicurezza c'è.** Il pulsante è «Sblocca il portachiavi» su Linux e «Riprova» sul Mac, e CYMo ricomincia da zero solo se lo scegli tu.
- **CYMo non cancella più la chiave di «Ricorda su questo PC» quando sparisce il file che serve ad aprire i dati protetti.** Se il file torna al suo posto, i dati si riaprono senza password.
- **Sul Mac, se il Portachiavi è chiuso all'avvio, CYMo lo dice prima di aprire un file dei dati che non riconosce.**
- **Per chi non riesce ad aprire CYMo dopo un aggiornamento c'è una pagina di aiuto** con i passi per ripartire, su cymo.it e in fondo a queste note.
- **Se un conto visto in due resta bloccato dopo un cambio di chiave,** il tuo PC lo riconosce e rimette la sua chiave. Se qualcuno resta fuori da un conto, compare una voce in «Da sistemare».
- **Una copia vecchia dei dati ricaricata non manda più agli altri PC del gruppo le modifiche che aveva in attesa,** che coprivano quelle più nuove.
- **Corrette alcune falle di sicurezza nello scambio fra PC e nella lettura dei file,** compresi i PDF e il ricaricamento di una copia dei dati. Le librerie che leggono i PDF e che proteggono i dati sono aggiornate.
- **Gli ordini di Amazon da 1.000 € in su si leggono.** Prima CYMo li scartava perché la cifra ha la virgola delle migliaia.
- **Altre correzioni:** gli importi in valuta, il pulsante «Annulla» dell'Assistente, i file di Amazon ricaricati, le voci «Solo io» nello scambio fra PC, il costo dei certificati Vontobel e l'avviso quando i dati non sono più protetti.
- **Quando il PC di un'altra persona entra nel gruppo, le categorie, i budget e le impostazioni di chi c'era già restano come sono.**
- **I conti cointestati e quelli dell'altra persona si vedono sul suo PC senza doverli condividere uno per uno,** anche se li hai caricati tu.
- **I budget proposti li calcola un solo PC del gruppo e gli altri li ricevono,** così sull'altro PC non si rifanno né si tolgono a ogni apertura.
- **Il nome di un conto «Solo io» non arriva più all'altra persona con la chiusura di un altro conto.** Vale per i gruppi creati da adesso.
- **Se manca la corrente mentre attivi o togli la password,** CYMo non propone più una copia più vecchia a dati che sono sani.
- **La pagina di Sincronizza non resta più senza uscita quando inviti un altro PC.** Se CYMo sta sincronizzando lo dice, tiene il menù e si apre da sola quando ha finito, e il codice dell'invito compare appena è pronto.
- **Da Sincronizza si possono riprendere i dati di prima** dalla copia fatta prima di entrare in un gruppo, se dopo l'ingresso i conti non ci sono più.
- **La password sui dati si attiva solo dopo che l'archivio di un ripristino è protetto.** Se CYMo non riesce a proteggerlo, la pagina dice quale archivio è e perché.
- **I documenti si leggono in un processo separato, con limiti di tempo e di memoria, che al programma rimanda soltanto dati,** così un file rovinato o troppo pesante non blocca CYMo.
- **Se un altro programma tiene occupato il file dei dati,** CYMo aspetta e riprova invece di proporre una copia più vecchia.
- **Se un altro programma tiene aperto il file della richiesta della password,** CYMo non propone più di ripartire da una copia più vecchia: la pagina offre «Riprova».
- **Un documento rovinato o troppo pesante non blocca più CYMo:** la lettura si ferma, la pagina dice che il file non è leggibile e gli altri file caricati insieme si leggono lo stesso.
- **Il cambio di una valuta nuova arriva subito,** dal file giornaliero della Banca centrale europea.
- **La stima ISEE legge il prospetto ISEE di Fineco,** le Certificazioni Uniche, i valori della DSU e i prospetti di banca fatti a tabella. Conta la casa una volta sola, usa le caselle del modulo INPS e tiene nella stima dell'anno dopo chi vive con voi.
- **In Energia un intervento detraibile può avere un «Anno della prima rata»** diverso dall'anno del pagamento. I conti in valuta usano i cambi ufficiali e in Proprietà c'è il campo della rendita catastale.
- **CYMo legge i prospetti annuali del fondo pensione gestito da Capita.**
- **Un titolo venduto tutto vale zero anche se il file della banca non riporta il prezzo,** e lo stesso vale per le vendite parziali.
- **Corretti otto errori di calcolo in casi particolari,** per esempio lo stesso titolo in due dossier o il premio sanitario contato due volte.
- **Il totale delle bollette Octopus si legge con il segno e tutte le cifre.**
- **Una spesa pianificata scritta a parole (AI) si compila solo con importi e mesi che si leggono nella domanda.** Ciò che non si trova resta vuoto.
- **La Dashboard si apre più in fretta con archivi grandi,** e il pulsante «Rinomina» di Sincronizza non esce più dalla riga.

## 0.6.2, 16 dicembre 2026

Cosa cambia rispetto alla 0.6.1. Il file da scaricare è nella [pagina della versione 0.6.2](https://github.com/qbl-labs/CYMo/releases/tag/v0.6.2).

- **CYMo c'è anche per Linux.** È un file solo, da aprire senza installarlo, ed è testato su Ubuntu 26.04. Su Ubuntu si può aggiungere al menù delle applicazioni.
- **Carica file legge gli estratti in OFX, QIF e CAMT.053,** anche con estensione .qfx o dentro uno .zip, senza chiedere le colonne.
- **I movimenti si esportano in CSV o in Excel,** con i filtri della pagina. I riepiloghi di Mese e Anno si salvano in PDF.
- **Nei campi password c'è «Mostra password».**
- **Acquisti confronta l'importo dell'ordine con il pagamento.** Il filtro «Importo da controllare» mostra gli ordini con un pagamento di importo diverso dal totale, e «La differenza è giusta» conferma quelli corretti.
- **La stima ISEE chiede prima di completare o confermare i redditi.** Nella pagina la stima è prima dello storico ISEE.
- **Mese e Dashboard scrivono «Nessun dato caricato» per un mese senza estratti,** e nei confronti compare «Mancano i dati» al posto degli zeri. Le spese senza categoria sono incluse nei totali. Nella Dashboard la cifra da spendere è «secondo i budget che hai scelto» e la previsione a 12 mesi è «rispetto a oggi».
- **Sette pagine hanno i riquadri in un ordine nuovo,** con le cifre principali in alto: Stima ISEE, Carica file, Bollette e fornitori, Stipendio nel tempo, Fondi pensione, Mese e Investimenti.
- **Le pagine con molti dati si aprono più in fretta:** ricerca nei movimenti, Sincronizza, Dashboard e abbonamenti doppi.
- **La retta del nido si riconosce anche con i pagamenti su più conti,** e gli importi interi si arrotondano allo stesso modo in tutto il programma.
- **Nei debiti il capitale restituito e i mesi di soli interessi non possono essere negativi,** e il riquadro «Conti con terzi» distingue le rate, ciò che devi restituire e ciò che devi riavere.
- **Prima di ricostruire i dati ricevuti dagli altri computer del gruppo, CYMo fa una copia di sicurezza.**
- **Se chiudi CYMo e lo riapri subito, la finestra aspetta che il programma di prima finisca** e non resta ferma sulla schermata di attesa.
- **L'attivazione della password sui dati riesce anche se CYMo sta ancora lavorando in sottofondo.** Se chiudi CYMo e il lavoro finisce, l'attivazione non si annulla, e se non riesce lo dice un avviso quando lo riapri.
- **Se la 0.6.1 ha lasciato l'attivazione della password a metà, dopo aver inserito la password i dati si aprono, completi.** Movimenti, voci divise e gruppo ci sono ancora. Un avviso dice che la password dei dati non è stata attivata e come attivarla da Impostazioni → Password.
- **I dati interi dopo una chiusura brusca non vengono più creduti rovinati.** Se CYMo si fermava mentre scriveva, poteva proporre, a ogni apertura, di ripartire dall'ultima copia di sicurezza, che toglie dalla vista gli ultimi salvataggi. Adesso i dati si aprono com'erano.
- **Un file con importi oltre il limite, o un archivio compresso rovinato, viene rifiutato con una spiegazione.** Se nei dati ci sono già movimenti così, CYMo si apre lo stesso e puoi ripartire dalla copia di sicurezza precedente.
- **Sul Mac, con «Esci» dal Dock si spegne anche il servizio di CYMo.**
- **Sul Mac i file si caricano anche quando CYMo non riesce a leggere la sua chiave nel Portachiavi:** la copia di sicurezza si fa senza firma. Se la cartella dei dati sta dentro una cartella condivisa, non eredita più i permessi di accesso di quella cartella.
- **I testi del programma e la guida sono riscritti** con frasi che descrivono la funzione. Il pulsante di caricamento si chiama «Carica» ovunque, i giroconti hanno questo nome in tutte le pagine e si parla di criptovalute.

## 0.6.1, 14 dicembre 2026

Cosa cambia rispetto alla 0.6.0. Il file da scaricare è nella [pagina della versione 0.6.1](https://github.com/qbl-labs/CYMo/releases/tag/v0.6.1).

- **Corretto un difetto di sicurezza della 0.6.0 che riguarda la password sui dati.** Conviene aggiornare.
- **Altre correzioni di sicurezza:** sulle copie di riserva dei dati, sui permessi dei file sul Mac, sulle risposte che arrivano dal sito di scambio e sui file fatti apposta per bloccare il programma.
- **Dove un numero manca, CYMo adesso lo dice e spiega perché,** invece di mostrare zero. Vale per Mese, fondi pensione, patrimonio, ISEE e costi dei fondi.
- **Nella pagina Investimenti** si legge a quando risalgono i prezzi, e il netto se vendi è distinto dal guadagno.
- **Gli errori sui file caricati sono scritti in italiano** e dicono cosa non va.
- **Se un aggiornamento non si installa, CYMo riparte com'era e lo dice,** invece di restare fermo a ogni apertura.
- **Sul Mac puoi cercare una parola nella pagina con Cmd+F.**

## 0.6.0, 14 dicembre 2026

Cosa cambia rispetto alla 0.5.4. Il file da scaricare è nella [pagina della versione 0.6.0](https://github.com/qbl-labs/CYMo/releases/tag/v0.6.0).

- **CYMo c'è anche per Mac,** sui computer con chip Apple e macOS 13.5 o successivo. È lo stesso programma, e un Mac può stare nello stesso gruppo di un PC.
- **La pagina Investimenti è rifatta.** I numeri principali sono in cima, i titoli sono raggruppati per dossier e per tipo di strumento e puoi filtrarli. Per ogni dossier scegli come è tassato, e in un dossier cointestato dici di chi è ogni titolo.
- **C'è la pagina dei fondi pensione,** dentro Patrimonio. Carichi i prospetti del fondo e vedi quanto hai versato, quanto vale e come è andato nel tempo.
- **CYMo legge più file di Fineco:** l'estratto conto trimestrale in PDF, l'export della carta di credito e, fra i movimenti, acquisti, vendite, cedole e dividendi dei titoli.
- **L'estratto Revolut che mette insieme conto e deposito adesso si carica.** Prima CYMo lo rifiutava per intero.
- **Lo stipendio è diviso fra base ed extra.** Tredicesima e premi arrivati nello stesso bonifico compaiono su una riga a parte.
- **Per l'ISEE CYMo legge le DSU e le attestazioni che hai già presentato,** ne tiene lo storico e le confronta con i suoi dati. Legge anche la Certificazione Unica scaricata dal Cassetto fiscale.
- **Le bollette dicono se sono pagate.** CYMo abbina ogni bolletta di luce e gas al suo addebito e stima gli importi dei mesi che vengono guardando la stagione.
- **Gli ordini online trovano il pagamento con più precisione,** anche quando hai pagato da un conto in un'altra valuta. La lettura delle email degli ordini sbaglia meno articoli e prezzi.
- **I PC del gruppo si tengono aggiornati da soli:** CYMo controlla se un altro ha scritto qualcosa di nuovo e lo scambia poco dopo.
- **Puoi creare una categoria nuova mentre scegli,** dalla tendina stessa.
- **In «Da sistemare» puoi dire che un documento o un movimento non ci sarà,** e CYMo smette di chiederlo. Se tu e l'altra persona avete scritto la stessa casa, ti chiede se è la stessa.
- **La finestra di Windows si comporta da programma:** il tasto destro apre il menù di CYMo al posto di quello del browser.
- **Corretto un blocco all'avvio** in cui la finestra di Windows poteva restare sulla schermata di attesa.

## 0.5.4, 10 dicembre 2026

Cosa cambia rispetto alla 0.5.3. Il file da scaricare è nella [pagina della versione 0.5.4](https://github.com/qbl-labs/CYMo/releases/tag/v0.5.4).

- **Puoi togliere dal PC dell'altra persona le cose tue che le erano arrivate.** Con le versioni 0.5.0 e 0.5.1 alcune cose che tenevi solo per te sono state mandate anche all'altra persona. Adesso CYMo le cerca e, se ne trova, te le mostra in «Da sistemare». Se premi «Toglile dal suo PC», spariscono dal suo PC al prossimo scambio, mentre sui tuoi restano come sono, solo per te.
- **La cifratura usa una libreria riconosciuta.** I dati che si scambiano i PC del gruppo e le chiavi della banca sono protetti con `cryptography`, una libreria usata e controllata da moltissimi programmi, al posto del codice scritto da noi. I dati e gli scambi che hai già restano leggibili.
- **CYMo è più difficile da bloccare con un file costruito apposta.** Un vecchio file Excel rovinato o un testo importato molto lungo non possono più fermarlo o rallentarlo. La finestra di CYMo, poi, ricontrolla di parlare davvero con il programma prima di usare la chiave che li collega.
- **«Carica file» è in alto a destra su ogni pagina.** Da lì si caricano estratti conto, cedolini, bollette e ordini. Il pulsante principale della pagina è «Scegli i file», e «Importa» compare solo quando hai scelto i file.
- **Gli acquisti copiati da un sito si incollano su «Acquisti e ordini».** Per esempio la pagina «Acquisti» di Klarna: la copi per intero e la incolli lì, accanto agli acquisti già abbinati.
- **Le Impostazioni sono più ordinate.** Ogni pagina ha i suoi riquadri separati e, quando è lunga, una barra in alto per saltare alle sezioni.
- **Le email dei negozi che non sono ordini non diventano più acquisti.** Prima una richiesta di confermare un pagamento o un resoconto mensile poteva comparire fra gli ordini.
- **Un fornitore che addebita luce e gas a parte compare come due spese fisse,** una per la luce e una per il gas.
- **Dalla prossima versione l'aggiornamento non ti ferma.** Mentre CYMo scarica una versione nuova vedi una barra in fondo alla pagina e puoi continuare a usarlo; poi compare una schermata di CYMo al posto delle finestre di Windows e il programma si riapre da solo. Questo vale per gli aggiornamenti dopo la 0.5.4, perché a gestirli è la versione già installata.

## 0.5.3, 9 dicembre 2026

Cosa cambia rispetto alla 0.5.2. Il file da scaricare è nella [pagina della versione 0.5.3](https://github.com/qbl-labs/CYMo/releases/tag/v0.5.3).

- **Gli aggiornamenti automatici funzionano anche con la password sui dati.** Prima CYMo ti chiedeva «Aggiornare adesso?» a ogni versione, anche se avevi scelto «Automatici». Adesso aspetta che tu abbia sbloccato i dati e poi si aggiorna da solo. Se non riesci a sbloccarli dopo tre tentativi, o se CYMo non riesce ad aprirsi, te lo chiede, così una correzione può arrivarti lo stesso.
- **La scelta «Automatici» vale per il PC su cui la fai.** Prima un altro PC del gruppo poteva cambiarla anche sul tuo.
- **La chiave di riserva si vede sempre.** Se la connessione cadeva proprio mentre creavi il gruppo, CYMo poteva andare avanti senza mostrartela.
- **Se l'altra persona ha scritto un tuo ricovero e te lo fa vedere, quello che fai tu resta tuo.** In un caso raro la tua correzione poteva arrivare anche a lei, e se lo toglievi poteva sparire anche dal suo PC.
- **CYMo ti avvisa se un vecchio file si legge senza password.** Succede solo se in passato i dati si erano danneggiati e CYMo ne aveva messo da parte una copia. La trovi in «Da sistemare» e scegli tu se tenerla o eliminarla.
- **Le parti di altri autori dentro CYMo sono più controllate.** Ogni libreria è in un elenco approvato, e prima di ogni versione si controlla se ha difetti di sicurezza noti.

## 0.5.2, 8 dicembre 2026

Cosa cambia rispetto alla 0.5.1. Il file da scaricare è nella [pagina della versione 0.5.2](https://github.com/qbl-labs/CYMo/releases/tag/v0.5.2).

Riguarda chi sincronizza CYMo con un'altra persona.

- **Chi ti paga lo stipendio resta tuo.** Con la 0.5.1 tutto il gruppo riceveva chi ti paga lo stipendio, di chi sono i cedolini e le date di acquisto dei titoli che scrivi a mano, anche se tenevi tutto su «Solo io». Adesso ognuna di queste cose la vede solo chi hai scelto tu.
- **La tua Certificazione Unica resta tua,** anche se l'altra persona ti fa vedere la sua stima ISEE. Prima, in quel caso, il tuo reddito le arrivava.
- **Nella stima ISEE fatta in due, ogni Certificazione Unica va sotto la persona giusta,** anche se ognuno carica la sua dal proprio PC.
- **Se avete una cosa con lo stesso nome, ognuno ha la sua.** Se tutti e due avete scritto una «Casa» e l'altra persona cancella la sua, la tua resta. Prima poteva sparire anche la tua.
- **Se correggi una cosa tua che ha scritto l'altra persona,** come un cedolino o un ricovero, la correzione resta tua e a lei rimane quello che aveva scritto.
- **Gli ordini tolti si comportano allo stesso modo su tutti i tuoi PC.** Se togli il tuo e l'altra persona ti fa vedere lo stesso ordine, al suo posto torna il suo con i suoi articoli.

Se arrivi dalla 0.5.0, leggi anche [cosa è cambiato con la 0.5.1](https://github.com/qbl-labs/CYMo/releases/tag/v0.5.1).

## 0.5.1, 8 dicembre 2026

Cosa cambia rispetto alla 0.5.0. Il file da scaricare è nella [pagina della versione 0.5.1](https://github.com/qbl-labs/CYMo/releases/tag/v0.5.1).

### Se usi più PC

- **Non si perde più niente quando CYMo rifà i dati.** A volte, dopo uno scambio, CYMo deve rimettere insieme i dati da capo. Con la 0.5.0 in quel momento potevano sparire le parti dei movimenti divisi a mano, i conti creati a mano e alcuni giroconti. Adesso restano, e prima di rifare i dati CYMo ne salva una copia fra le copie di sicurezza.
- **Note e categorie restano al loro posto.** Se due PC caricano estratti dello stesso conto con giorni in comune prima di essersi scambiati i dati, una nota o una categoria poteva finire sul movimento accanto. Adesso resta sul suo. Al primo scambio dopo l'aggiornamento CYMo rimette al posto giusto quelle che si erano spostate, quindi qualche nota o categoria può cambiare movimento: è la correzione.
- **Senza internet non si perde niente.** Ciò che scrivi o carichi resta sul PC e parte verso gli altri quando torna la rete. Prima poteva sparire, anche se CYMo diceva che era salvato.
- **Togliere un PC dal gruppo funziona fino in fondo.** Il PC tolto non riceve più le chiavi nuove, chi resta nel gruppo continua a leggere gli altri e il foglio della chiave di riserva resta buono. Un gruppo che con la 0.5.0 si era fermato riparte quando tutti i PC sono aggiornati.
- **Una modifica fatta mentre i PC si scambiano i dati arriva agli altri,** anche quando nello stesso momento cambia la chiave di un conto.
- **Un dato malformato arrivato da un altro PC non blocca più lo scambio:** CYMo lo mette in «Da sistemare» e continua.
- **Se rimetti sul PC una copia vecchia della cartella dei dati,** CYMo se ne accorge e te lo dice, invece di scrivere modifiche che gli altri PC ignorerebbero.
- **Chi salva mentre CYMo scambia i dati aspetta** fino a 30 secondi, invece di ricevere un errore dopo 5.
- **La pagina Sincronizza è rifatta:** «Aggiungi un PC» si apre in una finestra a parte e il modo di sincronizzare si cambia con un pulsante.

### Sicurezza e privacy

- **Le cose «Solo io» restano tue.** Con la 0.5.0, se sincronizzavi CYMo con un'altra persona e lei ti faceva vedere il suo stipendio, anche il tuo poteva arrivare a lei, pur essendo rimasto su «Solo io». Poteva succedere con le cose personali, come lo stipendio o una polizza, e non con i conti. Adesso ciò che aggiungi resta «Solo io» finché non scegli tu di farlo vedere, tranne i casi che trovi più sotto in «Cosa sapere prima di usarla».
- **Le copie di sicurezza seguono sempre la password.** Con la 0.5.0 alcune copie dei dati potevano restare leggibili senza password. Adesso si proteggono da sole, anche se la corrente va via mentre CYMo ci sta lavorando.
- **La finestra non manda più niente a Microsoft per conto suo** quando si apre. Prima mandava un numero che riconosce l'installazione.
- **Corretti altri difetti di sicurezza** nel programma e nelle librerie della finestra. Nessuno di questi faceva uscire dati dal PC.

### Il resto

- **Il logo sulla barra di Windows:** in alcuni casi al suo posto compariva un foglio bianco.
- **Apertura più chiara e più rapida:** mentre CYMo si apre, la finestra dice cosa sta facendo, e fra la pagina d'ingresso e la Dashboard non si aspettano più 10-15 secondi.
- **Abbonamenti pagati due volte:** se lo stesso abbonamento risulta pagato due volte, compare un avviso in cima a Spese fisse e in «Da sistemare». Canali o prodotti diversi dello stesso venditore non contano come doppi.
- **Energia:** per chi ha un impianto ZCS il consumo di casa si conta allo stesso modo in tutti i giorni, senza le perdite di inverter e batteria.

## 0.5.0, 6 dicembre 2026

La prima versione pubblica di CYMo, in beta. Tutto quello che contiene è descritto nella [pagina della versione 0.5.0](https://github.com/qbl-labs/CYMo/releases/tag/v0.5.0).
