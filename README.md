# brainstorming-progetto

Skill per Claude: una **tavola rotonda moderata**. La chat principale fa il moderatore, convoca 3-5 agenti con ruoli
diversi (stesso provider, modelli diversi), gira a ciascuno le risposte **integrali** degli altri per più giri e alla fine
riporta cosa è emerso: consenso, dissensi, chi ha cambiato idea e perché, piano d'azione.

## Perché una tavola rotonda
Chiedere a più modelli e poi fare la media dà quattro liste simili. Il valore arriva quando i partecipanti **si leggono e si
rispondono**: lo scettico smonta una stima, l'esperto ritira un numero non verificato, il pragmatico trasforma il consenso
in un calendario. Il moderatore non partecipa: passa i testi senza riassumerli e porta al tavolo i fatti verificati.

## Il flusso

```mermaid
flowchart TD
    Q["Fase 0 · inquadramento<br/>obiettivo, vincoli, risorse reali, divieti"] --> T["Fase 1 · tavolo<br/>esperto · pragmatico · scettico · +ruoli del tema"]
    T --> A["Fase 2 · apertura<br/>risposte indipendenti, in parallelo"]
    A --> C["Fase 3 · confronto (max 3 giri)<br/>ognuno riceve le risposte integrali degli altri"]
    C -->|note del moderatore:<br/>fatti verificati, domande sulle divergenze| C
    C --> R["Fase 4 · resoconto<br/>consenso, dissensi, piano, max 3 decisioni"]
    R -->|fatti nuovi dall'utente| X["giro extra con gli stessi agenti"]
    X --> R
```

## Esempio reale

> *"Voglio vendere il mio libro appena pubblicato in self su Amazon, budget zero: piano e copie in 12 mesi."*

Tavolo: esperto KDP (modello forte), marketer organico, scettico, pragmatico (modelli leggeri). Apertura + 2 giri, 12 chiamate.

| | Prudente | Realistico | Ottimistico |
|---|---|---|---|
| Stime al giro di apertura | 25-60 | 80-250 | 300-900 |
| Stime all'ultimo giro | 40 | 110-130 | 350-400 |

Cosa ha spostato le posizioni: il moderatore ha verificato che il Kindle Countdown esiste solo su .com e .co.uk, che le
traduzioni AI vanno dichiarate a KDP e che quell'estate non c'erano Mondiali; l'esperto ha ritirato la stima di
"500-2.000 download per promo"; lo scettico ha costretto il marketer a dimezzare i contenuti realistici in 5 ore a
settimana. Quando l'utente ha detto che il canale principale non esisteva più, un giro extra ha riallineato stime e calendario.

## Come si ingaggiano gli agenti
1. Subagenti dell'harness (es. tool Agent con `model` in Claude Code), ripresi tra un giro e l'altro.
2. CLI headless: `claude -p --model <modello> "<prompt>"`.
3. Opzionali, con l'ok dell'utente: `codex exec`, `gemini -p`, o un'app di chat esterna in cui incollare il prompt.

Sopra le 15 chiamate la skill chiede conferma prima di partire.

## File prodotti

```text
brainstorming/2026-12-18-vendite-libro/
├── 00-domanda.md
├── 01-tavolo.md          ruoli, modelli, id degli agenti
├── giro-1-<ruolo>.md …   apertura e confronti
└── 99-resoconto.md
```

## Variante progetto / architettura
Per progetti software, dopo la decisione dell'utente la skill scrive un unico prompt di esecuzione (`04-prompt.md`)
per un agente di coding, con vincoli, criteri di completamento e primo test reale.

## Installazione

**Claude Code** (tutti i progetti):
```bash
git clone https://github.com/and5irons/brainstorming-progetto.git ~/brainstorming-progetto
mkdir -p ~/.claude/skills && ln -s ~/brainstorming-progetto ~/.claude/skills/brainstorming-progetto
```
**Codex**: stesso link simbolico in `~/.agents/skills/` (o in `.agents/skills/` del progetto).
**Claude (app e web)**: carica `dist/SKILL.single.md`, rinominato `SKILL.md`.

## File
- `SKILL.md` — le istruzioni della skill.
- `dist/SKILL.single.md` — la stessa skill in un file solo, per Claude (app e web); la CI controlla che sia identico.
- `CHANGELOG.md` — le versioni.

Licenza MIT, vedi [`LICENSE`](LICENSE).
