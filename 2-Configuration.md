The pipeline is configured with two main files, one for the server allocations and one contains the runtime parameters

## Run-time parameters (Pipeline-Metagenome_config.yaml)

The run-time parameters are configured in the separate yaml-file. The pipeline is shipped with an example file, called `Pipeline-Metagenome_config.yaml`. The content of it

```
pipeline-folder: "/users/fischerd/git/Pipeline-Metagenome"
pipeline-config: "/scratch/project_2006153/CO2/Pipeline-Metagenome_config.yaml"
project-folder: "/scratch/project_2006153/CO2"  
rawdata-folder: "/scratch/project_2006153/CO2/FASTQ/RAW" 
server-config: "/users/fischerd/git/Pipeline-Metagenome/Pipeline-Metagenome_server_config.yaml"
samplesheet-file: "/scratch/project_2006153/CO2/samplesheet.tsv"
local-scratch: $LOCAL_SCRATCH
tmp: "/scratch/prject..."
contamination-folder: "/scratch/project_2006153/CO2/Contamination/"
contamination-refs: ["ARS-UCD1.2_Btau5.0.1Y.fa"]

urls:
    host: ""

params:
  fastp:
    trim_front1: 12
    trim_tail1: 0
    trim_front2: 0
    trim_tail2: 0
  fastqc:
    threads: 20
  star:
    overhang: 149
    limitGenomeGenerateRAM: 300647710720
  concoct:
    maxClusters: 4000
    bedcut: 10000000
```

The upper part of the configuration defines the various paths, whereas the lower part gives then project specific parameters.

### pipeline-folder
: "/users/fischerd/git/Pipeline-Metagenome"

### pipeline-config: "/scratch/project_2006153/CO2/Pipeline-Metagenome_config.yaml"
project-folder: "/scratch/project_2006153/CO2"  
rawdata-folder: "/scratch/project_2006153/CO2/FASTQ/RAW" 
server-config: "/users/fischerd/git/Pipeline-Metagenome/Pipeline-Metagenome_server_config.yaml"
samplesheet-file: "/scratch/project_2006153/CO2/samplesheet.tsv"
local-scratch: $LOCAL_SCRATCH
tmp: "/scratch/prject..."
contamination-folder: "/scratch/project_2006153/CO2/Contamination/"
contamination-refs: ["ARS-UCD1.2_Btau5.0.1Y.fa"]