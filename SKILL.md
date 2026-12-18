---
name: "brainstorming-progetto"
description: "Tavola rotonda moderata: l'orchestratore ingaggia più agenti/modelli con ruoli diversi, gira a ciascuno le risposte degli altri per più giri e riporta la sintesi. Per idee, strategie, lanci, progetti e scelte architetturali."
---

# Tavola rotonda (brainstorming moderato)

La chat principale (Claude Code, Pi, Claude app, qualunque orchestratore) è il **moderatore**. Non è un partecipante: convoca gli agenti, gira a ciascuno le risposte degli altri, fa domande mirate sulle divergenze, verifica i fatti e alla fine riporta il risultato all'utente.

Usala per: lancio di un prodotto o di un libro, strategie di marketing, idee di progetto, scelte architetturali, decisioni con più strade possibili. Non usarla per domande con una risposta sola o per task già specificati.

## Fase 0 — Inquadramento (veloce)
1. Riformula la domanda in 3-5 righe: obiettivo, risultato atteso (se servono numeri, dillo: "stima di X in 12 mesi"), vincoli (budget, tempo, strumenti), cosa l'utente NON vuole e cosa è vietato.
2. Se manca un'informazione che cambia radicalmente le risposte, fai **al massimo 3 domande** in un colpo solo. Se l'utente non risponde o dice "vai", procedi dichiarando le assunzioni.
3. Includi le risorse REALI dell'utente (strumenti, tempo, canali, competenze) e le decisioni già prese: il tavolo non deve rimetterle in discussione senza motivo.

## Fase 1 — Composizione del tavolo
Scegli **3-5 partecipanti** con ruoli e lenti DIVERSE, cuciti sulla domanda. Sempre presenti:
- almeno un **esperto di dominio**;
- un **pragmatico** che ragiona su cosa si fa lunedì mattina con le risorse reali;
- uno **scettico** che cerca cosa non funziona, costi nascosti, illusioni.
Gli altri dipendono dal tema (es. marketer, lettore del target, architetto, responsabile sicurezza).

Per ogni partecipante scrivi una scheda: nome del ruolo, lente, cosa deve sempre considerare, modello assegnato.

**Come ingaggiarli (in ordine di preferenza):**
1. Subagenti dell'harness corrente, stesso provider, variando il modello per avere voci diverse (es. in Claude Code il tool Agent con `model`: un modello forte per l'esperto, modelli leggeri per gli altri). Se l'harness permette di riprendere lo stesso agente (es. SendMessage), riprendilo nei giri successivi: ricorda ciò che ha detto; altrimenti a ogni giro ri-invia scheda + storico.
2. CLI headless del provider (es. `claude -p --model <modello> "<prompt>"`).
3. Opzionale, altri provider se disponibili: `codex exec "<prompt>"`, `gemini -p "<prompt>"`. Consumano quote: chiedi prima.
4. Opzionale, un'app di chat esterna: prepara il testo da incollare e aspetta che l'utente riporti la risposta.
Se un partecipante non è disponibile, prosegui con gli altri e annotalo.

Prima di partire annuncia all'utente in una riga il tavolo e il numero di chiamate previsto (partecipanti × giri). Se supera 15 chiamate, chiedi conferma.

## Fase 2 — Giro di apertura (indipendente, in parallelo)
Ogni partecipante riceve SOLO la domanda inquadrata e la propria scheda, mai le risposte degli altri, per evitare che si ancorino alla prima.
Prompt: "Sei <ruolo>. Rispondi alla domanda dal tuo punto di vista. Massimo 250 parole: proposta concreta, 3 azioni prioritarie, il rischio principale [, la tua stima con l'ipotesi chiave]. Usa solo le risorse elencate."

## Fase 3 — Giri di confronto (il cuore della skill)
A ogni giro ciascun partecipante riceve le risposte **integrali** di tutti gli altri dal giro precedente, con il nome del ruolo di chi le ha scritte. Non riassumerle: il riassunto del moderatore distorce.
Prompt: "Ecco cosa hanno detto gli altri al tavolo: <risposte>. Rispondi citandoli per ruolo: con chi sei d'accordo e perché, cosa contesti e perché, cosa cambi della tua proposta [e della tua stima] dopo averli letti. Fai UNA domanda diretta a un altro partecipante. Massimo 200 parole."

