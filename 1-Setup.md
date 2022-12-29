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