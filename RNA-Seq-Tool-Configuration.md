### RNA-Seq
NOTE: The RNA-Seq pipeline is currently only configured for use with GRCh38 reference. It will, in theory, run on GRCh37, however you must set up the reference files as needed and update the config file as necessary!

- STAR
  - star_reference_dir: /cluster/projects/pughlab/references/STAR/STAR_2.7.2b_GRCh38_gencode_v31/
  - star_version: 2.7.2b
  - rna_seqc_version: 1.1.8
  - steps:
    - star (memory and maximum run time for slurm)
    - markdup (optional - typically required prior to RNASeQC and GATK; java mem for picard and memory and maximum run time for slurm)
    - rna_seqc (java mem for picard and memory and maximum run time for slurm)
    - combine_results (memory and maximum run time for slurm)

- Fusioncatcher
  - fusioncatcher_reference_dir: /cluster/tools/software/centos7/fusioncatcher/1.20/fusioncatcher/data/current/
  - fusioncatcher_version: 1.20
  - steps:
    - fusioncatcher (java mem for picard and memory and maximum run time for slurm)
    - combine_results (memory and maximum run time for slurm)

- RSEM
  - rsem_reference: /cluster/projects/pughlab/references/RSEM/GRCh38/v31/grch38.v31
  - strandedness type (probably reverse, other options: forward or none)
  - steps:
    - rsem (memory and maximum run time for slurm)
    - combine_results (memory and maximum run time for slurm)

- STAR-Fusion
  - star_fusion_reference_dir: /cluster/projects/pughlab/references/STAR-Fusion/GRCh38_gencode_v31_CTAT_lib_Oct012019/ctat_genome_lib_build_dir/
  - star_fusion_version: 1.8.1
  - star_fusion_path: /cluster/projects/pughlab/bin/STAR-Fusion-1.8.1/STAR-Fusion (because it isn't currently installed as a module)
  - steps:
    - star_fusion (memory and maximum run time for slurm)
    - combine_results (memory and maximum run time for slurm)
    - optional step: FusionInspect (either inspect, validate; if not wanted, leave blank)
  
- GATK
  - gatk_version: 3.8 (currently not yet developed for GATK v4+)
  - reference: /cluster/tools/data/genomes/human/hg38/iGenomes/Sequence/WholeGenomeFasta/genome.fa (requires .fa, .dict and .fai files)
  - steps:
    - split_cigar (java mem for picard and memory and maximum run time for slurm)
    - target_creator (java mem for picard and memory and maximum run time for slurm)
    - realign (java mem for picard and memory and maximum run time for slurm)
    - bqsr (java mem for picard and memory and maximum run time for slurm)
    - recalibrate (java mem for picard and memory and maximum run time for slurm)

- HaplotypeCaller
  - reference: /cluster/tools/data/genomes/human/hg38/iGenomes/Sequence/WholeGenomeFasta/genome.fa (requires .fa, .dict and .fai files)
  - steps:
    - haplotype_call (java mem for picard and memory and maximum run time for slurm)
    - filter_raw (java mem for picard and memory and maximum run time for slurm)
    - annotate (memory and maximum run time for slurm)
      - path to vcf2maf.pl
      - path to VEP (tool/version, cache data)
      - path to ExAC data (for filtering/annotating with population allele frequencies)
    - combine_results (memory and maximum run time for slurm)