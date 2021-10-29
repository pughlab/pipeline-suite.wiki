### DNA-Seq

- BWA
  - bwa_version: 0.7.15
  - aligner: bwamem
  - reference: /cluster/projects/pughlab/references/bwa_index/hg38/genome.fa
  - steps:
    - bwa (memory and maximum run time for slurm, for tumour and normal separately)
    - sort (memory and maximum run time for slurm, for tumour and normal separately)
    - index (memory and maximum run time for slurm, for tumour and normal separately)
    - merge (java mem for picard and memory and maximum run time for slurm, for tumour and normal separately)
      - mark_dup: Y (or N)

- GATK
  - gatk_version: 3.8 (currently not yet developed for GATK v4+)
  - reference: /cluster/tools/data/genomes/human/hg38/iGenomes/Sequence/WholeGenomeFasta/genome.fa (requires .fa, .dict and .fai files)
  - dbsnp: /cluster/projects/pughlab/references/dbSNP/GRCh38/b151/dbSNP_GRCh38p7_b151_common_chr.vcf.gz
  - cosmic: /cluster/projects/pughlab/references/COSMIC/GRCh38/v91/CosmicVariants_full_sorted_chr.vcf.gz
  - hapmap: /cluster/projects/pughlab/references/hapmap/hg38_population_stratified_af_hapmap_3.3.vcf.gz
  - steps:
    - target_creator (java mem for picard and memory and maximum run time for slurm)
    - realign (java mem for picard and memory and maximum run time for slurm)
    - bqsr (java mem for picard and memory and maximum run time for slurm)
    - recalibrate (java mem for picard and memory and maximum run time for slurm)

- BAMQC
  - gatk_version: 3.8
  - steps:
    - qc (java mem for GATK and memory and maximum run time for slurm)
    - contest (java mem for GATK and memory and maximum run time for slurm)
      - threshold: '3.0' (contamination threshold cut-off)
    - coverage (java mem for GATK and memory and maximum run time for slurm)
    - callable_bases (memory and maximum run time for slurm)
      - min_depth (minimum depth threshold for tumour and normal separately)

- HaplotypeCaller
  - reference: /cluster/tools/data/genomes/human/hg38/iGenomes/Sequence/WholeGenomeFasta/genome.fa (requires .fa, .dict and .fai files)
  - gatk_version: 3.8 (currently not yet developed for GATK v4+)
  - cpsr_version: 0.6.1
  - pcgr_version: 0.9.1
  - steps:
    - haplotype_call (java mem for GATK and memory and maximum run time for slurm)
    - combine_gvcfs (java mem for GATK and memory and maximum run time for slurm)
    - genotype_gvcfs (java mem for GATK and memory and maximum run time for slurm)
    - vqsr (java mem for GATK and memory and maximum run time for slurm)
    - apply_vqsr (java mem for GATK and memory and maximum run time for slurm)
    - filter_recalibrated (memory and maximum run time for slurm)
    - cpsr (memory and maximum run time for slurm)
      - known_positions: /cluster/projects/pughlab/references/CPSR/PCA_pathVar_integrated_filtered_adjusted_WITH_FANCI_hg38.tsv

- MuTect
  - mutect_version: 1.1.5
  - pon: /cluster/projects/pughlab/references/panel_of_normals/hg38/MuTect/v1.1.5/mutect_v1.1.5_hg38_panel_of_normals_20210330.vcf
  - steps:
    - mutect (java mem for GATK and memory and maximum run time for slurm)
    - filter (memory and maximum run time for slurm)
    - create_pon (minN for recurrence threshold; java mem for GATK and memory and maximum run time for slurm)

- MuTect2
  - gatk_version: 3.8 (currently not yet developed for GATK v4+)
  - pon: /cluster/projects/pughlab/references/panel_of_normals/hg38/Mutect2/v3.8/mutect2_v3.8_hg38_panel_of_normals_20210330.vcf
  - chromosomes (optional list of chromosomes to run over)
  - steps:
    - mutect (java mem for GATK and memory and maximum run time for slurm)
    - merge (memory and maximum run time for slurm)
    - filter (memory and maximum run time for slurm)
    - create_pon (minN for recurrence threshold; java mem for GATK and memory and maximum run time for slurm)

- Strelka and Manta
  - strelka_version: 2.9.10
  - manta_version: 1.6.0
  - gatk_version: 3.8 (currently not yet developed for GATK v4+)
  - pon: /cluster/projects/pughlab/references/panel_of_normals/hg38/Strelka/v2.9.10/strelka_v2.9.10_hg38_panel_of_normals_20210330.vcf
  - steps:
    - manta (memory and maximum run time for slurm)
    - strelka (memory and maximum run time for slurm)
    - filter (memory and maximum run time for slurm)
    - create_pon (minN for recurrence threshold; java mem for GATK and memory and maximum run time for slurm)

