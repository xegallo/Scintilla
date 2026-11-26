# Scintilla — piano della versione 4: linee temporali ed effetto Westworld

26 novembre 2026 · ramo `versione-4` · Fonti: `note/scheda-progetto-v2.md`, `note/scene-v1.md`, `note/lettura-claude-2026-11-26.md`, testo dei 21 capitoli.

## Obiettivo

La versione 4 fa due cose, in quest'ordine:

1. **Consolida le linee temporali.** Ogni capitolo appartiene a una sola linea, ha un orologio preciso e una fonte da cui Ka-Vin può ricostruirlo. Fra le linee non ci sono contraddizioni.
2. **Costruisce l'effetto Westworld.** Il lettore crede contemporanee linee che non lo sono. In seconda lettura ogni scena resta vera, ma cambia significato.

Le due cose sono legate: l'inganno funziona solo se gli orologi sono rigorosi. Un errore di cronologia il lettore attento lo prende per un indizio, e smette di fidarsi.

## Le quattro linee (nuova definizione)

Rispetto alla v2 cambia il criterio: le linee si dividono per **personaggio**, non più per luogo.

| Linea | Cosa copre | Orologio | Fonte per Ka-Vin | Capitoli |
| --- | --- | --- | --- | --- |
| **T0** | prima della mattina del risveglio: Bedford, il premio, lo scarto di Vance | giorni prima → sera prima del Sigillo | da creare per 2 e 3; log di Vance per 13 | 2, 3, 13 |
| **T1** | Vince, dal risveglio alla morte | giorno del Sigillo, 6:13 → 17:56 | occhiali RA di Vince | 8, 9, 10, 12, 14, 15, 19 |
| **T2** | Mira, dal risveglio alla criogenia | alba del Sigillo → settimane dopo | occhiali RA di Mira, poi sorveglianza e diario dell'L-022 | 4, 5, 6, 17, 18 (prima parte) |
| **T3** | Ka-Vin | Ciclo 1.44.x, prima dell'1.44.21 | narrazione diretta | 1, 7, 11, 16, 18 (finale), 20, 21 |

**Cosa cambia rispetto alla v2.** Il cap. 4 passa da t1 a **T2**: è il risveglio di Mira, e T2 comincia lì, non sulla soglia dell'Arca. T1 diventa la linea di Vince sola. Così T1 e T2 nascono nello stesso istante (la sveglia nel letto di Bedford) e si separano davanti al lettore.

**Sequenza di lettura attuale.** 1 T3 · 2 T0 · 3 T0 · 4 T2 · 5 T2 · 6 T2 · 7 T3 · 8 T1 · 9 T1 · 10 T1 · 11 T3 · 12 T1 · 13 T0 · 14 T1 · 15 T1 · 16 T3 · 17 T2 · 18 T2→T3 · 19 T1 · 20 T3 · 21 T3.

## Fase 1 — Cronologia maestra

Prima di toccare il testo, un file `note/cronologia-v4.md` con una riga per ogni scena: linea, ora o data interna, luogo, fonte, capitolo. È lo strumento di controllo per tutto il resto.

**Orologio di T1 (Vince), da fissare.**

| Ora | Evento | Cap. | Problema |
| --- | --- | --- | --- |
| 6:13–6:52 | risveglio con la febbre, Mira già partita | 8 | — |
| 6:55–8:12 | esodo, 120 miglia | 9 | — |
| tarda mattina | il blocco, 1200 yarde | 10 | manca la cornice degli occhiali |
| oggi ~14:31 | X-000 blindata (`LOCKDOWN 03:28:14`) | 12 | deciso di anticiparlo alla tarda mattina: va ricalcolato il contatore |
| pomeriggio | Matthews, «Lei non sa chi sono io» | 14 | tutto in corsivo, senza cornice |
| tardo pomeriggio | messaggio a Mira «fuori Washington… non ce la faccio per le 18:00» | 15 | se alle 17:56 è a 1 km dall'L-022 (Pittsburgh), il messaggio deve partire da più vicino, oppure serve un viaggio di ~250 miglia fra 15 e 19 |
| 17:56 | morte al checkpoint dell'L-022 | 19 | — |

Da verificare anche: a che ora si sigilla l'X-000 rispetto all'L-022 (18:00), e dove sta Bedford.

**Orologio di T2 (Mira), da fissare.**

