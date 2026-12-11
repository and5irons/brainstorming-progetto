# brainstorming-progetto

Skill per Claude: fa lavorare **più modelli** (Claude, Codex, Gemini, ChatGPT) sull'avvio di un progetto e restituisce
**un piano solo** e **un prompt solo**, pronto da eseguire.

Proposte indipendenti, critica incrociata, poi una sintesi che **taglia**: ogni giro di revisione tende ad aggiungere,
il brainstorming esiste per fermarsi.

## Esempio d'uso

La skill è nata mentre definivo come far collaborare più modelli nei miei progetti.
Puoi provarla con un caso semplice: un registro di idee in Markdown in cui ritrovare
le idee per tema. Dopo aver [installato la skill](#installazione), apri la cartella
del progetto in Claude Code e incolla il prompt qui sotto.

### Prompt da copiare

```text
Usa la skill brainstorming-progetto per progettare un registro di idee in Markdown.
Ho un’ora. Prima scrivi il brief e chiedimi di approvarlo.
Raccogli proposte indipendenti dai modelli disponibili e fai un giro di critica.
Dammi un piano minimo, le idee da rimandare e un unico prompt di esecuzione.
Come prima prova voglio salvare tre idee e ritrovarne una per tema.
```

## Il flusso

```mermaid
flowchart TD
    B["Fase 0 · brief<br/>problema, vincoli, risorse reali, cosa non si vuole"] --> P
    subgraph P["Fase 1 · proposte indipendenti, ognuno vede solo il brief"]
        direction LR
        C["Claude"]
        X["Codex<br/>codex exec"]
        G["Gemini<br/>gemini -p"]
        H["ChatGPT<br/>incollato a mano"]
    end
    P --> K["Fase 2 · critica incrociata<br/>un solo giro: errori, cosa togliere"]
    K --> S["Fase 3 · sintesi<br/>fatti verificati, tagli espliciti, MVP a fasi"]
    S --> D["Fase 4 · decisione dell'utente"]
    D --> E["Fase 5 · un unico prompt di esecuzione"]
```

## Le quattro regole

1. **Proposte indipendenti prima, critica dopo**: chi vede subito la prima proposta la ricalca.
2. **Solo risorse reali**: strumenti che non hai non entrano nel piano.
3. **Budget di complessità**: ogni aggiunta sostituisce qualcosa o si giustifica per l'MVP.
4. **Al massimo due giri, poi si esegue.**

## File prodotti

```text
brainstorming/2026-12-11-personal-os/
├── 00-brief.md
├── 01-claude.md  01-codex.md  01-gemini.md  01-chatgpt.md
├── 02-claude.md  02-codex.md  …
├── 03-sintesi.md
└── 04-prompt.md
```

Chi riprende il lavoro con un'altra AI legge la cartella e sa a che punto si è.

**Costo.** Ogni partecipante esterno consuma la propria quota: due chiamate (proposta e critica) per modello.
Senza Codex o Gemini installati il brainstorming gira con i partecipanti disponibili e lo dichiara.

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
- `dist/SKILL.single.md` — la stessa skill in un file solo, per caricarla su Claude (app e web).

Licenza MIT, vedi [`LICENSE`](LICENSE).
