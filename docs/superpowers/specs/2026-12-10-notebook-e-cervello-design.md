# Via Gemini Notebook, sezione 10 rifatta: design breve

Data: 10 dicembre 2026. Approvato da Andrea in chat ("in linea di massima va benissimo"), dopo verifiche sulle fonti ufficiali.

## Perché

Gemini Notebook non è più una novità e il piano gratuito è molto limitato: non porta più il valore aggiunto cercato. La sezione su memoria e istruzioni degli agenti va aggiornata a oggi, più semplice e visiva. Il deck è un asset riusabile, indipendente dal numero di corsisti: esercizi sempre individuali, tempi solo indicativi.

## Obiettivi

- Togliere le due slide di Gemini Notebook (sezione 08).
- Sezione 11: nuova slide 11a, esercizio individuale "storia dell'immobile" con l'agente sulla cartella di prova, prima del riordino.
- Sezione 10 in tre slide: prova, albero, esercizio.
- Correggere i residui: Gemini CLI diventa Antigravity CLI, "Prossimi passi", "Tre cartelle", scaletta, STATUS, lezioni nella Skill.

## Non obiettivi e anti-obiettivi

- Nessun dato reale nel deck: il caso reale è una demo di Andrea dal suo schermo, mai pubblicata.
- Niente coppie o gruppi, niente logica legata a un'aula specifica.
- Niente tabelle di percorsi sulla slide: vanno in dispensa.

## Approcci considerati

1. Sostituire Notebook con un altro strumento di chat sui documenti: scartato, stesso problema di limiti e novità.
2. Tagliare senza sostituire: possibile, ma si perde il caso della storia dell'immobile.
3. Scelto: portare lo stesso caso dentro la sezione 11 con l'agente sulla cartella. Pratica variata, dal basso rischio (solo lettura) al riordino.

Per la sezione 10, Andrea ha scelto di mostrare entrambi i livelli (file globale e AGENTS.md di cartella) in un albero a piramide, invece di una sola opzione.

## Decisioni

- Albero: in alto i loghi di Claude Code, Codex, OpenCode, Antigravity; poi "Chi sei" (globale, lo scrivi tu); poi tre cartelle con AGENTS.md (regole della cartella, le scrivi tu); in basso "memoria" (la scrive l'agente). Livelli rivelati a passi.
- Prova: domande a cui nessun account può rispondere ("Come nomino i miei file? Che lavori segue il mio studio?"), così regge anche se l'agente conosce il nome dell'utente.
- Esercizio: l'agente intervista il corsista e scrive il file globale nel posto giusto per sé, poi AGENTS.md nella cartella; nuova sessione, stessa domanda.
- Dispensa: tabella nomi e percorsi per i quattro agenti, memoria accesa o spenta, niente password nei file.
- Kit presentatore: note che Andrea dice a voce (CLAUDE.md vince su AGENTS.md in Claude Code; memoria Codex spenta; cartelle nascoste; chat e agenti hanno memorie separate; pulsanti Instructions e Memory dell'app Claude).
- Documenti di prova: già un solo immobile (Via dei Tigli 8) con incongruenze naturali; non si modificano.
- Logo Antigravity: Simple Icons non lo ha; si usa il logo Gemini con l'etichetta "Antigravity" (scelta dell'agente).

## Fatti verificati il 10/12/2026

- Claude Code: CLAUDE.md di progetto e `~/.claude/CLAUDE.md`, caricati anche dalle cartelle superiori; memoria automatica accesa di default in `~/.claude/projects/<progetto>/memory/`; legge AGENTS.md solo se non trova CLAUDE.md. La memoria delle chat di claude.ai non passa a Claude Code.
- Codex: `~/.codex/AGENTS.md` e AGENTS.md dalla radice del progetto alla cartella; memorie locali spente di default e separate dalla memoria di ChatGPT.
- Antigravity CLI: ha sostituito Gemini CLI il 18/06/2026 per il piano gratuito; legge AGENTS.md o GEMINI.md nella cartella e in `~/.gemini/`; nessuna memoria automatica documentata, c'è `/learn`.
- OpenCode: AGENTS.md nella cartella e `~/.config/opencode/AGENTS.md`; in mancanza legge CLAUDE.md.
