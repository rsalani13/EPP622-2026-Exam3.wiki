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

words
