# Productivity deck: istruzioni per gli agenti

## Obiettivo e confini

- Deck web statico, senza build e senza dipendenze, che funziona anche offline. Creato e mantenuto con la Skill `slide-workshop-ai`.
- È una risorsa del progetto `workshop-ai-per-architette`, con il proprio repository Git e la propria pubblicazione (GitHub Pages, ramo `main`, indirizzo previsto `jonathanlivingston86.github.io/productivity-workshop/`).
- Sostituisce il vecchio mini-sito `prompt-productivity` (giugno 2026), spento e archiviato su GitHub il 4 novembre 2026.
- Leggi `docs/STATUS.md` per lo stato.

## Regole di scrittura

- Segui `references/02-scrittura.md` della Skill `slide-workshop-ai`: frasi corte, del tu, niente trattino lungo, fatto più caso più azione, dettagli nel blocco `.extra`.
- Deck neutrale rispetto agli agenti: una funzione o un pulsante di un prodotto si cita per tutti quelli in slide o per nessuno.
- Strumenti presentati come esempi di categoria, mai sponsorizzati. Piani, prezzi e disponibilità vanno nella dispensa con l'invito a controllare la pagina ufficiale.

## Mappa

- `index.html`: slide. `data-po` = solo presentatore; `data-steps` e `data-step` = passaggi.
- `deck.js`: motore (non modificare). `moduli/flusso.js`: flussi (linee che si tracciano, punta della freccia a parte). `moduli/conto.js`: conto delle ore. `moduli/gara.js`: gara tastiera contro voce, con il campo `[data-prova]` dove si scrive o si detta.
- `style.css`: stile comune; gli stili su misura sono in fondo (gli schemi disegnati delle sezioni 10 e 13 usano la classe `.schema`).
- In fondo, dopo "Grazie", due slide extra solo per la dispensa (spunto WhatsApp e Bonus): in aula ci si ferma a "Grazie".
- `assets/loghi/`: loghi SVG dei prodotti citati, versioni attuali: Google da gstatic.com (2026), Codex, Antigravity e Gemini da LobeHub Icons (MIT), Chrome, Zoom, WhatsApp e Perplexity da gilbarbara/logos (CC0), gli altri da Simple Icons (CC0), Wispr Flow dal sito ufficiale; Ollama, Blender e SketchUp da Simple Icons (CC0), LM Studio, Qwen e Gemma da LobeHub Icons (MIT).
- `assets/foto/`: foto dei computer della slide 25, portatile generato con Gemini (originale escluso da Git), workstation da Wikimedia Commons (CC BY-SA), mini PC GEEKOM IT15 foto del produttore fornita da Andrea; crediti nel blocco `.extra` della slide. Mappa della slide 24 da Natural Earth 1:50m (pubblico dominio); `assets/loghi/calendar.svg` da gstatic.com (2026).
- `esempi/`: zip delle due cartelle di prova scaricabili dalla slide dei file, con `FONTI.md`.
- `kit-presentatore/`: scaletta con tempi, controlli prima dell'aula e cartelle di prova scompattate per la demo, escluso da Git.
- Fondi: nero = slide filtro e soglie, bianco = spiegazione, grigio = prompt e pratica.

## Cose da non fare

- Non creare repository, fare push o modificare il sito live senza l'ok esplicito di Andrea.
- Non inserire dati personali, credenziali, percorsi locali o materiali senza diritto di pubblicazione: il repository è pubblico.
- Esempi nei prompt solo inventati: nessun dato reale di clienti o corsisti.

## Verifiche minime

Segui `references/04-verifica.md` della Skill: sintassi, nessun trattino lungo, controllo impaginazione a tre risoluzioni, dispensa, telefono, PDF.
