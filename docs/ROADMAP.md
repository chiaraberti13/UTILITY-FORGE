# Roadmap Utility Forge

Fonte unica di pianificazione al percorso canonico previsto da `AGENTS.md`. Competenze di riferimento: [COMPETENZE.md](COMPETENZE.md). Standard grafici: [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md).

## Classificazione e inventario

Progetto **parziale/maturo**: monorepo di strumenti autonomi, *privacy-first*, ognuno nella propria cartella con README. Gli strumenti presenti sono reali e documentati; gli standard trasversali (identità visiva condivisa, parità IT/EN, accessibilità) sono in consolidamento.

| Strumento | Cartella | Stack / esecuzione | Stato |
|---|---|---|---|
| EPS Barcode Generator | `barcode-eps-wizard/` | HTML/JS monofile · solo browser | FEATURE_DONE (da verificare) |
| PHP Image Converter | `php-image-converter/` | PHP + GD/ImageMagick · server proprio | FEATURE_DONE (da verificare) |
| Privacy & Metadata Forensics Studio | `privacy-metadata-scrubber/` | HTML/JS · solo browser | FEATURE_DONE (da verificare) |
| Document Redaction & Sanitization Studio | `document-redaction-studio/` | HTML/JS · solo browser | FEATURE_DONE (da verificare) |
| PDF Power Suite | `pdf-power-suite/` | HTML/JS · solo browser | FEATURE_DONE (da verificare) |
| Batch Renamer & File Organizer Pro | `batch-renamer-pro/` | HTML/JS · browser Chromium (File System Access API) | FEATURE_DONE (da verificare) |

«FEATURE_DONE (da verificare)» = funzionalità presente e documentata nel README dello strumento; restano verifiche globali esplicitamente tracciate sotto (smoke test, parità linguistica, applicazione del design system, accessibilità).

## Attività trasversali

| ID | Priorità | Stato | Dipendenze | Criterio di chiusura |
|---|---|---|---|---|
| UF-DOC-01 | P1 | DONE | — | `docs/COMPETENZE.md` allineato allo standard permanente dell'ecosistema |
| UF-DOC-02 | P1 | DONE | — | `docs/DESIGN_SYSTEM.md` presente con identità verificata e fonte canonica |
| UF-DOC-03 | P1 | FEATURE_DONE | — | Questo `docs/ROADMAP.md` con inventario reale e criteri di chiusura |
| UF-UX-01 | P1 | TODO | UF-DOC-02 | Applicare l'identità condivisa (palette, header, stati, responsive) a ciascuno strumento, senza rompere il *privacy-first* |
| UF-I18N-01 | P1 | PARTIAL | — | Parità IT/EN di UI, errori e README per ogni strumento (README repo già bilingue) |
| UF-A11Y-01 | P2 | TODO | UF-UX-01 | Audit WCAG 2.2 AA con evidenze riproducibili (tastiera, contrasto, focus, stati) |
| UF-QA-01 | P2 | TODO | — | Smoke test per ciascuno strumento ed elaborazione **locale** confermata (nessuna richiesta esterna) |
| UF-REL-01 | P3 | TODO | tutte | Verifica da checkout pulito, assenza di segreti, build/deploy documentati, pubblicazione su `main` |

## Verifiche differite

- Conferma per ogni strumento browser-only dell'assenza di chiamate di rete (elaborazione locale dichiarata nei README).
- Verifica reale cross-browser di PDF Power Suite, Redaction Studio e Batch Renamer (quest'ultimo richiede File System Access API, quindi Chromium).
- Revisione linguistica contestuale IT/EN, non solo presenza delle traduzioni.

## Ripresa

A ogni sessione: rileggere questo file, sincronizzare `main`, scegliere le attività a maggiore impatto sulla chiusura (standard trasversali prima di nuovi strumenti), pubblicare ogni tranche verificata su `main` senza force push e verificare l'HEAD remoto. Non introdurre nuovi strumenti estranei agli obiettivi solo per prolungare il progetto; ogni nuovo strumento resta autonomo e *privacy-first*.
