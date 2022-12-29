Naturally, there are different ways to setup a metagenomics analysis project and include a Snakemake pipeline. Here, we describe our personal way. All examples and suggestions are written with reference to this setup.

## Installation of the pipeline
The pipeline is hosted on GitHub and as such you can clone it from there to your local computer/server. Although, the pipeline can be run locally, due to the high resource demand it is not feasible and it is recommended to run it on a HPC-cluster.

Personally, I have stored all GitHub repositories (including computational pipelines) centrally in my home folder, as I use them for various projects. Hence, it is not practical to store the pipelines inside the project folder. Here, it becomes obvious that it is beneficial when the plain code and the configuration are not tangled together. So, first we create in the home folder the corresponding folder

```
mkdir ~/git
```
and then clone the latest version into to

```
cd ~/git
git clone https://github.com/fischuu/Pipeline-Metagenome.git
```

This pipeline is under active development and the latest version is always available in den dev-branch, if you are interested in using the latest version, you can also use the latest development version However, please also be aware that this version is not always stable.
To install it, run

```
git clone --branch dev https://github.com/fischuu/Pipeline-Metagenome.git
```

## Software requirements
The pipeline is preconfigured to use (a) docker/singularity and (b) the slurm queueing system. If you server runs another system, it most likely is supported by Snakemake, but I do not have the experience with other systems and cannot provide a preconfigured resource allocation file for that system, please consult tin that case the relevant part of the Snakemake manual.

Further, all the required software is bundled in ready Docker container and the pipeline is configured such that it downloads the corresponding images automatically. However, if you prefer to use your own docker container or a specific version of a tool, you can change the url of the docker in the pipeline main file `Snakefile-Pipeline-Metagenome.smk` in the part `##### Define the required docker images #####`. In version 0.3.21, the following docker containers are configured

```
##### Define the required docker images #####
config["singularity"] = {}
config["singularity"]["samtools"] = "docker://fischuu/samtools:1.9-0.2"
config["singularity"]["fastp"] = "docker://fischuu/fastp:0.20.1"
config["singularity"]["star"] = "docker://fischuu/star:2.7.5a"
config["singularity"]["wgs"] = "docker://fischuu/wgs:0.2"
config["singularity"]["r-gbs"] = "docker://fischuu/r-gbs:4.2.1-0.1"
config["singularity"]["megahit"] = "docker://fischuu/megahit:1.2.9-0.2"
config["singularity"]["bowtie2"] = "docker://fischuu/bowtie2:2.4.4-0.1"
config["singularity"]["prodigal"] = "docker://fischuu/prodigal:2.6.3-0.1"
config["singularity"]["eggnog"] = "docker://fischuu/eggnog:latest"
config["singularity"]["subread"] = "docker://fischuu/subread:2.0.1-0.1"
config["singularity"]["concoct"] = "docker://nanozoo/concoct:latest"
```

Naturally, instead of using docker container you can also install the required tools manually on the system. Another option is the use of conda environments, but due to the large amount of files that conda enviroments create I personally do not use them and hence the pipeline is not preconfigured for them.

One important software requirement is of course also Snakemake itself. How to install it is written in the Snakemake manual here:
https://snakemake.readthedocs.io/en/stable/getting_started/installation.html

## Project setup
Once the pipeline is installed, you want to apply it to some project data. For that, I prefer to have a separate folder on my `/scratch`-space of my server, e.g.

```
mkdir -p /scratch/project_10000/Example_Run
```

Within that project folder, I would then store the pipeline configuration files as well as the raw and the results.
Hence, I would copy the example files that are shipped with the pipeline to the folder

```
cd /scratch/project_10000/Example_Run
cp ~/git/Pipeline-Metagenome/*.yaml .
cp ~/git/Pipeline-Metagenome/*.sh .
```

And then also create the folder that will contain the raw data

```
mkdir -p /scratch/project_10000/Example_Run/FASTQ/RAW
```

(I have the habbit to write project folders capitalized).