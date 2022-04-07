Below is the preliminary list of softwares to use or already used in the project, with the input data they use and their roles.
| Software    | Input Data                    | Role                              |
|-------------|-------------------------------|-----------------------------------|
| FastQC      | Raw DNA and RNA Sequences     | Evaluate the quality of the data  |
| Trimmomatic | Untrimmed RNA Sequences       | Trim the untrimmed sequences      |
| Megahit     | Trimmed RNA and DNA sequences | Metagenome assembly of the data   |
| MetaQuast   | Assembled Data                | Evaluation of metagenome assembly |
| Metabat     | Assembled Data                | Binning                           |
| CheckM      | Bins                          | Evaluation of Bins                |
| Prokka      | Bins                          | Annotation of Bins                |
| BWA         | Bins and RNA Sequence         | RNA mapping to bins               |
| SAMTools    | RNA map to bins               | Check the coverage                |
| Phyloplan   | DNA Sequences                 | Phylogenetic placement            |   
   
   
The scripts are going to be named as in the following scheme:   
Software-Name_Goal_Step#.sh (e.g. megahit_assembly_3.sh)