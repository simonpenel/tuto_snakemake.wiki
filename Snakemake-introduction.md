# Install Snakemake

We will install Snakemake with _uv_ since it allows more flexibility, and it does not require to have  root permissions.

For more information on _uv_ and it installation see https://uv-introduction-da5541.pages.in2p3.fr/

```
mkdir mon_projet
cd  mon projet
uv init
uv add snakemake
```


`uv run snakemake -v`

# Project
 
Snakemake workflows are defined in terms of rules that define how to create output files from input files. Dependencies between the rules are determined automatically, creating a DAG (directed acyclic graph) of jobs.

In this project, we would like to search for proteins containing some domains in several organisms and get a summary of the results.
We will use hmm tools to search for domains.to

First of all we will create a Snakemake workflow to build the hmm profiles

## _hmm build_ workflow

In this workflow, we will use _hmmer_ tools ([http://hmmer.org/](http://hmmer.org/)).


If the _hmmer_ tools are not yet installed, you may install it with _guix_ which does not require to have root permissions.
```
guix install hmmer
```
This should give you the following message

```

conseil : Pensez à paramétrer les variables d'environnement nécessaires en lançant :`

     `GUIX_PROFILE="/home/penel/.guix-profile"`
     `. "$GUIX_PROFILE/etc/profile"`

```

Now try the following to check installation:

`hmmsearch -h`






