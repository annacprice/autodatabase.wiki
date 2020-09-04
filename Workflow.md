The first stage of the workflow is to create two initial input channels: `EditFasta` and `OldFasta`. The `EditFasta` channel is created from `params.addFasta`, it should contain new fasta files to be added to the database. The channel uses the mapping `.map { file -> tuple(file.getParent().getName(), file)}` to map each fasta file to the name of the directory it sits in (the fastas should be sorted into directories for each taxon where the directoy name is the taxon name separated by underscores). The `OldFasta` channel is created from `params.currentDatabase` and should contain fastas files from a previous database build, which have already been mapped to their tax ID. If there is no previous database build then `params.currentDatabase` should be set to `null`, creating an empty channel for `OldFasta`. 

The main workflow then calls three component workflows: `prepareNewFasta`, `selectFasta` and `krakenBuild`.


## prepareNewFasta
The `prepareNewFasta` workflow component takes the new fasta files to be added to the database (i.e. the `EditFasta` channel) and looks up the tax ID and adds it to the sequence headers and the filename. Fasta files from previous database builds skip this stage (i.e. the `OldFasta` channel).

`prepareNewFasta` contains one process called `autoDatabase_addTaxon`. This process takes an individual fasta and its taxon/directory name as input and uses the `taxadd` script to add the tax ID to the sequence headers and filenames. The `taxadd` script uses the NCBI taxonomy `names.dmp` to look up the tax ID. The output of `autoDatabase_addTaxon` is the tax ID mapped fasta.

Once the `prepareNewFasta` workflow component has finished executing, the `AllFasta` channel is created containing the output fasta from `autoDatabase_addTaxon` and the fasta files from `OldFasta`. The fasta are mapped to their tax ID which is scraped from the filename `.map{ file -> tuple(file.getName().split("_")[0], file) }`. They are then grouped by tax ID using `.groupTuple(sort: true)`.

## selectFasta

## krakenBuild