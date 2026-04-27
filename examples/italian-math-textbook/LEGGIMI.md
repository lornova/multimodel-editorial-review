# Override italiani per il plugin multimodel-editorial-review

Questa cartella contiene gli **override italiani** dei focus text del plugin [`multimodel-editorial-review`](https://github.com/lornova/multimodel-editorial-review), specifici per il progetto Matematica per Informatica.

Il plugin nasce in inglese ed è language/domain-agnostic: l'utente può sovrascrivere i focus text di default con i propri tramite la convenzione di path `.claude/multimodel-editorial-review/focus-{content,style,verify}.md`. È esattamente quello che fa questa cartella.

## File

| File | Override per |
|---|---|
| `focus-content.md` | Fase contenuti (correttezza matematica, ordine logico, definizioni, ipotesi) |
| `focus-style.md` | Fase stile (ritmo, registro, scorrevolezza, ripetizioni, calchi) |
| `focus-verify.md` | Pass di verifica post-patch |

I tre focus text sono in italiano e adattati al contesto Matematica per Informatica:
- rinviano esplicitamente ad `AGENTS.md` (alla root del repo) per le convenzioni editoriali del libro;
- esplicitano le convenzioni linguistiche consapevoli del progetto (D eufonica, punto decimale, virgolette alte, en-dash nelle date di vita) come **non** da segnalare;
- segnalano gli anglicismi informatici accettati (`framework`, `toolkit`, `stack`, `pipeline`) come parte del lessico ammesso.

## Come si usa

Da una sessione Claude Code aperta su questo repository (con il plugin `multimodel-editorial-review` installato e `openai-codex` come dipendenza):

```
/multimodel-editorial-review:content chapters/parte-01/logica_proposizionale.tex
```

Claude orchestra la review:
1. legge il file in autonomia;
2. trova `focus-content.md` in questa cartella e lo usa al posto del default inglese;
3. invoca Codex (via `Agent(codex:codex-rescue)`) con il focus text italiano;
4. filtra criticamente i findings, applica le patch sensate;
5. esegue il pass di verifica obbligatorio (con `focus-verify.md`);
6. produce la sintesi.

Al termine della fase contenuti Claude mostra la sintesi e chiede conferma. Su via libera:

```
/multimodel-editorial-review:style chapters/parte-01/logica_proposizionale.tex
```

Stesso flusso per la fase stile.

Per una verifica isolata su un file modificato a mano fra le fasi:

```
/multimodel-editorial-review:verify chapters/parte-01/logica_proposizionale.tex
```

## Riferimenti

- **Plugin**: [`github.com/lornova/multimodel-editorial-review`](https://github.com/lornova/multimodel-editorial-review)
- **Convenzioni editoriali del libro**: `AGENTS.md` alla root del repository (lette automaticamente da Codex)
- **Documento di alto livello sulla review**: `review_prompt.md` alla root del repository
- **Sezione "Review dei capitoli con Codex"**: `CLAUDE.md`
