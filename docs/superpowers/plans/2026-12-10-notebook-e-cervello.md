# Via Gemini Notebook, sezione 10 rifatta: piano

> Esecuzione nativa in questa sessione (Andrea: "chiarito questo puoi procedere").

**Obiettivo:** applicare il design `docs/superpowers/specs/2026-12-10-notebook-e-cervello-design.md` al deck e pubblicarlo.

**Architettura:** deck statico (`index.html`, `style.css`, moduli JS). Nessuna build.

## Vincoli globali

- Niente trattino lungo U+2014. Del tu, frasi corte, dettagli nel blocco `.extra`.
- Nessun dato reale, nessun percorso locale. Esercizi individuali.
- Fondi: nero soglie, bianco spiegazione, grigio pratica.

## Focus di revisione

- Albero leggibile a 1024x768 senza tagli; i passi rivelano i livelli in ordine.
- In dispensa e nel PDF l'albero appare completo (tutti i passi visibili).
- A 375 px l'albero non crea scorrimento orizzontale.
- I pulsanti "Copia" dei nuovi prompt copiano il testo giusto (id univoci).
- Nessun rimando rimasto a Notebook o Gemini CLI.

## Task 1: togliere la sezione 08 e rinumerare

- [ ] Rimuovere le slide "Gemini Notebook" e "Un notebook per cliente".
- [ ] Rinumerare gli eyebrow 09-13 in 08-12 (Agenti, Il cervello, File e immagini, Browser, Bonus).
- [ ] Verifica: `grep -n -i "notebook\|gemini cli" index.html` non restituisce nulla di residuo.

## Task 2: Antigravity al posto di Gemini CLI

- [ ] "Dove lavora un agente": logo Gemini con alt e testo "Antigravity"; dispensa con link `https://antigravity.google/download` e nota sul cambio del 18/06/2026.
- [ ] "Prompt per file e immagini" extra: elenco agenti aggiornato.

## Task 3: sezione Il cervello in tre slide

- [ ] Slide scura "La prova": domande "Come nomino i miei file? Che lavori segue il mio studio?" e metafora del collaboratore senza ricordi.
- [ ] Slide bianca "L'albero": SVG inline a piramide, 4 loghi, "Chi sei", 3 cartelle (Villa Rossi, Studio Bianchi, Bandi) con AGENTS.md, 3 "memoria"; `data-steps="3"`. Extra: tabella nomi e percorsi verificati, memoria accesa o spenta, niente password, fonti con data 10/12/2026.
- [ ] Slide grigia "Esercizio": prompt `p-chisei` (intervista, scrive il file globale dove lo legge l'agente stesso, poi AGENTS.md nella cartella), passo finale: sessione nuova e stessa domanda.
- [ ] Slide solo presentatore (`data-po`) con le note da dire a voce.

## Task 4: sezione File, nuova 11a

- [ ] Slide grigia "La storia dell'immobile" prima di "Prima di dargli una cartella": prompt `p-storia` in sola lettura, tabella data, documento, cosa cambia, fonte; poi incongruenze; controllo di due righe sull'originale. Link alla cartella di prova.
- [ ] "Tre cartelle": la riga "Una pratica" resta, coerente.
- [ ] `esempi/FONTI.md`: aggiornare l'uso delle cartelle (sezioni e esercizi).

## Task 5: residui e kit

- [ ] "Prossimi passi": voce 3 diventa "Scrivi il tuo AGENTS.md e prova la domanda in una sessione nuova."
- [ ] `kit-presentatore/Scaletta e tempi.md`: sezioni nuove, tempi indicativi 11-17, nota sulla demo del caso reale dal proprio schermo.
- [ ] `docs/STATUS.md` e lezioni della Skill `slide-workshop-ai`.

## Task 6: verifiche e pubblicazione

- [ ] Sintassi, nessun U+2014, controllo impaginazione a 1024x768, 1280x720, 1920x1080, dispensa, 375 px, PDF.
- [ ] Sparring consulta-manuali sul risultato.
- [ ] Commit, push, build Pages `built`, controllo del sito online.
