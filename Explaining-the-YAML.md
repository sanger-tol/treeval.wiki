# What is the YAML?

YAML is "Yet Another Markdown Language", it is a human readable format that we use to tell TreeVal a number of things. This includes; assembly location, telomere motif, pacbio data files (in fasta.gz format) and HiC cram files. The full Yaml is detailed below.

# YAML contents

The following is an example YAML file we have used during production. This contains some annotations we beleive to be helpful, information on the alignment, synteny, pacbio and hic will be explained further HERE.

```bash
assembly:
  level: scaffold # For tracking, this is a legacy field for backwards compatibility at Sanger.
  sample_id: ilTolViri5 # The Name you want to give to your assembly.
  latin_name: "NOT CURRENTLY IN USE"
  classT: insects # This is important and a folder of this name must exist in the data_dir and synteny_genomes_path variables below.
  asmVersion: 1   # We often go through multiple versions of an assembly so we find it best to track this.
  gevalType: DTOL # This is for tracking the project associates with the assembly.
reference_file: /nfs/treeoflife-01/teams/tola/users/dp24/ASSEMBLY_DATA/ilTorViri5.fa
assem_reads:
  pacbio: /lustre/scratch124/tol/projects/darwin/data/insects/Tortrix_viridana/genomic_data/ilTorViri5/pacbio/fasta/
  hic: /lustre/scratch124/tol/projects/darwin/data/insects/Tortrix_viridana/genomic_data/ilTorViri5/hic-arima2/
  supplementary: path
alignment:
  data_dir: /lustre/scratch123/tol/resources/treeval/gene_alignment_data/
  common_name: "" # For future implementation (adding bee, wasp, ant etc)
  geneset: "HeliconiusMelpomene.ASM31383v2,DanausPlexippus.Dpv3,MelitaeaCinxia.ilMelCinx1"
self_comp:
  motif_len: 0
  mummer_chunk: 10 # Mummer chunking of 10 is great for most <3Gb Assemblies, larger than this may require an increase.
synteny:
  synteny_genome_path: /lustre/scratch123/tol/resources/treeval/synteny/
outdir: "" # This is currently not in use
intron:
  size: "50k" # This shouldn't need changing, this is an argument for miniprot.
telomere:
  teloseq: TTAGG # The telomere motif you expect in this organism.
busco:
  lineages_path: /lustre/scratch123/tol/resources/busco/v5
  lineage: lepidoptera_odb10
```