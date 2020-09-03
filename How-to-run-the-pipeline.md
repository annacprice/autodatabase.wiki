## Setting the parameters
There are three global parameters needed to run autodatabase which are set in `nextflow.config`:
* **params.addFasta**
The directory containing the assemblies to be added to the database. Should consist of sub-directories where the fastas
are sorted into named directories for each taxon
* **params.newDatabase**
The directory where the results of the workflow will be saved. The default is `${baseDir}/results`.
* **params.currentDatabase**
Autodatabase can build on top of the fasta files from a previous database build. If there is no previous database build then set to `null`

## Running the pipeline

To run the pipeline:
```
nextflow run main.nf -profile [docker, singularity]
```
The parameters can also be set on the command line like so
```
nextflow run main.nf -profile [docker, singularity] --addFasta path/to/fasta --currentDatabase path/to/current/database --newDatabase path/for/output
```
overriding `nextflow.config`