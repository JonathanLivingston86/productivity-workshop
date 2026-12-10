# Lo studio che cresce: Skills, MCP, subagenti e dati dei clienti

Data: 10/12/2026, per il workshop dell'11/12/2026. Stato: versione 2, dopo la revisione esterna e le scelte di Andrea. Da approvare.

## Perché

Il deck spiega come dare memoria all'agente (09 "Il cervello") ma non cosa lo rende capace di lavorare: le procedure riusabili (Skills), i collegamenti agli altri programmi (MCP, Model Context Protocol), i collaboratori in parallelo (subagenti). Manca anche l'altra faccia: dove finiscono i dati dei clienti.

## Obiettivi

- I corsisti capiscono a cosa serve ciascun pezzo nel loro lavoro e quando usarlo.
- Spiegazione architetturale, visiva e densa, poco testo, pochi esempi.
- Le metafore sono quelle che Andrea usa in aula (dalle registrazioni), ridisegnate.

## Non obiettivi e anti obiettivi

- Nessun tutorial di installazione, nessun elenco di MCP o Skills da scaricare, nessun parere legale.
- Fallimento: definizioni copia incolla ("MCP è come una porta USB-C"), deck legato a un solo agente, slide piene di testo.

## Decisioni di Andrea (10/12/2026)

- **Ordine diviso, come il revisore.** Le slide sui dati vanno subito dopo "Scrivi il tuo fascicolo", prima di "Prima di dargli una cartella". Il blocco Skills, MCP e subagenti va dopo "Prompt lista d'arredo", al posto del Bonus.
- **Tagli.** Bonus solo in dispensa (meno 10 minuti). Spunto WhatsApp solo in dispensa (meno 4). 01 Input resta intero.
- **MCP = controller della PlayStation**, come lo racconta Andrea, ridisegnato stilizzato.
- **Dati = mappa del mondo con i server stilizzati**, come nelle registrazioni.
- **Modelli locali e memoria necessaria in slide**, non solo in dispensa. Il tempo in più va bene.
- **Subagenti spiegati bene**, non di passaggio.
- Nomi italiani grandi, inglese piccolo sotto.
- Pubblicazione solo dopo la revisione di Andrea in locale.

## Parte A: i dati dei clienti (prima dei file), 2 slide, circa 8 minuti

