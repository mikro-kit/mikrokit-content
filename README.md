# mikrokit-content — geteilter Content-Pool

Dies ist der **geteilte Content-Pool** für die Projekte der Compagnie mikro-kit
und die Regiearbeiten von Magali Tosato. Reines Daten-Repo: Projekt-Markdown +
Bilder, keine Layouts, kein Build.

## Wer nutzt diesen Pool

Zwei Jekyll-Sites binden diesen Ordner als **Git-Submodule** ein:

- `Website — mikrokit-ch/live-kopie-mikro-kit.github.io/` (Arbeitskopie, Submodule `_pool`)
- `Website — magalitosato/magalitosato/` (Submodule `_pool`)

In beiden Sites zeigen die Collection-Ordner `_projects/de` und `_projects/fr`
per Symlink auf `_pool/projects/de` bzw. `_pool/projects/fr`.

Ein Edit hier erscheint nach `git submodule update --remote _pool` und erneutem
Jekyll-Build auf **beiden** Seiten.

## Struktur

```
projects/
  de/*.md     # deutsche Fassungen der Projekte
  fr/*.md     # französische Fassungen
images/       # projektbezogene Bilder (optional; viele nutzen Contentful-URLs)
```

## Feld-Konvention (Frontmatter)

- `title`, `ref`, `year`, `location`, `language` (Sprachfassung de/fr)
- `status` (past/current/upcoming) — Filterachse
- `scope` (production/coproduction)
- `image-url` (meist Contentful) oder lokal unter `images/`
- `credits:` strukturierter Block (`regie`, `dramaturgie`, …)
- **`magali_regie: true|false`** — markiert, ob es eine Regiearbeit von Magali ist.
  Die Magali-Site zeigt unter „Regiearbeiten" alle Projekte mit
  `magali_regie: true` ODER wo `credits.regie` „Magali" enthält. Collective-/
  Kurationswerke (gestalten, sammlung-verlust, trouble) sowie `profil`/`TEMPLATE`
  stehen auf `false` — von Sadek/Magali bei Bedarf zu korrigieren.

## Hinweis

Inhalte sind teils Platzhalter (status/scope), echte Zuordnung folgt im
Content-Audit. Keine erfundenen Produktionsfakten.
