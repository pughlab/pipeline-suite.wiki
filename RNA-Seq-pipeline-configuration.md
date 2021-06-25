
### RNA-Seq
NOTE: The RNA-Seq pipeline is currently only configured for use with GRCh38 reference. It will, in theory, run on GRCh37, however you must set up the reference files as needed and update the config file as necessary!

- rna_pipeline_config.yaml
  - star requires:
    - path to STAR reference directory

  - fusioncatcher requires:
    - path to Fusioncatcher reference directory

  - rsem requires:
    - path/stem to RSEM reference directory
    - strandedness type (probably reverse, other options: forward or none)

  - star_fusion requires:
    - path/stem to STAR-Fusion reference directory
    - path to tool (because it isn't currently installed as a module)
    - optional step: FusionInspect (either inspect, validate; if not wanted, leave blank)
  
  - gatk requires:
    - path to reference genome (requires .fa, .dict and .fai files)
    - path to dbSNP file (if undefined, a default will be used)

  - haplotype_caller requires:
    - path to reference genome (requires .fa, .dict and .fai files)
    - path to vcf2maf.pl
    - path to VEP (tool/version, cache data)
    - path to ExAC data (for filtering/annotating with population allele frequencies)