| Momento | Evento | Cap. |
| --- | --- | --- |
| alba, prima delle 6:13 | risveglio, bagagli, parte lasciando Vince addormentato | 4 |
| mattina | ingresso nell'L-022, consegna della sacca | 5 |
| giorni dopo | la camera pulita | 6 |
| settimane dopo | arriva il messaggio di Vince | 17 |
| settimane dopo | criogenia | 18 |

**Punti di sincronia fra le linee.** Sono le cerniere che il lettore usa per allineare le linee; vanno resi esatti.

| Cerniera | Linee | Capitoli | Da sistemare |
| --- | --- | --- | --- |
| La sveglia di Bedford | T1 ↔ T2 | 4 ↔ 8 | Mira esce prima delle 6:13; nel cap. 8 Vince trova i segni della sua partenza |
| Le 18:00 del Sigillo | T1 ↔ T2 | 15, 19 ↔ 5–6 | resta fuori scena in T2, di proposito (vedi inganno secondario): nessun ancoraggio comune prima del cap. 19 |
| Il messaggio di Vince | T1 → T2 | 15 → 17 | il ritardo di settimane ha bisogno di una causa nel tempo di Mira (proposta: il tecnico grigio lo trattiene per «purezza», da seminare nel cap. 6) |
| Il bracciale su Vader | T0 → T1, T2 | 3 → 8, 17, 20 | chi sa del bracciale e quando (errore censito in v2) |
| «Mi chiami Kevin» | T0 → T3 | 13 → 20 | — |
| Il volto di Mira | T2 → T3 | 7, 11 → 21 | Mi-Ran riflessa sul vetro |

### La partenza di Mira (cerniera T1 ↔ T2)

**Problema.** Oggi nel cap. 4 Mira si sveglia, decide da sola («meglio prepari tutto io»), fa i bagagli e parte lasciando Vince addormentato. Sa che il bracciale di lui è in ufficio (fine del cap. 3) e non dice niente. Si legge come un tradimento. Ci sono anche tre contraddizioni collegate:
- nel cap. 17 Mira ricorda che Vince «era partito un'ora prima di lei», l'opposto del cap. 4;
- nel cap. 8 Vince «scopre» che il bracciale manca, come se non lo sapesse (errore «Chi sa del bracciale», già censito in v2);
- nel cap. 17 Mira «capisce» che il bracciale era in ufficio, ma lo sapeva dalla sera prima.

