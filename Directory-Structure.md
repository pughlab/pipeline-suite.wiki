On completion, certain steps will collate and format the tool output from all patients.

### DNA
```
PROJECT
├── BWA
│   ├── logs
│   ├── SAMPLE1
│   │   ├── SMP-001-N
│   │   └── SMP-001-T
│   └── SMP-002
│       ├── SMP-002-N
│       ├── SMP-002-T1
│       └── SMP-002-T2
└── output_file.tsv
```

- bwa.pl
  - will output merged (duplicate-marked), sorted, bwa-aligned BAMs and
  - bwa_bam_config.yaml for use with gatk.pl
- gatk.pl
  - will output indel-realigned, base-quality score recalibrated BAMs and
  - gatk_bam_config.yaml for use with downstream scripts
- contest.pl
  - will use collect_contest_output.R to collect contamination estimates from all processed samples
  - output includes: DATE_projectname_ContEst_output.tsv (combined META and READGROUP estimates)
- get_sequencing_metrics.pl
  - will use collect_sequencing_metrics.R to collect contamination estimates and summarize sequencing artefacts from all processed samples
  - output includes: DATE_projectname_ContaminationEstimates.tsv and DATE_projectname_SequenceArtefacts.tsv
- get_coverage.pl
  - will use collect_coverage_output.R to collect depth of coverage metrics from all processed samples
  - output includes:
    - DATE_projectname_Coverage_summary.tsv (summary metrics including mean, median, % above 15)
    - DATE_projectname_Coverage_statistics.tsv (N bases with X read depth [from 0 to 500])
  - will use count_callable_bases.R to collect total callable base details:
    - DATE_projectname_total_bases_covered.tsv
    - DATE_projectname_CallableBases.RData
- haplotype_caller.pl
  - will output .g.vcf files for each sample
- genotype_gvcfs.pl
  - will output multi-sample, variant score quality recalibrated vcf
  - will run filter_germline_genotypes.pl to extract probable germline variants for each patient
  - will use collect_germline_genotypes.R to collect genotypes from all processed samples
  - output includes:
    - DATE_projectname_germline_genotypes.tsv (position x sample matrix)
    - DATE_projectname_germline_correlation.tsv (sample x sample matrix)
- annotate_germline.pl, mutect.pl, mutect2.pl, varscan.pl, vardict.pl, varscan.pl, somaticsniper.pl and strelka.pl
  - will use collect_snv_output.R to collect SNV/INDEL calls from all processed samples
  - output includes:
    - DATE_projectname_mutations_for_cbioportal.tsv (SNV and INDEL calls in format required by cBioportal)
- run_sequenza_with_optimal_gamma.pl
  - will use collect_sequenza_output.R to collect optimized CNV calls from all processed samples
  - output includes:
    - DATE_projectname_Sequenza_ploidy_purity.tsv (*best* purity and ploidy estimates)
    - DATE_projectname_Sequenza_cna_gene_matrix.tsv (thresholded CN status; gene x patient matrix; a gene is considered to have a CNA if >20 bases overlap with a discovered segment)
    - DATE_projectname_Sequenza_ratio_gene_matrix.tsv (log2(depth.ratio); gene x patient matrix; a gene is considered to have a CNA if >20 bases overlap with a discovered segment)
    - DATE_projectname_segments_for_gistic.tsv and DATE_projectname_markerss_for_gistic.tsv (log2(depth.ratio) for input to GISTIC2.0)
    - DATE_projectname_segments_for_cbioportal.tsv (log2(depth.ratio) formatted for cbioportal)
- mavis.pl
  - will use collect_mavis_output.R to collect SV calls from all samples
  - output includes:
    - DATE_projectname_mavis_output.tsv (concatenated output across samples)
    - DATE_projectname_svs_for_cbioportal.tsv (SVs in format required by cBioportal)
- msi_sensor.pl
  - will use collect_msi_estimates.R to collect MSI output from all samples: DATE_projectname_msi_estimates.tsv 
