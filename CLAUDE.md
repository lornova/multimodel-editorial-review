# CLAUDE.md -- multimodel-editorial-review

## Identità del progetto

**Nome:** `multimodel-editorial-review`
**Tipo:** plugin pubblico per Claude Code
**Autore:** Lorenzo Novara ([lornova.it](https://lornova.it))
**Repo pubblico:** [github.com/lornova/multimodel-editorial-review](https://github.com/lornova/multimodel-editorial-review)
**Licenza:** MIT
**Stato:** v0.3.0 (2026-07-10; primo rilascio pubblico v0.1.0, 2026-04-27)

Plugin che orchestra una review editoriale di prosa tecnica con un secondo modello indipendente. Claude (Anthropic) orchestra; Codex (OpenAI) fa da revisore esterno read-only. Due fasi sequenziali (contenuti, stile), filtro critico dei findings, applicazione patch, pass di verifica obbligatorio, sintesi. Dalla 0.3.0: fase opzionale di fedeltà traduttiva (confronto sezione per sezione di una traduzione col suo sorgente) e profili di override multipli per repo.

Il plugin è nato dal bisogno di review editoriali serie su un libro di matematica per informatica (`D:\LaTeX\Matematica_per_Informatica`, *Fondamenti di matematica per studenti di informatica*) ed è stato generalizzato a qualsiasi prosa tecnica didattica.

## Filosofia

- **Multi-modello, non multi-istanza.** Un secondo modello della stessa famiglia non è una review indipendente: è auto-conferma. Serve davvero un'altra famiglia.
- **Methodology vs orchestration split.** La skill conosce la metodologia tool-neutra; gli slash command sanno come eseguirla qui e ora con i tool concreti. Cambiare il revisore esterno significa riscrivere solo il bridge negli slash command.
- **Language- e domain-agnostic.** Default in inglese, override-able via convenzione di path. La cartella `examples/italian-math-textbook/` dimostra il caso non-inglese, non-anglosassone.
- **Anti-bias rules.** Claude e Codex condividono bias correlati su registro e tono. La metodologia li enumera e istruisce l'orchestratore a respingere findings che li riflettono.

## Struttura del repo

```
multimodel-editorial-review/
├── .claude-plugin/
│   └── plugin.json                      # manifest, dichiara codex@openai-codex come dipendenza
├── skills/
│   └── editorial-review/
│       └── SKILL.md                     # methodology + default focus text in inglese
├── commands/
│   ├── content.md                       # /multimodel-editorial-review:content <file> [profile]
│   ├── style.md                         # /multimodel-editorial-review:style <file> [profile]
│   ├── translation.md                   # /multimodel-editorial-review:translation <source> <translation> [profile]
│   └── verify.md                        # /multimodel-editorial-review:verify <file> [profile]
├── examples/
│   └── italian-math-textbook/           # esempio real-world, contenuto in italiano
│       ├── AGENTS.md                    # da copiare alla root del repo utente
│       ├── LEGGIMI.md                   # quick-start italiano
│       ├── README.md                    # spiegazione in inglese dell'esempio
│       ├── focus-content.md             # override fase contenuti (italiano)
│       ├── focus-style.md               # override fase stile (italiano)
│       └── focus-verify.md              # override pass di verifica (italiano)
├── README.md                            # vetrina pubblica (inglese)
├── LICENSE                              # MIT
├── CHANGELOG.md                         # Keep a Changelog + SemVer
└── .gitignore
```

## Convenzioni di scrittura

- **Inglese** per tutto ciò che è "API pubblica" del plugin: manifest, `README.md`, `CHANGELOG.md`, `SKILL.md`, body degli slash command, default focus text, `LICENSE`.
- **Italiano** solo nella cartella `examples/italian-math-textbook/`. Quella cartella è un esempio real-world tratto dal libro che ha motivato il plugin: i file sono in italiano deliberatamente. Niente generalizzazioni, niente tagli di riferimento al libro: lasciare i path effettivi (`Fondamenti.tex`, `chapters/parte-NN/`) come reference.
- **Niente em-dash o en-dash** nel testo discorsivo (coerenza col tono del libro motivante e con il fatto che il plugin tratta proprio quella regola). Sostituire con due punti, virgola, parentesi.
- **Niente emoji** salvo richiesta esplicita.
- **Markdown semplice.** Header H1/H2/H3, code fence, tabelle, blockquote: tutto OK. Niente HTML inline, niente decorazioni.
- **Tono inglese**: tecnico-personale, prima persona dove serve onestà autoriale (nel `README.md` e nel blog post). Niente marketing-speak.

## Come si lavora sul plugin

### Sviluppo del codice del plugin

```bash
cd D:\Progetti\multimodel-editorial-review
claude
```

Niente `--plugin-dir`: in questa modalità il plugin **non** è caricato come plugin, è codice sorgente da modificare. Per testare le modifiche durante lo sviluppo, apri **un'altra istanza** di Claude Code in un repo reale (vedi sotto).

### Test del plugin su un repo reale

```bash
cd D:\LaTeX\Matematica_per_Informatica
claude --plugin-dir D:\Progetti\multimodel-editorial-review
```

Dentro la sessione, dopo modifiche al plugin, `/reload-plugins` ricarica senza riavvio. Lo smoke test canonico è la review di un capitolo del libro.

### Workflow di release

1. Aggiornare `CHANGELOG.md` (sezione nuova in cima, formato Keep a Changelog).
2. Bumpare `version` in `.claude-plugin/plugin.json` secondo SemVer.
3. Commit con messaggio tipo `Release v<version>`.
4. Tag git seguendo la convenzione plugin Claude Code: `multimodel-editorial-review--v<version>`. Comando di servizio: `claude plugin tag --push` (deriva tag da manifest, valida congruenza, pusha).
5. Push del tag (lo fa già `claude plugin tag --push`).
6. (Futuro) pubblicazione su un marketplace, quando emergerà l'esigenza.

## Dipendenze

- **Plugin Codex** (`codex@openai-codex`): dichiarato come dipendenza nel manifest. Fornisce il subagent `codex:codex-rescue` che il plugin usa come bridge. L'utente che installa il plugin deve avere anche Codex CLI configurato e autenticato.

## Override convention

Gli utenti del plugin sovrascrivono i focus text di default mettendo nel proprio repo:

```
<their-repo>/.claude/multimodel-editorial-review/focus-content.md
<their-repo>/.claude/multimodel-editorial-review/focus-style.md
<their-repo>/.claude/multimodel-editorial-review/focus-translation.md
<their-repo>/.claude/multimodel-editorial-review/focus-verify.md
```

Gli slash command rilevano automaticamente questi file (lookup nel cwd dell'utente) e li usano al posto dei default. Non serve nessuna configurazione esplicita.

Dalla 0.3.0 ogni comando accetta un argomento finale opzionale di **profilo** (es. `en`): con un profilo il lookup diventa `.claude/multimodel-editorial-review/<profilo>/focus-*.md`, e se il file di profilo manca si usa il default della skill (nessun fallback sull'override base, che può codificare convenzioni non pertinenti, per esempio un'altra lingua). Caso d'uso canonico: libro bilingue con un set di override per edizione.

`AGENTS.md` alla root del repo utente è invece convenzione di **Codex CLI** (non del plugin): Codex la legge da sola come contesto persistente. Il plugin la sfrutta indirettamente, e la cita nei focus text di default e in `examples/italian-math-textbook/AGENTS.md` come riferimento concreto.

## Cose da non fare

- **Niente commit autonomi.** Lorenzo decide ritmo e granularità dei commit. Non chiudere mai un turno con "procedo col commit?": aspetta che lo dica lui.
- **Niente force push su `main`** senza avvertirlo prima e ottenere conferma esplicita (regola generale Claude Code, e in particolare per repo pubblici). Se serve un amend del commit pubblico, è una decisione esplicita.
- **Niente modifiche all'API pubblica del plugin** (nomi degli slash command, struttura della directory di override) senza bump della major version e nota in `CHANGELOG.md`.
- **Niente emoji nei file del plugin** salvo richiesta esplicita.
- **Niente em-dash o en-dash nel testo discorsivo.** Coerenza con la regola che il plugin stesso applica.

## Memory e altri repo

Questo repo è separato dal repo del libro (`D:\LaTeX\Matematica_per_Informatica`). Una sessione di Claude Code aperta qui ha la propria memory dir, indipendente da quella del libro. I feedback specifici del libro (D eufonica, anglicismi informatici accettati, "no lo studente", convenzioni LaTeX, ecc.) **non sono pertinenti** al plugin: appartengono al libro.

Se un giorno il plugin avrà bisogno di un `AGENTS.md` alla root (per usare Codex sul codice del plugin stesso, ad esempio in review di pull request), va creato apposta, non copiato dal libro.

## Riferimenti

- **Repo plugin:** [github.com/lornova/multimodel-editorial-review](https://github.com/lornova/multimodel-editorial-review)
- **Plugin Codex (dipendenza):** [github.com/openai/codex-plugin-cc](https://github.com/openai/codex-plugin-cc)
- **Documentazione Claude Code plugin:** [code.claude.com/docs/en/plugins-reference](https://code.claude.com/docs/en/plugins-reference)
- **Documentazione plugin dependencies:** [code.claude.com/docs/en/plugin-dependencies](https://code.claude.com/docs/en/plugin-dependencies)
- **Repo motivante (privato, KDP esclusiva):** `D:\LaTeX\Matematica_per_Informatica` (*Fondamenti di matematica per studenti di informatica*)
- **Sito autore:** [lornova.it](https://lornova.it)
