<picture>
  <source media="(prefers-color-scheme: dark)" srcset="immagini/cymo-scritta-su-scuro.svg">
  <img src="immagini/cymo-scritta.svg" alt="CYMo" height="56">
</picture>

# Control Your Money

**I soldi sotto il tuo controllo.** CYMo è un programma gratuito per Windows 11 e per i Mac con chip Apple, e anche per Linux (testato su Ubuntu 26.04), che mette insieme i tuoi conti e quelli in comune e ti fa vedere come andranno i prossimi mesi: le entrate che arrivano, le spese fisse, quelle che hai in programma. I dati restano sul tuo computer e non c'è un account da creare.

**[Scarica la beta per Windows, per Mac o per Linux](https://github.com/qbl-labs/CYMo/releases/latest)** · [Il sito, cymo.it](https://cymo.it) · [Privacy](https://cymo.it/privacy)

![La Dashboard di CYMo: quanto puoi ancora spendere questo mese, il disponibile di oggi sopra la riserva, spese fisse, patrimonio e prossime scadenze. Dati di esempio.](immagini/home.png)

## Novità della versione 0.6.4

- **L'aggiornamento non lascia più CYMo a metà,** e se CYMo non si apre o non riesce ad aprire i dati compare una finestra per segnalare il problema.
- **Se i dati sono spariti, vuoti o sostituiti da un file diverso,** CYMo si ferma e lo dice, e se c'è una copia di sicurezza la propone.
- **Corrette alcune falle di sicurezza** nello scambio fra PC e nella lettura dei file.
- **Quando il PC di un'altra persona entra nel gruppo,** le categorie, i budget e le impostazioni di chi c'era già restano come sono.
- **I conti cointestati e quelli dell'altra persona si vedono sul suo PC senza doverli condividere uno per uno,** anche se li hai caricati tu.
- **La stima ISEE legge più documenti,** compreso il prospetto ISEE di Fineco.
- **Da Sincronizza si possono riprendere i dati di prima** dell'ingresso in un gruppo.
- **Un documento rovinato o troppo pesante non blocca più CYMo.**
- **CYMo legge i prospetti del fondo pensione gestito da Capita.**
- **Gli ordini di Amazon da 1.000 € in su si leggono.**

Tutte le novità e le cose da sapere sono nella [pagina della versione 0.6.4](https://github.com/qbl-labs/CYMo/releases/tag/v0.6.4); le novità di tutte le versioni sono in [CHANGELOG.md](CHANGELOG.md).

## Indice

- [Novità della versione 0.6.4](#novità-della-versione-064)
- [Cosa fa](#cosa-fa)
- [Tutte le funzioni](#tutte-le-funzioni)
- [Quali file legge](#quali-file-legge)
- [I tuoi dati e la sicurezza](#i-tuoi-dati-e-la-sicurezza)
- [Installare e cominciare](#installare-e-cominciare)
- [Cosa arriva](#cosa-arriva)
- [Se CYMo non si apre dopo un aggiornamento](#se-cymo-non-si-apre-dopo-un-aggiornamento)
- [Errori e suggerimenti](#errori-e-suggerimenti)

## Cosa fa

Le schermate sono del programma vero, con dati di esempio.

### I prossimi mesi, già oggi

Mese per mese vedi cosa entra e cosa esce: lo stipendio con tredicesima e premi, le spese fisse, quelle che hai prenotato e le entrate che aspetti, e quanto resterà sui conti alla fine di ogni mese. I mesi che scendono sotto la riserva sono in rosso.

![Mese per mese: entrate, uscite, spese pianificate ed entrate previste, saldo a fine mese. Dati di esempio.](immagini/prossimi-mesi.png)

### Posso permettermi questa spesa?

Segni le spese che sai già di dover fare, con una data o «appena possibile», e le entrate che aspetti. Il programma calcola mese per mese quanto ci sarà sui conti e ti dice se ogni spesa è sostenibile senza scendere sotto la riserva che hai scelto. Prima di decidere puoi provare una spesa sul grafico, o mettere a confronto due scelte, come tenere l'auto o cambiarla.

![Il grafico di quanto ci sarà sui conti nei prossimi dodici mesi, con la riserva e il mese più stretto. Dati di esempio.](immagini/permettermi.png)

### Conti in comune, ognuno coi suoi

Carichi i tuoi conti, quelli in comune e, se l'altra persona è d'accordo, i suoi. In ogni pagina scegli cosa guardare: tutto, le spese comuni, le tue o quelle dell'altra persona. Le quote dicono quanto mette ciascuno e se siete in pari, e per i figli e le altre persone che segui vedi quanto costa ciascuno.

![Entrate e uscite del mese divise tra spese comuni, tue e dell'altra persona, con le quote mese per mese. Dati di esempio.](immagini/conti-in-comune.png)

### Budget al mese o all'anno, e perché hai sforato

Dai un budget alle categorie che vuoi tenere d'occhio, al mese o all'anno. Quando una categoria va oltre, un clic sulla riga apre i movimenti di quel mese e vedi subito dove sono andati i soldi. La categoria la scegli una volta per negozio e il programma la ricorda per le spese successive.

![I budget del mese per categoria; a destra i movimenti della categoria scelta. Dati di esempio.](immagini/budget.png)

### Tutti gli abbonamenti, anche quelli dimenticati

Abbonamenti, rate, bollette e assicurazioni li trova il programma, perché lo stesso addebito torna con regolarità, e tu li confermi. In un posto solo vedi quanto ti costano al mese e cosa scade questo mese, anche se sono sparsi su conti e carte diversi. Per quello che paghi a mano puoi farti ricordare la scadenza.

![Le scadenze del mese, il costo fisso al mese per tipo e gli addebiti regolari trovati dal programma da confermare. Dati di esempio.](immagini/abbonamenti.png)

### Quanto ti costa l'energia

Carichi le bollette di luce e gas e vedi quanto spendi in un anno, mese per mese e rispetto all'anno prima. Con i pannelli solari vedi quanto risparmi in bolletta, quanto incassi e quando l'impianto si ripaga. Puoi confrontare il tuo contratto con le offerte di cui scrivi i prezzi, sui tuoi consumi veri.

![La spesa per l'energia degli ultimi dodici mesi, luce e gas, e il rientro dei pannelli solari. Dati di esempio.](immagini/energia.png)

### Tutto il patrimonio in un posto

Conti, investimenti, case, auto, mutui e prestiti fanno il tuo patrimonio netto. Gli investimenti si vedono titolo per titolo, con le tasse stimate se vendessi oggi e senza consigli su cosa comprare. Per una casa in affitto vedi quanto rende davvero, dopo i costi e la rata del mutuo.

![Il patrimonio netto con conti, investimenti, proprietà e debiti, e la redditività di un immobile in affitto. Dati di esempio.](immagini/patrimonio.png)

### L'ISEE, stimato prima

Il programma stima il tuo ISEE prima che tu chieda l'attestazione, e ti mostra quanto pesano i redditi, i conti con gli investimenti e le case. Con «E se...» provi che cosa cambia, per esempio con un reddito diverso o un figlio in più. È una stima che serve a prepararti e non è l'attestazione ufficiale.

![La stima dell'ISEE divisa nelle sue parti: redditi, conti e investimenti, case e immobili. Dati di esempio.](immagini/isee.png)

### Nessuno vede i tuoi conti

Scarichi i file dalla banca e li carichi tu: il programma riconosce il conto dal file, salta i movimenti già caricati e salva prima una copia dei dati. Non si collega alla banca. Le funzioni AI sono facoltative: puoi farne a meno, usarle con un modello sul tuo computer o con un servizio esterno che scegli tu.

![Il caricamento dei file e, sotto, la scelta delle funzioni AI: senza modello, con un modello sul computer o con un servizio esterno. Dati di esempio.](immagini/privacy.png)

## Tutte le funzioni

Sono quelle della versione 0.5.4, con i nomi delle pagine del programma. Dove c'è scritto (AI) serve una funzione AI facoltativa; tutto il resto funziona senza.

| Pagina | Cosa ci trovi |
|---|---|
| **Dashboard** | Quanto hai, quanto puoi ancora spendere nel mese e cosa arriva nei prossimi giorni |
| **Carica file** | In alto a destra su ogni pagina: estratti conto, cedolini, bollette e ordini, con la prova prima di salvare; file di qualunque banca, scegliendo le colonne |
| **Movimenti** | Ricerca e correzione dei movimenti |
| **Andamento** | Il mese con entrate, uscite, dove vanno i soldi, budget e confronto col mese prima; l'anno mese per mese; lo stipendio nel tempo, lordo e netto |
| **Budget e fisse** | Spese fisse riconosciute dal programma e promemoria dei pagamenti; spese pianificate con la previsione dei conti; cambio auto e scelte a confronto; bollette e fornitori sui tuoi consumi; energia, fotovoltaico e batteria. La domanda scritta a parole (AI) e le bollette di fornitori non letti (AI) |
| **Famiglia** | Quote e spese comuni, conti con terzi; figli e assegni, con l'assegno unico nella previsione; investimenti per i figli a confronto; polizze e rimborsi sanitari; stima dell'ISEE con simulatore |
| **Patrimonio** | Conti, anche chiusi o in valuta; patrimonio netto; più immobili e più auto; mutui e finanziamenti con il piano di rimborso; investimenti titolo per titolo; redditività di un bene |
| **Da sistemare** | Le cose che aspettano una tua scelta: categorie dei negozi, anche a gruppi o con una proposta automatica (AI); ordini collegati ai movimenti, resi e rimborsi, addebiti doppi, spostamenti tra conti |
| **Assistente** | Cerca e corregge a parole (AI) |
| **Più PC e dati** | Gli stessi dati su più PC, cifrati, attraverso il sito di CYMo oppure a mano con un file; password facoltativa sui dati, anche con Windows Hello; copia dei dati |
| **Impostazioni** | «Adatta CYMo a te» decide le pagine del menù; funzioni AI, posta collegata, aspetto chiaro o scuro, categorie, carte di credito, guida |

## Quali file legge

Il programma legge da solo i documenti di queste società. Per il file di un'altra banca scegli tu le colonne la prima volta.

| Argomento | Cosa legge |
|---|---|
| **Banche e conti** | Fineco (movimenti in Excel, anche della carta di credito e dei conti in valuta), Intesa Sanpaolo (estratto conto trimestrale in PDF e «Lista operazioni» in Excel), Revolut (estratti conto, anche del deposito). Contanti e buoni pasto si scrivono a mano |
| **Investimenti e cripto** | Fineco (portafoglio e movimenti del dossier titoli), Kraken (registro delle operazioni), KID e schede mensili dei fondi di iShares, Vanguard, SPDR e Amundi |
| **Acquisti online** | Amazon (storico degli ordini, anche dei libri Kindle), PayPal (Report attività in CSV o PDF), Klarna (acquisti e rate), AliExpress (ordini in PDF). Se colleghi la tua email, anche le ricevute di Amazon, PayPal, Klarna, AliExpress ed eBay (per ora non con Outlook e Hotmail) |
| **Energia** | Octopus Energy (bollette della luce e del gas), inverter ZCS e file di altre marche. Le bollette di altri fornitori si leggono dal riquadro standard «scontrino dell'energia» |
| **ISEE** | Certificazione Unica |

La tua banca non c'è? [Faccelo sapere](#errori-e-suggerimenti): i formati nuovi arrivano anche in base alle segnalazioni.

## I tuoi dati e la sicurezza

- **Dove stanno.** Movimenti, saldi, documenti e impostazioni restano sul tuo computer, nella cartella `Documenti\CYMo`. Non c'è un account e il programma non raccoglie dati su come lo usi.
- **Password.** Puoi mettere una password sui dati e aprirli anche con Windows Hello.
- **Più PC.** Se scegli di sincronizzarli dal sito di CYMo, i dati partono dal tuo PC già cifrati e il sito non li può leggere. Puoi anche scambiarli a mano, con un file cifrato.
- **Cosa va in rete.** Il programma va in rete per gli aggiornamenti, per i cambi delle valute e per prezzi e notizie dei titoli che hai: a quei servizi arriva il codice o il nome del titolo, mai quantità o importi. Va in rete anche per ciò che colleghi tu.
- **AI.** Senza AI, o con l'AI sul tuo computer, nessun dato va a un servizio di intelligenza artificiale esterno. Se scegli un servizio esterno, il programma te lo dice prima e gli manda solo ciò che serve.

L'elenco completo è nella pagina [Privacy](https://cymo.it/privacy).

## Installare e cominciare

1. **Scarichi CYMo** da [cymo.it](https://cymo.it) oppure dalla pagina [Releases](https://github.com/qbl-labs/CYMo/releases/latest). Il file da aprire è quello che finisce con `-setup.exe` su Windows, con `.dmg` sul Mac e con `.AppImage` su Linux; gli altri servono al programma per aggiornarsi e non vanno scaricati a mano.
2. **Lo installi.** Su Windows non servono i permessi di amministratore. Windows può mostrare l'avviso «Windows ha protetto il PC», perché l'installatore non ha ancora un certificato a pagamento: scegli «Ulteriori informazioni» e poi «Esegui comunque». Su cymo.it c'è l'impronta SHA-256 per controllare che il file sia quello giusto. Sul Mac trascini CYMo nelle Applicazioni; la prima volta il Mac avvisa che non può verificarlo, e lo apri da Impostazioni di Sistema, «Privacy e sicurezza», «Apri comunque». Su Linux il file `.AppImage` è un file solo: lo metti in una cartella tua, gli dai il permesso di essere eseguito dalle sue proprietà e lo apri. È costruito su Ubuntu 24.04 ed è testato su Ubuntu 26.04; sulle altre versioni di Linux può funzionare, ma non è stato testato. Serve un computer a 64 bit con processore Intel o AMD.
3. **Prendi gli estratti conto** dal sito o dall'app della tua banca.
4. **Li carichi.** Il programma riconosce il conto da solo. Se carichi due volte lo stesso periodo, i movimenti non si contano due volte.

Il programma si aggiorna da solo; in Impostazioni puoi scegliere che prima te lo chieda.

## Cosa arriva

CYMo è una beta: tutto ciò che c'è funziona, e altre funzioni sono in sviluppo. Le date sono prudenti.

| Quando | Cosa |
|---|---|
| **Entro dicembre 2026** | Dati di costo e composizione dei fondi da una fonte nuova; schede complete per ogni tipo di titolo |
| **Entro giugno 2027** | File del Portale Consumi di ARERA; cambi di tutte le valute; Intesa Sanpaolo con carte e valute; titoli scritti a mano, Degiro e Coinbase; polizze, buoni postali e oro; installazione dal Microsoft Store; sincronizzazione da PC a PC nella stessa rete |
| **Da luglio 2027** | Tredicesima parziale ed entrate stagionali; coppie senza conto comune; scelte a confronto anche per mutuo, affitto e lavori; ISEE per altri familiari |

Il piano completo è su [cymo.it](https://cymo.it).

## Se CYMo non si apre dopo un aggiornamento

Questa sezione serve se, dopo un aggiornamento, CYMo mostra a ogni apertura il messaggio «CYMo non è riuscito ad aprire i dati». Può succedere quando il programma viene riaperto mentre l'aggiornamento sta ancora copiando i file: una parte del programma resta alla versione precedente. I dati si trovano in una cartella separata, e questi passi non li cancellano.

1. **Chiudi CYMo e riaprilo.** Se compare la richiesta di aggiornare, scegli «Sì». CYMo si chiude, si aggiorna e si riapre da solo: può volerci più di un minuto, e fino ad allora non va riaperto.
2. **Se la richiesta non compare, installa di nuovo CYMo.** Chiudi il programma, scarica l'ultima versione da [cymo.it](https://cymo.it) e installala sopra quella che c'è già. Se l'installatore chiede che cosa fare della versione presente, scegli «Non disinstallare» oppure, se è la stessa versione, «Aggiungi/reinstalla componenti». Se resta segnata la scelta «Disinstalla prima di installare», l'installazione riesce lo stesso e i dati rimangono, purché non si metta il segno su «Cancella i dati dell'applicazione».
3. **Se il messaggio compare ancora, scrivi a ciao@cymo.it** e allega il file `app.log`. Su Windows si trova incollando `%USERPROFILE%\Documents\CYMo` nella barra dell'indirizzo di Esplora file. Se il computer usa OneDrive, questa cartella è diversa da quella che si apre con «Documenti». Il file è cifrato: possono leggerlo solo chi conosce la password dei dati e chi sviluppa CYMo.

Non cancellare la cartella `CYMo` che contiene i dati.

## Errori e suggerimenti

Nel programma c'è «Segnala o suggerisci»: scrivi cosa è successo o cosa vorresti, vedi esattamente cosa parte e lo mandi tu. Puoi anche scrivere a ciao@cymo.it.

## Cosa c'è in questo repository

Qui ci sono la presentazione e i pacchetti da installare. Il codice sorgente non è pubblico.

CYMo prepara numeri e previsioni: non è una consulenza finanziaria o fiscale.

[Privacy](https://cymo.it/privacy) · [Condizioni d'uso](https://cymo.it/terms)
