## Detecting structural variation with cutesv

Navigate back to /exam3/analyses and make a new directory
```
cd ../
mkdir cutesv
cd cutesv
```


`nano cutie.sh`


```

#!/bin/bash
#SBATCH --job-name cutesv
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=12:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=rsalani@vols.utk.edu

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate svs

# Run cutesv on two sequence sets
for BAM in /lustre/isaac24/proj/UTK0505/rsalani/exam3/analyses/minimap2/*bam
do
 # The */ matches any text ending with a forward slash.
  SAMPLE="${BAM##*/}"
  # second, remove .bam from the file name
  SAMPLE="${SAMPLE%.bam}"

  # We need a working directory, separate for each sample, for cutesv
  mkdir -p ${SAMPLE}_workdir

  cuteSV \
  $BAM \
  /lustre/isaac24/proj/UTK0505/rsalani/exam3/raw_data/test3_option1/genome_assembly/AppSpring_1.0.0_Hap1.Chr.fasta \
  $SAMPLE.vcf \
  ${SAMPLE}_workdir \
  --max_cluster_bias_INS 1000 \
  --diff_ratio_merging_INS 0.9 \
  --max_cluster_bias_DEL 1000 \
  --diff_ratio_merging_DEL 0.5 \
  --genotype \
  --threads 8

done

```

After this runs, we need to generate stats on the VCF

>Thats gonna require survivor, which i don’t have in my svs conda environment; 
>It's also a command line command, so we are gonna activate the conda (which had previously only been activated in scripts)
```
Conda activate svs
conda install -c bioconda survivor


SURVIVOR stats CherBrave3.vcf -1 -1 -1 CherBrave3.vcf.stats.txt
```
VCF stats path: ` /lustre/isaac24/proj/UTK0505/rsalani/exam3/analyses/cutesv/CherBrave3.vcf.stats.txt `

## VCF stats:

Whole-genome VCF statistics
Size range | Deletions | Duplications | Inversions | Insertions | Translocations | Unknown
-- | -- | -- | -- | -- | -- | --
0–50 bp | 14,986 | 0 | 0 | 12,933 | 2,828 | 0
50–100 bp | 9,232 | 0 | 0 | 8,181 | 0 | 0
100–1,000 bp | 9,570 | 8 | 103 | 8,405 | 0 | 0
1,000–10,000 bp | 5,589 | 79 | 97 | 3,731 | 0 | 0
10,000+ bp | 1,779 | 87 | 134 | 144 | 0 | 0
Total | 41,156 | 174 | 334 | 33,394 | 2,828 | 0
Total SVs |   |   |   |   |   | 77,886

