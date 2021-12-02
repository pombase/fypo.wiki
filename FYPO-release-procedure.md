
## Protege  and owl tutorials

* http://wiki.geneontology.org/index.php/Category:Editor_Guide_2018

* 2020-04-09 Nico protege tutorial

* Classic OWL tutorials
*   http://owl.cs.manchester.ac.uk/publications/talks-and-tutorials/protg-owl-tutorial/
*   http://owl.cs.manchester.ac.uk/publications/talks-and-tutorials/fhkbtutorial/

## uPheno Patterns
* FYPO gdoc https://docs.google.com/document/d/1ODNkheNPWPgNeiYdQ1gRZVW3QxWdtpNMC9X9p52szpE/edit
* Patterns 
* https://github.com/obophenotype/upheno/issues
* https://github.com/obophenotype/upheno/tree/master/src/patterns (esp. dosdp-dev subdirectory)
* Also see the upheno.txt document

## Requirements and pre-startup configuration [placeholder]

* join phenotype-ontologies slack
* docker...
* ODK
* Git FYPO checkout
     * Edit this file: pombase-git/fypo/src/ontology/fypo-edit.obo


## Ontology Development Kit (ODK)

### new ODK release
 % docker pull obolibrary/odkfull
 % sh run.sh make update_repo

## FYPO editing [placeholder]

Edit, then quit protege.

## FYPO release,step-by-step

 Go to your/path/to/pombase-git/fypo/ and issue commands:


| Command  | Notes |
| ------------- | ------------- |
|  % git pull | -  |
|  % cd src/ontology | -  |
|  % sh run.sh make synonyms -B  | adds synonyms from .tsv file  |
|  % sh run.sh make fix_quality_issue -B | don't have to do this every time, but it fixes BFO:quality to PATO:quality, so do it every so often (especially if you've added "normal" or "abnormal" terms)|
| % sh run.sh make clear_obsoletes -B | only if anything has just gone obsolete|
|  git add fypo-edit.obo | - |
|% git commit -m 'commit message' fypo-edit.obo | "closes #123; closes #124;" will link the commit to, and automagically close, the ticket(s) |


