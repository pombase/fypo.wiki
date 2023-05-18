
There is a [full tutorial](https://oboacademy.github.io/obook/lesson/contributing-to-obo-ontologies/) in the obook website that covers the whole process, from installing, setup to the editing and pushing to GitHub. Here is a brief summary assuming you have already visited the [wiki setup page](./Setup-before-editing.md)


## PRE- FYPO editing in Protege (to add external ontology terms required for logical definitions)

* cd `src/ontology/imports`
* Edit chebi_terms.txt (or other txt file to add IDs)
* `cd ..` go back to `src/ontology`
* `sh run.sh make imports/chebi_import.owl`. This script changes imports/chebi_import.owl
* Commit if wanted.
  * `git add imports/go_import.owl`
  * `git add imports/go_terms.txt`
  * `git commit -m "whatever"`
