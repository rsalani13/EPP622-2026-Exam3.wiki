## Run minimap2, get BAM files, run samtools 

```
cd ../analyses
mkdir minimap2
cd minimap2
```
Use CherBrave3.trimmed.fq.gz as the input for minimap2 and map it against AppSpring_1.0.0_Hap1.Chr.fasta


`nano minimap.sh`
```
#!/bin/bash
#SBATCH --job-name minimap2
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=08:00:00
#SBATCH --mem=60G
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=rsalani@vols.utk.edu

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate svs

# Run minimap2 on CherBrave3 trimmed
for FASTQ in /lustre/isaac24/proj/UTK0505/rsalani/exam3/raw_data/CherBrave3.trimmed.fq.gz
do

  # The */ matches any text ending with a forward slash.
  SAMPLE="${FASTQ##*/}"
  # second, remove trimmed.fq.gz from the file name
  SAMPLE="${SAMPLE%.trimmed.fq.gz}"

  # minimap2 memory is based on index size; samtools is memory per thread

  minimap2 \
  -a -x map-hifi \
  -t 7 \
  /lustre/isaac24/proj/UTK0505/rsalani/exam3/raw_data/test3_option1/genome_assembly/AppSpring_1.0.0_Hap1.Chr.fasta \
  $FASTQ \
  | samtools sort -@ 7 -m 6G -O BAM \
  -o $SAMPLE.bam

  samtools index $SAMPLE.bam
  samtools stats $SAMPLE.bam > $SAMPLE.stats.txt
  samtools coverage $SAMPLE.bam > $SAMPLE.coverage.txt
done

```


BAM stats path: ` /lustre/isaac24/proj/UTK0505/rsalani/exam3/analyses/minimap2/CherBrave3.stats.txt `

## Bam Stats

Whole Genome BAM statistics

Statistic | Value
-- | --
Raw total sequences | 2,172,689
Filtered sequences | 0
Sequences | 2,172,689
Reads mapped | 2,170,659
Reads unmapped | 2,030
Reads MQ0 (mapping quality 0) | 2,101
Non-primary alignments | 1,255,712
Supplementary alignments | 734,111
Total length | 32,298,442,753 bp
Bases mapped | 32,277,981,506 bp
Bases mapped (CIGAR) | 32,050,847,037 bp
Mismatches | 1,577,390,090
Error rate | 4.92%
Average length | 14,866 bp
Maximum length | 52,767 bp
Average quality | 80.7

<details>

<summary>Whole-genome BAM statistics – Additional metrics</Summary>

Statistic | Value
-- | --
Is sorted | 1 (Yes)
1st fragments | 2,172,689
Last fragments | 0
Reads mapped and paired | 0
Reads properly paired | 0
Reads paired | 0
Reads duplicated | 0
Reads QC failed | 0
Total first fragment length | 32,298,442,753 bp
Total last fragment length | 0 bp
Bases trimmed | 0
Bases duplicated | 0
Average first fragment length | 14,866 bp
Average last fragment length | 0 bp
Maximum first fragment length | 52,767 bp
Maximum last fragment length | 0 bp
Insert size average | 0
Insert size standard deviation | 0
Inward oriented pairs | 0
Outward oriented pairs | 0
Pairs with other orientation | 0
Pairs on different chromosomes | 0
Percentage of properly paired reads | 0.0%

</details>