**A1. Dove vanno i tuoi dati (fondo bianco).** Mappa del mondo stilizzata, linee disegnate come nel resto del deck.
- Step 1: il tuo computer in Italia; un filo parte e attraversa l'oceano fino ai server negli Stati Uniti ("i computer giganti in frigorifero"), dove stanno i modelli chiusi.
- Step 2: cosa viaggia sul filo: nome del cliente, telefono, planimetria, foto.
- Step 3: tre strade, a scala: abbonamento personale (dati negli Stati Uniti); piano aziendale con server in Europa; modello sul tuo computer (il dato non parte).
- Tre regole brevi: informa il cliente (legge 132/2025, art. 13: l'AI solo come supporto, il lavoro intellettuale resta tuo); nel dubbio anonimizza; spegni l'uso delle conversazioni per l'addestramento.
- In piccolo: "Informazione generale, non parere legale." Niente "server negli Stati Uniti = violi il GDPR": il trasferimento può essere lecito, il consiglio è verificare dove finiscono i dati.

**A2. La strada locale (fondo bianco).** Ramo della mappa che resta dentro il computer.
- Due programmi per far girare un modello sul computer: Ollama (open source) e LM Studio (gratuito, non open source). Anche il tuo agente può usarli.
- Tabella visiva memoria → modello: 16 GB, 32 GB, 64 GB, con due o tre modelli aperti per fascia (Qwen, Gemma, gpt-oss) e il peso del download.
- Il compromesso in una riga: i dati restano lì, ma il modello è più lento e sbaglia di più.

## Parte B: lo studio che cresce (dopo la pratica), 6 slide, circa 20 minuti

Filo visivo: una pianta dello studio in SVG che si completa slide dopo slide. Al centro la scrivania dell'agente con il fascicolo; la scrivania è piccola e ogni sera si sgombera (lega con "Ogni mattina da zero").

**B1. Filtro (fondo nero).** "Ha la memoria. Adesso gli servono le mani." La pianta con solo la scrivania e il fascicolo.

**B2. Manuali (Skills).** Scaffale di cartelle di procedura.
- Step 1: sul dorso solo titolo e descrizione: è tutto ciò che l'agente legge all'inizio.
- Step 2: arriva un compito; la cartella giusta esce dallo scaffale e si apre: passi, modello, controlli.
- Step 3: se il dorso è vago, la cartella non esce mai.
- A voce: la scena di Neo, "so il kung fu": impara un mestiere al volo. Formato aperto SKILL.md, presente in tutti e quattro gli agenti.

**B3. Il controller (MCP).** Controller stilizzato disegnato in SVG.
- Step 1: l'agente tiene in mano il controller; il gioco è il programma (Blender, SketchUp, Drive, la posta).
- Step 2: tasti e levette sono i comandi che quel programma offre (leggi la posta, crea una bozza, sposta un oggetto).
- Step 3: alcuni controller li fa chi produce il programma, altri li costruisci tu con l'agente; lo stesso controller va in qualsiasi agente.
- Avvertenze corrette dal revisore: l'elenco dei tasti occupa sempre la scrivania; quali tasti ci sono e cosa può premere dipende dal controller e dai permessi dell'agente; un controller che passa da internet manda i dati a un servizio in più.

**B4. Collaboratori (subagenti), parte 1: come lavorano.**
- Step 1: l'agente principale ha un lavoro lungo (leggere tre bandi, o tre pratiche).
- Step 2: manda tre collaboratori, ognuno alla sua scrivania pulita: non vedono il fascicolo né la conversazione, ricevono solo l'incarico scritto.
- Step 3: lavorano in parallelo e tornano con un foglio ciascuno; la scrivania principale resta libera.

**B5. Collaboratori, parte 2: quando servono e cosa costano.**
- Bene per leggere e cercare in parallelo; male per due che scrivono sugli stessi file.
- Ogni collaboratore consuma quota come una sessione in più.
- Chiedi che ogni riassunto indichi il file da cui prende i dati: così controlli.
- Collegamento a ciò che hanno già visto: il Deep Research lavora così.

**B6. Quale ti serve (fondo grigio).** La pianta completa sullo sfondo e l'albero in tre domande: lo rifai spesso uguale? Manuale. Il dato è in un altro programma? Controller. È lungo e si divide in parti? Collaboratori. Ripasso individuale di un minuto su tre situazioni, risposta scritta prima dello svelamento. Poi esercizio individuale di tre minuti con prompt copiabile: "Salva come Skill il prompt che hai usato per rinominare i file."

## Slide esistenti toccate

- "Prima di dargli una cartella": una regola in più che rimanda ad A1.
- "Spunto: le chat di WhatsApp" e "Bonus: questionario cliente": restano nella dispensa e sul sito, segnate come extra; in aula si saltano. Scaletta riallineata ai titoli.

## Fatti verificati (revisione esterna, fonti ufficiali)

- Skills in Claude Code, Codex, Antigravity, OpenCode, stesso formato; tra agenti sono garantiti solo i campi base.
- MCP in tutti e quattro (Antigravity ha anche un negozio di collegamenti).
- Subagenti in tutti e quattro; in Codex lavorano in parallelo e consumano più quota.
- Ollama open source (MIT); LM Studio gratuito anche per lavoro, non open source; Ollama si collega a Claude Code e OpenCode.
- Legge 132/2025 art. 13: AI solo per attività strumentali e di supporto, prevalenza del lavoro intellettuale, informazione chiara al cliente.
- AI Act art. 4 modificato dal pacchetto di semplificazione pubblicato il 24/7/2026: da verificare su EUR-Lex prima di citarlo; se non verificabile, non si cita.
- Report Chaos *AI in architecture*, "Data boundaries and client privacy", p. 11: alcuni contratti vietano di passare i dati del progetto a strumenti AI esterni (in dispensa).

## Da verificare prima di scrivere

- Modelli e pesi nella libreria Ollama oggi (Qwen 3.5 e Qwen 4, Gemma 4, gpt-oss) e memoria indicativa.
- Testo dell'art. 13 su Normattiva.

## Lasciato al costruttore

Disegno esatto di mappa, controller e pianta; testi definitivi secondo `references/02-scrittura.md`.
