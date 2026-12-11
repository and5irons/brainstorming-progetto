---
name: "brainstorming-progetto"
description: "Avvia un nuovo progetto o prendi una decisione architetturale facendo lavorare più modelli (Claude, Codex, Gemini, ChatGPT): proposte indipendenti, critica incrociata, sintesi con tagli espliciti e un unico prompt di esecuzione finale. Usala quando l'utente chiede un brainstorming, più pareri da AI diverse, o di impostare un progetto nuovo prima di scrivere codice."
---

# Brainstorming di progetto

Più modelli propongono separatamente come realizzare un progetto, si criticano a vicenda, e Claude sintetizza **un piano solo** e **un prompt solo** pronto da eseguire.

Serve ad avviare un progetto o un fronte nuovo, a promuovere un'idea da un elenco di idee, o a prendere una decisione architetturale importante. Non serve per task piccoli o già specificati.

---

## Il principio, prima di tutto il resto

**Ogni giro di revisione aggiunge, nessuno toglie.** Lasciati fare, più modelli producono un piano sempre più ricco e sempre meno eseguibile. Il valore del brainstorming sta nella sintesi che **taglia**.

Quattro vincoli non negoziabili:

1. **Proposte indipendenti prima, critica dopo.** Chi vede subito la prima proposta la ricalca.
2. **Solo risorse reali.** Strumenti, abbonamenti e servizi che l'utente non ha non entrano nel piano.
3. **Budget di complessità.** Ogni aggiunta sostituisce qualcosa o si giustifica per l'MVP; il resto va nell'elenco delle idee, non nel piano.
4. **Al massimo due giri, poi si esegue.** I difetti veri emergono dall'uso, non da un'altra revisione.

---

## Dove vanno i file

`brainstorming/AAAA-MM-GG-<slug>/` nella cartella del progetto (o del registro dei progetti, se l'utente ne tiene uno). Un file per passaggio, numerati: chi riprende il lavoro con un'altra AI legge la cartella e sa a che punto si è.

## Fase 0 — Brief (una pagina al massimo)
Scrivi `00-brief.md`:
- il problema e il risultato atteso;
- i vincoli: tempo, budget, tecnologie;
- le risorse **reali** disponibili: leggile da un registro esistente (per esempio `risorse/ai.md`), altrimenti chiedile;
- cosa l'utente **non** vuole.

Fai approvare il brief prima di proseguire. Non metterci mai dati personali, finanziari o credenziali: il brief viene inviato ad altri servizi.

## Fase 1 — Proposte indipendenti
Ogni partecipante riceve **solo il brief**, mai le proposte degli altri.

| Partecipante | Come | Output |
|---|---|---|
| Claude | scrive la sua proposta | `01-claude.md` |
| Codex | `codex exec "<prompt>"` | `01-codex.md` |
| Gemini | `gemini -p "<prompt>"` | `01-gemini.md` |
| ChatGPT o altre app senza CLI | prepara il testo da incollare, l'utente riporta la risposta | `01-chatgpt.md` |

Prima di chiamare una CLI verifica che esista (`command -v codex`, `command -v gemini`). Se un partecipante manca, prosegui con gli altri e annotalo: ne bastano due.

Prompt per i partecipanti:
> Proponi come realizzare quanto descritto nel brief. Massimo una pagina: architettura, fasi, rischi, cosa eviteresti. Usa solo le risorse elencate.

## Fase 2 — Critica incrociata (un solo giro)
Ogni partecipante vede le proposte degli altri:
> Valuta queste proposte: errori di fatto, cosa **togliere**, cosa manca davvero, voto da 1 a 10. Massimo mezza pagina.

Output in `02-<partecipante>.md`. Per la critica bastano modelli leggeri.

## Fase 3 — Sintesi (Claude)
Scrivi `03-sintesi.md`:
- **Convergenze e divergenze**, in una tabella breve.
- **Controllo dei fatti:** strumenti che l'utente non ha, repo o librerie citati senza verifica (verifica con una ricerca quando puoi), stime di tempo e costo irrealistiche, contraddizioni interne ("non sviluppiamo per mesi" accanto a sei componenti nuovi).
- **Tagli:** elenco esplicito di cosa hai tolto e perché. Le cose utili ma non urgenti vanno nell'elenco delle idee.
- **Piano MVP a fasi:** ogni fase ha valore da sola, con un criterio di stop.
- **Domande per l'utente:** al massimo tre, solo decisioni che spettano a lui.

## Fase 4 — Decisione dell'utente
Presenta la sintesi in breve e integra le risposte. Se l'utente porta un altro parere esterno (per esempio una revisione incollata da un'altra AI), integralo **una volta**, con lo stesso controllo dei fatti e gli stessi tagli, poi chiudi.

## Fase 5 — Prompt di esecuzione
Scrivi **un unico prompt completo** in `04-prompt.md`, pronto per Claude Code o Codex, con:
- vincoli e cosa **non** fare;
- struttura e contenuti attesi;
- criteri di completamento, distinguendo "verificato" da "non verificato";
- il **primo test reale**: cosa dimostra che il risultato serve davvero.

Mai un prompt con blocchi aggiuntivi incollati in coda: sempre riscritto intero.

---

## Regole
- Non dichiarare verificato ciò che non hai verificato.
- Le chiamate a Codex, Gemini e altri servizi consumano le loro quote: niente chiamate a pagamento senza approvazione.
- Se l'utente tiene un registro dei progetti, a fine brainstorming proponi di registrare il nuovo progetto (senza farlo da solo) e annota l'esito nel registro.
- Rispondi nella lingua dell'utente.
