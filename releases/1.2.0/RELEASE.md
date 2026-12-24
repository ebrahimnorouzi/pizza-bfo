# pizzabfo 1.2.0

Released on 2026-12-24 with OntoBoard 1.160.0, built by OntoBoard's own engine (ODK v1.6.1's Makefile, ROBOT 1.9.8, inside Protégé).

## What it is

| | |
|---|---|
| Classes | 84 |
| Object properties | 28 |
| Data properties | 1 |
| Annotation properties | 19 |
| Individuals | 0 |
| Logical axioms, imports included | 220 |
| Expressivity | RRESTRCUCINTUNIVRESTREH+IF |
| In OWL 2 DL | yes |

## How it was checked

- **Reasoner:** ELK finds the ontology, with its imports, consistent, and every class can have members (under a second). ELK reasons in OWL 2 EL: it ignores inverse properties, universal restrictions, cardinalities, unions and negation, so a contradiction that needs one of them goes unseen and the release goes out with it. HermiT reads all of OWL 2 DL; on a large ontology it takes longer.
- **Quality report** (`src/ontology/reports/pizzabfo-edit.owl-obo-report.tsv`): 0 errors, 0 warnings, 4 infos.
  - INFO missing_superclass: 4
- **OWL 2 DL profile:** OWL 2 DL Profile Report: [Ontology and imports closure in profile]
- **ODK's checks:** passed - a release stops at the first that fails.

## What changed since 1.1.0

2 added, 8 redefined, 2 moved (771 axioms to 778).

## What it imports

- **Imports refreshed:** no - the modules as they were.

| Import | Version |
|---|---|
| https://ebrahimnorouzi.github.io/pizza-bfo/pizzabfo/imports/bfo_import.owl | none given |
| https://ebrahimnorouzi.github.io/pizza-bfo/pizzabfo/imports/bfo_process_site_and_history_import.owl | none given |
| https://ebrahimnorouzi.github.io/pizza-bfo/pizzabfo/imports/bfo_specific_dependence_and_inherence_import.owl | none given |
| https://ebrahimnorouzi.github.io/pizza-bfo/pizzabfo/imports/nfdi-organization-identified-located_import.owl | none given |
| https://ebrahimnorouzi.github.io/pizza-bfo/pizzabfo/imports/nfdi-process-role-realization_import.owl | none given |
| https://ebrahimnorouzi.github.io/pizza-bfo/pizzabfo/imports/nfdi-role-borne-by-agent_import.owl | none given |
| https://ebrahimnorouzi.github.io/pizza-bfo/pizzabfo/imports/nfdi-temporal-region_import.owl | none given |
| https://ebrahimnorouzi.github.io/pizza-bfo/pizzabfo/imports/ro_import.owl | none given |
