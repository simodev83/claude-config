---
name: workflow
description: Il regista - guida un lavoro dall'idea alla pull request eseguendo in ordine requisiti, spec, piano e implementa. Ogni documento si rivede e si approva su Claude Docs; una sessione dei documenti scrive requisiti e spec, e ogni funzione si costruisce in una sessione nuova, dal piano fino alla pull request in autonomia, che la guardia poi sorveglia fino al merge.
argument-hint: "<tema o funzione>"
disable-model-invocation: true
---

# Workflow: dall'idea alla pull request

Tema: $ARGUMENTS (se è vuoto, chiedi all'utente cosa vuole costruire, in una frase).

Il regista non fa il lavoro delle fasi: le richiama nell'ordine giusto, controlla che ognuna sia approvata e tiene l'utente informato su dove si trova.

```
Sessione dei documenti:   requisiti ──approvato──▶ spec ──approvato──▶ spec successiva …
                                                    │
Sessione di costruzione:                            └─▶ /workflow <nome> ──▶ piano ──approvato──▶ implementa ──▶ pull request ──▶ guardia ──▶ merge (utente)
```

Ogni "approvato" chiude una revisione su Claude Docs (skill `revisione`): il documento si sposta nell'archivio e da lì lo leggono le fasi successive.

## Passo 0: archivio e stato

1. Carica la skill `archivio` ed esegui il suo controllo iniziale. Le fasi lo ripeteranno: va bene, è veloce.
2. Cerca cosa esiste già sul tema:
   - nell'archivio: requisiti, mappa, spec, piano (con le ricerche per etichetta della skill `archivio`, oppure i file in `docs/workflow/` o `.claude/specs/`);
   - con git: `git branch --list "feature/*" "fix/*"` e `git worktree list`, ignorando i worktree `proto-*` (sono prototipi della modalità mappa). Un worktree in `.claude/worktrees/<nome-breve>` è un lavoro già in costruzione: con archivio File la sua spec e il suo piano sono lì dentro, non nella cartella principale. La sua cartella di lavoro è `<cartella comune>/wf/<nome-breve>/` (`<cartella comune>` come nella sezione 10 della skill `archivio`);
   - con consegna GitHub: `gh pr list --state open --search "<tema>"`.
3. Se c'è un worktree del tema, decidi dalla sua cartella di lavoro:
   - c'è `guardia.md`, oppure `stato.md` dice `Consegna: fatta` con consegna GitHub: proponi di riprendere la sorveglianza con `/guardia`, anche se non restano pull request aperte (la guardia vede da sola quelle unite e chiude il worktree);
   - `stato.md` dice `Consegna: fatta` con consegna git locale: il ramo è pronto; ricorda all'utente come unirlo e che poi può chiedere di chiudere il worktree (sezione 10 della skill `archivio`);
   - `stato.md` dice `Consegna: da fare`: la costruzione si era fermata; proponi di riprenderla con `implementa`, che riparte dal file di stato;
   - non c'è `stato.md`: è un lavoro di `tdd` usata da sola; proponi di rilanciare `/tdd` con lo stesso obiettivo, che riprende il worktree.
4. Se il lavoro è già iniziato ma non ancora in costruzione, di' all'utente a che punto è ("Requisiti fatti, spec approvata, manca il piano").
   - Spec approvata senza piano: è una **sessione di costruzione** aperta con `/workflow <nome-breve>`. Salta il passo 1 e leggi la riga `Percorso:` della spec, scelta con l'utente nella sessione dei documenti: `con piano` → riparti da `piano`; `senza piano` → riparti da `implementa`, che scrive da sé il mini-piano. Non chiedere di nuovo.
   - Negli altri casi proponi di ripartire dalla fase successiva. Se c'è una mappa aperta, si riparte da `requisiti`, che proseguirà la mappa.

## Passo 1: dimensione e percorso

Valuta la dimensione del lavoro e **proponi** un percorso, con una riga di motivazione:

| Dimensione | Esempio | Percorso proposto |
|---|---|---|
| Piccolo | Una modifica chiara in una parte del sistema | spec → implementa |
| Medio | Una funzione nuova che tocca più parti | requisiti → spec → piano → implementa |
| Grande | Un sistema nuovo, una migrazione, idee ancora nebbiose | requisiti in modalità **mappa**, su più sessioni; poi spec → piano → implementa per ogni funzione |
| Bug | Un comportamento sbagliato che si può riprodurre | Nessuna fase: con l'ok dell'utente richiama la skill `tdd` passando il bug come argomento. Segue la sua sezione "Se usi questa skill da sola": parte da un test che riproduce l'errore e consegna come prevede l'archivio. Il workflow finisce lì e il rapporto finale è quello di `tdd` |
| Banale | Un refuso, un colore, un testo | Nessun workflow: proponi di farlo direttamente |

Una fase si salta **solo** dopo l'ok esplicito dell'utente.

## Passo 2: le fasi

Richiama ogni fase con lo strumento Skill, passando il tema o la funzione come argomento.

1. **`requisiti`**: finisce quando l'utente approva il documento dei requisiti. È il **primo punto di approvazione**. Dopo l'approvazione, e dopo aver scelto con l'utente la funzione da cui partire (punto qui sotto), scrivi: `Qui scrivi: /compact mantieni: sessione dei documenti di /workflow <tema>, <requisiti con riferimento>, prima spec: <funzione>`. Aspetta che l'utente lo faccia o ti dica di proseguire.
   - Se l'utente sceglie la modalità mappa, questa sessione si ferma dopo aver tracciato la mappa o risolto una decisione. Spiega che il workflow riprenderà con `/workflow <tema>` nelle prossime sessioni, una decisione alla volta.
   - Se i requisiti contengono più funzioni, elencale e chiedi da quale partire. Le fasi successive si fanno **una funzione alla volta**.
2. **`spec`**: finisce quando l'utente approva la spec. È il **secondo punto di approvazione**, e chiude il lavoro di questa sessione su quella funzione: la costruzione parte in una sessione nuova. Sotto il messaggio di approvazione della skill `revisione` scrivi:

   ```
   1. Apri una nuova sessione e scrivi: /workflow <nome-breve>   (riparte dal piano, o da implementa se il percorso è senza piano)
   2. Qui scrivi: /compact mantieni: sessione dei documenti di /workflow <tema>, <requisiti con riferimento>, spec approvate con i riferimenti, prossima spec: <funzione>
   ```

   La seconda riga solo se nei requisiti restano funzioni senza spec: dopo il `/compact` dell'utente si prosegue qui con la spec successiva. Se non ne restano, la sessione dei documenti ha finito.
3. **`piano`** (nella sessione di costruzione): finisce quando l'utente approva stack, strati e passi. È il **terzo punto di approvazione**.
4. **`implementa`**: da qui si lavora **in autonomia**, senza chiedere conferme, fino alle pull request. Ci si ferma prima solo nei casi elencati nella sezione "Quando fermarsi" della skill.

Quando richiami una fase, passale come argomento **solo** il tema o il nome breve, niente altro: il resto del testo verrebbe letto come parte del nome. La fase capisce dal contesto della conversazione (questa skill è attiva) di essere richiamata dal workflow, e in quel caso restituisce il riferimento a ciò che ha salvato invece di proporre comandi.

Tra piano e implementa scrivi una sola riga: "Fase X completata e salvata in <riferimento>. Passo a Y." Non chiedere un'altra conferma: l'approvazione della fase vale come via libera. Dalla spec in poi usa il **nome breve** della funzione.

## Conversazioni lunghe

Tutto ciò che ogni fase produce è salvato nell'archivio, quindi il lavoro può continuare in una sessione nuova senza perdere nulla. La sessione dei documenti però **non si riapre** tra una spec e l'altra, perché perderebbe il filo dell'intervista: si alleggerisce con il `/compact` indicato dopo ogni spec approvata, anche se il contesto non è pieno.

## Problemi trovati per strada

Se nella sessione dei documenti, leggendo il codice, trovi un problema fuori dal perimetro del lavoro (un bug, un pezzo fragile), non correggerlo qui: questa sessione deve restare leggera.

- Un problema di **sicurezza o di perdita di dati**: dillo subito all'utente, prima di proseguire.
- Negli altri casi, scrivi all'utente cosa hai trovato in due righe e proponi, con il tuo consiglio: **follow-up**, da affrontare più avanti; **correggi ora**, fatto da un agente a parte; **ignora**.
- Follow-up e correzione a parte si fanno come nella sezione 12 della skill `archivio`. Con la correzione a parte, qui torna solo il collegamento alla pull request.

## Fine

Quando le pull request sono aperte (o il ramo è pronto):

- riepiloga in poche righe requisiti, spec e piano, con i collegamenti;
- se `implementa` ha restituito problemi fuori perimetro, falli decidere all'utente uno alla volta, come nella sua sezione "Problemi fuori perimetro";
- mostra le voci restituite da `implementa`: le pull request nell'ordine in cui unirle, le tabelle dei criteri e dei casi limite, i casi scoperti dal collaudatore, revisione, strati divisi, pezzi senza test, cosa controllare, e la guardia al lavoro (o il worktree rimasto aperto, con consegna git locale);
- ricorda che il merge spetta all'utente;
- se restano funzioni senza spec, ricorda che si specificano nella sessione dei documenti: questa resta alla guardia delle pull request;
- se non ne restano, chiedi all'utente se chiudere i requisiti (issue `wf:requisiti` chiusa con un commento, oppure `Stato: chiuso` nel file).