- VarScan and Sequenza
  - varscan_version: 2.4.2
  - gatk_version: 3.8 (currently not yet developed for GATK v4+)
  - pon: /cluster/projects/pughlab/references/panel_of_normals/hg38/Strelka/v2.9.10/strelka_v2.9.10_hg38_panel_of_normals_20210330.vcf
  - chromosomes (optional list of chromosomes to run over)
  - steps:
    - varscan (java mem for varscan and memory and maximum run time for slurm)
    - sequenza (memory and maximum run time for slurm)
      - cancer_type_prior: all
      - ploidy_priors: /cluster/projects/pughlab/src/sequenza_wrapper/PANCAN_ASCAT_ploidy_prob.Rdata
    - filter (memory and maximum run time for slurm)
    - create_pon (minN for recurrence threshold; java mem for GATK and memory and maximum run time for slurm)

- SomaticSniper
  - somaticsniper_version: bam-somaticsniper/1.0.5.0
  - pon: /cluster/projects/pughlab/references/panel_of_normals/hg38/1000g_pon.hg38.vcf.gz
  - steps:
    - somaticsniper (memory and maximum run time for slurm)
    - pileup (memory and maximum run time for slurm)
    - readcount (memory and maximum run time for slurm)
    - filter (memory and maximum run time for slurm)

- VarDict
  - vardict_version: 1.7.0
  - gatk_version: 3.8 (currently not yet developed for GATK v4+)
  - pon: /cluster/projects/pughlab/references/panel_of_normals/hg38/VarDict/v1.7.0/vardict_v1.7.0_hg38_panel_of_normals_20210330.vcf 
  - intervals (optional list of intervals for WGS)
  - steps:
    - vardict (memory and maximum run time for slurm)
    - test_somatic (memory and maximum run time for slurm)
    - filter (memory and maximum run time for slurm)
    - create_pon (minN for recurrence threshold; java mem for GATK and memory and maximum run time for slurm)

- Pindel
  - pindel_version: 0.2.5b8
  - chromosomes (optional list of chromosomes to run over)
  - steps:
    - pindel (memory and maximum run time for slurm)
    - convert (memory and maximum run time for slurm)

- VCF2MAF
  - vcf2maf_path: /cluster/projects/pughlab/bin/vcf2maf-1.6.17/vcf2maf.pl
  - vep_path: /cluster/tools/software/centos7/vep/98
  - vep_data: /cluster/projects/pughlab/references/VEP_cache/98
  - filter_vcf: /cluster/projects/pughlab/references/VEP_cache/ExAC_nonTCGA.r1.sites.hg19ToHg38.vep.vcf.gz 
  - mem: 16G
  - time: '12:00:00'

- GATK:SCNV
  - gatk_cnv_version: 4.1.8.1
  - gnomad: /cluster/projects/pughlab/references/ExAC/af-only-gnomad.hg38.vcf.gz 
  - chromosomes (optional list of chromosomes to run over)
  - steps:
    - readcounts (memory and maximum run time for slurm)
    - create_pon (java mem for GATK and memory and maximum run time for slurm)
    - denoise (java mem for GATK and memory and maximum run time for slurm)
    - allele_counts (java mem for GATK and memory and maximum run time for slurm)
    - model (java mem for GATK and memory and maximum run time for slurm)

- DELLY
  - delly_version: 0.8.1
  - gnomad: /cluster/projects/pughlab/references/ExAC/af-only-gnomad.hg38.vcf.gz 
  - chromosomes (optional list of chromosomes to run over)
  - steps:
    - call (memory and maximum run time for slurm)
    - genotype (memory and maximum run time for slurm)
    - merge (memory and maximum run time for slurm)
    - filter (memory and maximum run time for slurm)

- NovoBreak
  - novobreak_version: 1.1
  - chromosomes (optional list of chromosomes to run over)
  - steps:
    - novobreak (memory and maximum run time for slurm)
    - ssake (memory and maximum run time for slurm)
    - process (memory and maximum run time for slurm)
    - merge (memory and maximum run time for slurm)

- SViCT
  - svict_version: 1.0.1
  - steps:
    - svict (memory and maximum run time for slurm)

- panelCN.mops
  - panelcnmops_version: 1.14.0
  - steps:
    - cn_mops (memory and maximum run time for slurm)
    - run_cohort (Y/N; should samples be processed as full cohort (in addition to running separately))

- ichorCNA
  - ichor_cna_version: 0.3.2
  - chromosomes (optional list of chromosomes to run over)
  - steps:
    - readcounter (memory and maximum run time for slurm)
    - ichor_cna (memory and maximum run time for slurm)

- MAVIS
  - mavis_version: 2.2.5
  - mavis_annotations: /cluster/projects/pughlab/references/MAVIS_ref/ensembl79_hg38_annotations.json
  - mavis_masking: /cluster/projects/pughlab/references/MAVIS_ref/GRCh38_masking.tab
  - mavis_dgv_anno: /cluster/projects/pughlab/references/MAVIS_ref/dgv_hg38_variants.tab
  - mavis_cytoband: /cluster/projects/pughlab/references/MAVIS_ref/cytoBand.txt
  - mavis_draw_fusions_only: false
  - mavis_aligner: 'bwa mem'