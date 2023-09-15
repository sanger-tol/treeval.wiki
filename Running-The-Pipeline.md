# What should you have by now

By now, you should have:

* A YAML containing your assembly information and TreeVal parameters.

* Directories for Alignment (required) and Synteny (optional) directories.

# Set up of the pipeline

There are two ways to download the pipeline, both of which download the treeval version 1.0.0 pipeline:

## Download Via Nextflow

This should be a simple command which looks like this:

```bash
nextflow pull sanger-tol/treeval -r 1.0.0
```

## Git Clone

The standard method would be to clone the repo from GitHub into your local storage via:

```bash
git clone --branch 1.0.0 https://github.com/sanger-tol/treeval.git
```

## Decide on your INSTITUTIONAL and/or PROFILE CONFIG

These are very important, without them the pipeline will assume that you have all the tools we need installed on your system and will just run everything when and where it can.

At Sanger, we use `-profile sanger,singularity`. 

The singularity flag, tells the pipeline to use a containerization engine called Singularity. Although, you can use Docker or Conda (However, conda is not supported by TreeVal due to the complicated nature of a couple of our modules). More information can be found [Other containerization engines](https://www.nextflow.io/docs/latest/container.html?highlight=docker).

The sanger profile noted above is our institutional config, this tells TreeVal how to best utilize the Ssanger high-performance cluster system (LSF). There are a number of configs found on: [nf-core/configs](https://github.com/nf-core/configs/tree/master/conf) and more information found here: [Why and How to make your own institutional config](https://nf-co.re/docs/usage/tutorials/step_by_step_institutional_profile).

## Finally, execute TreeVal

Finally, the pipeline can be run with:

```bash
nextflow run sanger-tol/treeval -r 1.0.0 \
 -profile { INSTITUTIONAL and/or PROFILE CONFIG } \
--input { YOUR INPUT YAML } \
--outdir { CHOSEN OUTPUT FOLDER } \
-entry { RAPID | FULL }
```

## An Example, for you

You can download some test data with, this is a truncated data set for a fungal species:

```bash
curl https://dp24.cog.sanger.ac.uk/TreeValTinyData.tar.gz | tar xzf -
```

The pipeline can then be run with:

```bash
nextflow run sanger-tol/treeval -r 1.0.0 -profile singularity --input assets/github_testing/TreeValTinyTest-Local.yaml --outdir TinyTest -entry RAPID'
```

You should get something like this:

```bash
N E X T F L O W  ~  version 23.04.1
Launching `main.nf` [drunk_joliot] DSL2 - revision: 4c4910edd5


------------------------------------------------------
  sanger-tol/treeval v1.0.0
------------------------------------------------------
Core Nextflow options
  runName                   : drunk_joliot
  containerEngine           : singularity
  launchDir                 : /treeval
  workDir                   : /treeval/work
  projectDir                : /treeval
  userName                  : { YOUR USER NAME }
  profile                   : singularity,sanger
  configFiles               : /treeval/nextflow.config

Input/output options
  input                     : assets/github_testing/TreeValTinyTest-Local.yaml
  outdir                    : TinyTest
  trace_timestamp           : 2023-09-15_12-43-53

Max job request options
  max_cpus                  : 256
  max_memory                : 683 GB
  max_time                  : 24d 20h 31m 24s

Generic options
  tracedir                  : TinyTest/pipeline_info

!! Only displaying parameters that differ from the pipeline defaults !!
------------------------------------------------------
If you use sanger-tol/treeval for your analysis please cite:

* The nf-core framework
  https://doi.org/10.1038/s41587-020-0439-x

* Software dependencies
  https://github.com/sanger-tol/treeval/blob/master/CITATIONS.md
------------------------------------------------------
executor >  lsf (3)
[69/08eb7e] process > RAPID:SANGERTOL_TREEVAL_RAPID:TREEVAL_RAPID:GENERATE_GENOME:CUSTOM_GETCHROMSIZES (grTriPseu1_1)               [100%] 1 of 1 ✔
[a5/1317f4] process > RAPID:SANGERTOL_TREEVAL_RAPID:TREEVAL_RAPID:GENERATE_GENOME:GNU_SORT (grTriPseu1_1)                           [100%] 1 of 1 ✔
[5a/eae6e1] process > RAPID:SANGERTOL_TREEVAL_RAPID:TREEVAL_RAPID:GENERATE_GENOME:GET_LARGEST_SCAFF (grTriPseu1_1)                  [100%] 1 of 1 ✔
...
```

Viola

