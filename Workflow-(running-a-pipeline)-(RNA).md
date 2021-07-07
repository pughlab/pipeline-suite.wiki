## Running a pipeline

1. Download the latest version of the pipeline
<pre><code>cd /cluster/home/username/git/
git clone https://github.com/pughlab/pipeline-suite/
</code></pre>

2. Run FASTQC to verify fastq quality
<pre><code>module load perl

perl ~/git/pipeline-suite/collect_fastqc_metrics.pl \
-d /path/to/fastq_config.yaml \
-t /path/to/fastqc_tool_config.yaml \
-c slurm \
--rna \
{optional: --dry-run }
</code></pre>

Be sure to run FASTQC to verify fastq quality prior to running downstream pipelines. In particular, ensure read length is consistent, GC content is similar (typically between 40-60%) and files are unique (no duplicated md5sums). Check here for example [output](https://github.com/pughlab/pipeline-suite/wiki/FASTQC-output).