**Vincolo.** Mira deve poter sembrare fredda in prima lettura (arco della scheda v2: «sembra un'egoista viziata», poi si rivela), ma il lettore non deve mai avere in mano un tradimento. La freddezza è nel modo; la ragione dev'essere nei fatti.

**Deciso (26 novembre 2026): la separazione è il piano, deciso insieme la sera prima.**

1. **Cap. 3, fine (T0).** Dopo «Lord Vader lo tiene d'occhio per me», una breve scena in cui decidono. Le due Arche stanno in direzioni opposte rispetto a Bedford: l'X-000 verso Washington, l'L-022 verso Pittsburgh. Andare insieme a riprendere il bracciale significa portare Mira, incinta, due volte attraverso il caos. Il piano lo detta Vince, l'architetto, con la sua sicurezza abituale: lei parte all'alba per l'L-022 col suo bracciale; lui punta la sveglia un'ora dopo, passa dall'X-000, riprende il bracciale e la raggiunge ben prima delle 18:00. Mira non è d'accordo e cede per il figlio. È Vince a chiederle di non svegliarlo: «Vai e basta. Non voltarti indietro», che raccoglie il «Promettimelo» di lei.
2. **Cap. 4 (T2).** Resta quasi com'è, compreso il silenzio: Mira esegue il piano. Cambiano tre cose:
   - Il respiro pesante di Vince lei lo attribuisce allo Champagne, il calice che gli ha riempito fino all'orlo. Non vede la febbre (ironia drammatica: il lettore ha visto lo starnuto alla fine del cap. 3).
   - «Meglio prepari tutto io» diventa un gesto di cura, non di esclusione: prepara anche la borsa di lui, o gli lascia tutto pronto.
   - Prima di uscire lascia un biglietto sul comodino, dove lui posa sempre il bracciale. Il lettore non ne legge il testo.
3. **Cap. 8 (T1).** Vince si sveglia alle 6:13: la sveglia è suonata e lui, con la febbre, non l'ha sentita. Sul comodino non trova il vuoto ma il biglietto di Mira. Il panico non nasce più dalla scoperta del bracciale mancante (lo sapeva) ma dall'ora: è in ritardo sul piano. Il biglietto, letto attraverso gli occhiali, si legge solo qui. Per il lettore attento è anche il segnale che il tempo è tornato indietro rispetto ai capp. 5–6 (vedi inganno secondario).
4. **Cap. 17 (T2).** «Era partito un'ora prima di lei» diventa coerente col piano: sarebbe dovuto partire un'ora dopo di lei, aveva tutta la giornata. La rabbia di Mira cambia oggetto: non scopre che il bracciale era in ufficio (lo sapeva), ma si chiede perché non sia arrivato. Arriva alla risposta giusta, la regola che ha scritto lui, e anche a una colpa sua: è stata lei a lasciarlo dormire.

**Cosa guadagna il libro.**
- Mira non tradisce: obbedisce a un piano che non voleva, per il figlio. È più dolorosa, non più antipatica.
- Il senso di colpa di Mira nel cap. 17 diventa il motore della sua rabbia e della profezia del cap. 18.
- Il biglietto è un reperto in più nella catena di trasmissione: esiste, Vince lo legge, nessuno lo ricorderà.
- Il «Non voltarti indietro» diventa un filo che lega i capp. 3, 4 e 19: Vince muore davanti all'L-022 senza essersi voltato.

**Da verificare.** La geografia (Bedford, X-000, L-022) deve reggere la scelta: se l'X-000 non è nella direzione opposta, serve un'altra ragione per separarsi (per esempio una finestra d'ingresso all'alba riservata alle gestanti, prevista dalle istruzioni di Sterling).

**Errori di cronologia da chiudere** (dal registro della v2): cap. 12 da anticipare; viaggio fra 15 e 19; Task 134 approvato dopo la convocazione (3 → 13); data del cap. 20 da portare prima dell'1.44.21; cornici mancanti nei capp. 2, 3, 4, 5, 10, 14; «Archivista Settore Storico» nel cap. 20 contro il canone «Custode Novizio, Laboratorio di Analisi Primaria».

## Fase 2 — Intestazioni delle fonti

Ogni capitolo-reperto apre con un'intestazione fra parentesi quadre, come i capp. 8 e 9 (`[LOG: T1 – 6:55 – 8:12]`). Proposta: la sigla della linea compare **solo** in forma di segnatura d'archivio, decifrabile a posteriori. I capitoli T3 non hanno intestazione, tranne il 20, dove l'intestazione di Ka-Vin è la prima crepa visibile.

Il cap. 9 oggi scrive già «T1» nell'intestazione: va deciso se le sigle T0–T3 restano visibili al lettore (sono un indizio forte: chi numera le linee sta fuori da tutte) o se diventano segnature tipo `HON-Σ12-017`.

## Fase 3 — L'effetto Westworld

Principio: **ogni scena è vera in entrambe le letture.** La prima volta inganna, la seconda si legge diversamente senza che una riga abbia mentito.

**I due inganni.**

1. **T3 travestito da T2 (l'inganno principale).** Il lettore crede che l'«io» sia il tecnico grigio dell'L-022 al tempo di Mira. È lo specchio Ka-Vin ↔ tecnico e Signora ↔ Mira.
2. **T1 e T2 non sono paralleli (l'inganno secondario, voluto: deciso il 26 novembre 2026).** Il lettore crede che Vince e Mira vivano lo stesso giorno, ma T2 corre avanti: il cap. 6 (giorni dopo) arriva prima del cap. 8 (6:13 del Sigillo). È l'equivalente delle due linee di William, che lo spettatore crede contemporanee. Funziona da allenamento: chi se ne accorge impara che le linee del libro non sono parallele ed è pronto a sospettare di Ka-Vin; chi non se ne accorge viene ingannato due volte.

   **Cosa serve perché si legga come voluto e non come errore:**
   - **Nessuna menzogna.** Nessuna frase dei capp. 4–6 deve dire o suggerire che si tratti dello stesso giorno di Vince: niente «intanto», «nello stesso momento», «a Bedford Vince dormiva ancora» dopo il cap. 4.
   - **Una data leggibile a posteriori in ogni capitolo di T2.** Il cap. 6 deve contenere un dato che misura i giorni passati (log di sorveglianza, contatore del diario, «giorno 4 di permanenza»), discreto in prima lettura e inequivocabile in seconda. Lo stesso per i capp. 17 e 18 (settimane).
   - **L'orologio di T1 resta in ore.** Vince non esce mai dal giorno del Sigillo: le ore precise (6:13, 8:12, 17:56) fanno da contrasto con i giorni di Mira.
   - **Il salto all'indietro è dichiarato dal cap. 8.** L'apertura del cap. 8 (Vince che si sveglia e trova il letto vuoto) è il punto in cui il lettore attento può accorgersi di essere tornato indietro. Va controllato che l'intestazione e il primo paragrafo lo rendano possibile senza segnalarlo.
   - **Le 18:00 del Sigillo non compaiono in T2.** Mira vive la chiusura stagna fuori scena (fra i capp. 5 e 6): così il lettore non ha un momento comune a cui ancorare le due linee prima del cap. 19.
   - **I due inganni si sostengono.** L'inganno secondario va reso percepibile *prima* del cap. 20, perché prepara il lettore al ribaltamento principale; non va spiegato da nessuno.

**Gli orologi come strumento.** I contatori dei capitoli T3 (`[T: 12:47:03]` nel cap. 7, `[T: 14:08:22]` nel cap. 11) sono contatori di riproduzione, ma in prima lettura sembrano l'ora del giorno del Sigillo. È un doppio perfetto: va reso sistematico e mai smentito prima del cap. 20. Bisogna controllare che non entrino in conflitto con l'orologio di T1 in modo che il lettore attento noti l'errore prima del tempo.

**Cosa lavorare, capitolo per capitolo.**

| Cap. | Linea | Lavoro Westworld |
| --- | --- | --- |
| 1 | T3 | togliere «al primo ciclo effettivo» (rivela troppo presto i cicli); tenere «la Signora arriverà a breve» |
| 4–6 | T2 | seminare il tecnico grigio (porge la borsa, le parla in faccia) e il suo scrupolo di «purezza» |
| 7 | T3 | tenere i capelli raccolti contro quelli sciolti, la Signora non incinta; contatore come ora |
| 11 | T3 | la lavanda «gradevole» per l'«io»: semina della chiave |
| 16 | T3 | «stringa fonetica senza corrispondenza» e «il suo stato richiede calma» restano doppi |
| 18 | T2→T3 | il passaggio di linea non deve rivelare: il tecnico che finalizza la criogenia è un errore censito (nel cap. 18 è automatica) |
| 20 | T3 | la rivelazione deve **ribaltare**, non solo rivelare: legare «Mi chiami Kevin» all'«io» dei capitoli precedenti; tagliare «Noi eravamo i figli del buio…» |
| 21 | T3 | la chiave mostrata: la lavanda ritrovata su Mi-Ran (proposta); tagliare il paragrafo «avevo fuso la mia identità con la sua» |

**Regola dei sensi.** Proposta dalla lettura del 26 novembre: nei capitoli T0–T2 i sensi restano, ma sono quelli che Ka-Vin conosce (ozono, metallo, Sintesi-44 precisi; zenzero e Champagne generici, presi in prestito). Va decisa prima di riscrivere, perché tocca quasi ogni capitolo.

## Fase 4 — Verifica

- **Doppia lettura.** Per ogni capitolo T3, una riga: cosa crede il lettore in prima lettura, cosa capisce in seconda. Se una delle due colonne è vuota, il capitolo non lavora.
- **Controllo degli orologi.** Ogni ora citata nel testo si confronta con `note/cronologia-v4.md`.
- **Canone.** Ogni data e titolo di T3 si confronta con `note/abbaglio-contesto.md`.

## Ordine di lavoro

1. Decisioni aperte (sotto).
2. Cronologia maestra (Fase 1).
3. Correzioni di cronologia, capitolo per capitolo, secondo `note/protocollo-revisione-capitoli.md`.
4. Intestazioni (Fase 2).
5. Passata Westworld (Fase 3).
6. Verifica (Fase 4).

## Decisioni aperte

- [x] L'inganno secondario (T2 che corre avanti a T1) è voluto: sì, si tiene (26 novembre 2026).
- [x] La partenza di Mira: piano concordato la sera prima, con il biglietto sul comodino. Approvato (26 novembre 2026); resta da verificare la geografia.
- [ ] Le sigle T0–T3 sono visibili nel testo o diventano segnature d'archivio?
- [ ] Il viaggio fra i capp. 15 e 19: nuova scena, o il messaggio del cap. 15 parte già vicino a Pittsburgh?
- [ ] Causa del ritardo del messaggio nel tempo di Mira: il tecnico grigio?
- [ ] La chiave del cap. 20–21: la lavanda?
- [ ] Regola dei sensi: alla lettera o «presi in prestito»?
- [ ] Nuova data del cap. 20, prima dell'1.44.21.
