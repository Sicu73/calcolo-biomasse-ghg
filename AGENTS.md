# calcolo-biomasse-ghg — repository condiviso

Le regole generali e la revisione corrente del protocollo **MAO-CTCP** sono nel repository privato `Sicu73/istruzioni-ai`. Consulta [`istruzioni/globali.md`](https://github.com/Sicu73/istruzioni-ai/blob/main/istruzioni/globali.md) e la [skill ufficiale](https://github.com/Sicu73/istruzioni-ai/blob/main/skills/mao-ctcp/SKILL.md) prima di iniziare. Se la fonte non è accessibile, usa l’ultima copia verificata e segnala il limite quando incide sul lavoro.

**Mr. Johnny è l’unico orchestratore. Carlo conserva ogni decisione finale.** Le regole qui sotto e in [`AI_WORKFLOW.md`](AI_WORKFLOW.md) descrivono il lavoro su questo progetto.

## Protocollo Git (obbligatorio)

1. **Prima di iniziare a lavorare**: `git pull --rebase origin main`.
2. Fai **commit piccoli e mirati** (una modifica logica per commit).
3. **Prima di ogni push**: `git fetch origin`, poi `git rebase origin/main`,
   risolvi gli eventuali conflitti, quindi `git push origin main`.
4. **Mai** `git push --force` / `--force-with-lease` su `main`.
5. Se un conflitto tocca codice modificato di recente dall'altro agente,
   **integra entrambe le modifiche** — non scartare il lavoro altrui.
6. Pusha spesso: meno divergenza = meno conflitti.
7. Messaggio di commit breve e descrittivo, coerente con lo storico del repo.

## Verifica prima del push

- `node --check ghg-puntuali/app.js` (sintassi).
- Controlla che l'app si carichi: il catalogo matrici si popola e il calcolo
  gira (caricando `ghg-puntuali/index.html`).
- Non pubblicare se la verifica fallisce.

## Fatti del progetto

- Sito **statico** servito da **GitHub Pages dal ramo `main`**: ogni push su
  `main` aggiorna il sito live. Nessuna build. I test automatici controllano
  i ricalcoli dei due strumenti GHG.
- App in `ghg-puntuali/` (`index.html`, `app.js`, `styles.css`,
  `data/uni11567-derived.js`); la root `index.html` è il simulatore economico.
- Il file dati `ghg-puntuali/data/uni11567-derived.js` è grande (~443 KB):
  `python -m http.server` a volte non ne serve il corpo → per la preview locale
  usa un server multi-thread, oppure verifica direttamente su GitHub Pages.
- Modello di calcolo: confronto **lato fornitura** (ec + etd + credito) del
  profilo puntuale contro la riga standard UNI; `ep` (processo/upgrading) è
  escluso dal confronto perché compete all'impianto, non al fornitore.

## Protocollo multi-agente

Questo repo puo essere lavorato anche con Google Antigravity e Google AI Studio/Antigravity Agent, oltre a Codex e Claude Code. Il protocollo operativo comune e in `AI_WORKFLOW.md`.

- Un solo agente alla volta deve avere responsabilita di scrittura sul ramo attivo.
- Se piu agenti lavorano in parallelo, usare branch o worktree separati.
- Prima di passare lavoro a un altro agente, lasciare un handoff con obiettivo, file toccati, comandi eseguiti, verifiche, rischi aperti e prossimo passo.
- Codex, Claude Code e gli altri agenti svolgono i compiti autorizzati. L’assegnazione di incarichi ad altri agenti spetta a Mr. Johnny. Evitare loop automatici tra agenti.
- Antigravity e Google AI Studio seguono `AGENTS.md` e le skill in `.agents/skills/`; Claude Code segue `CLAUDE.md` e `.claude/skills/`.
- Non inserire segreti, token o credenziali in prompt, commit, skill o file MCP versionati.
