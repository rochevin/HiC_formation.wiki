Studying 3D DNA conformation with **Hi-C**.
================

## Tutorial

### Prerequisites

We will work with a lot of various tools so please install
[`conda`](https://docs.conda.io/en/latest/miniconda.html).

`conda` manage tools instalation by the creation of **virtual
environments**, and make it easy to work with tools who need a lot of
dependencies.

### List of tools used during the training

#### Genome browser for Hi-C data (need java)

[`Juicebox`](https://github.com/aidenlab/Juicebox/wiki/Download).

#### Hi-C data analysis/visualisation tool

- [`hicexplorer`](https://hicexplorer.readthedocs.io/en/latest/content/installation.html)
  :
  - `conda create --name hicexplorer hicexplorer=3.6 python=3.8 -c conda-forge -c bioconda`.
- [`cooltools`](https://hicexplorer.readthedocs.io/en/latest/content/installation.html)
  :
  - `conda create --name cooltools cooltools=0.5.2 numpy=1.23.4 python=3.8.13 -c conda-forge -c bioconda`.
- [`juicertools`](https://github.com/aidenlab/juicer/wiki/Download) :
  - Download `juicertools`
    [here](https://s3.amazonaws.com/hicfiles.tc4ga.com/public/juicer/juicer_tools_1.22.01.jar)
  - Download java with conda :
    `conda create --name java-jdk java-jdk=8.0.112 -c conda-forge -c bioconda`

For
[`fanc`](https://vaquerizaslab.github.io/fanc/getting_started.html#installation),
please copy this into a text file named `fanc.yml` :

    name: fanc
    channels:
      - conda-forge
    dependencies:
      - python=3.10.6
      - hdf5=1.12.2
      - pip:
        - fanc==0.9.25

And then : `conda env create -f fanc.yml`

### 3D conformation analysis with Hi-C data

#### Contacts vs distance

#### Genomic compartment (A/B)

#### Saddle-plots

#### Topologically Associating Domains (TAD)

#### Loop calling

#### Aggregate analyses (APA)