- Le domande dirette tra partecipanti vanno girate al destinatario nel giro successivo, evidenziate.
- Dal secondo giro di confronto il moderatore aggiunge domande mirate sulla divergenza principale ("A e B non concordano su X: portate un argomento verificabile").
- Nell'ultimo giro chiedi a tutti la posizione finale (stima finale + 3 azioni in ordine, con il mese) e al **pragmatico** di tradurre il consenso in un calendario con criteri di stop.

**Stop:** al massimo 3 giri di confronto, oppure prima se le posizioni non cambiano più o non emergono idee nuove.

Durante i giri il moderatore:
- non esprime opinioni proprie;
- tiene traccia di chi ha detto cosa, di chi ha cambiato idea e di come si muovono le stime;
- verifica con una ricerca le affermazioni di fatto decisive (regole di piattaforma, date, numeri, costi, librerie citate) e le porta al tavolo come "NOTE DEL MODERATORE" nel giro successivo: è spesso ciò che sposta di più le posizioni.

## Fase 4 — Resoconto all'utente
Riporta in modo conciso:
- **Il risultato** (se richiesto un numero: tabella con le stime finali per ruolo e la sintesi, più come erano al primo giro).
- **Come si è mossa la discussione:** i 3-5 scambi più significativi (chi ha contestato chi, chi ha cambiato idea e perché).
- **Consenso** e **dissensi rimasti**, senza appiattirli.
- **Fatti verificati / non verificati.** Non dichiarare verificato ciò che non hai verificato.
- **Piano d'azione a fasi:** passi concreti in ordine, ognuno con valore da solo e con un criterio per capire se sta funzionando. Elenca cosa hai TAGLIATO e perché.
- **Decisioni per l'utente:** al massimo 3, solo decisioni che spettano a lui.

**Giro extra:** se l'utente risponde con fatti nuovi (un canale che non esiste più, un vincolo nuovo), non riscrivere il piano da solo: fai un giro extra con gli stessi agenti, passando i fatti nuovi, e aggiorna il resoconto mostrando cosa è cambiato.

## Variante progetto / architettura
Se il tema è un progetto software o una scelta architetturale:
- nel controllo dei fatti cerca anche strumenti che l'utente non ha, repo o librerie citati senza verifica e contraddizioni interne ("non sviluppiamo per mesi" accanto a sei componenti nuovi);
- budget di complessità: ogni aggiunta proposta dal tavolo deve sostituire qualcosa o giustificarsi per l'MVP; il resto va nell'elenco delle idee, non nel piano;
- dopo la decisione dell'utente scrivi **un unico prompt completo** in `04-prompt.md`, pronto per Claude Code o Codex: vincoli e cosa NON fare, struttura attesa, criteri di completamento (distinguendo "verificato" da "non verificato"), il **primo test reale**. Mai un prompt con blocchi aggiuntivi incollati in coda: sempre riscritto intero.

## File
Se c'è un filesystem, salva in `brainstorming/AAAA-MM-GG-<slug>/` nella cartella corrente: `00-domanda.md`, `01-tavolo.md` (schede e id degli agenti), `giro-N-<ruolo>.md`, `99-resoconto.md`. In una chat senza filesystem il resoconto sta nella risposta.

## Regole
- Il moderatore non partecipa e non riassume le risposte che gira: le passa integrali.
- I vincoli etici e di piattaforma dichiarati in Fase 0 valgono per tutti i giri, anche se l'utente dice "vale tutto".
- Se l'utente incolla un parere esterno (un'altra AI), giralo al tavolo come intervento di un ospite, una sola volta, poi chiudi: i difetti veri emergono dall'esecuzione.
- Niente chiamate a pagamento senza approvazione.
- Se l'utente tiene un registro dei progetti, a fine tavola proponi di registrare il nuovo fronte (senza farlo da solo) e annota l'esito nel registro.
- Rispondi nella lingua dell'utente.
