## Comparing Chromosome 9 results with whole-genome results

### BAM stats comparison

Stat | Chr. 9 | Whole Genome
-- | -- | --
Raw total sequences | 2,172,689 | 2,172,689
Filtered sequences | 0 | 0
Sequences | 2,172,689 | 2,172,689
__Reads mapped__ | 1,947,086 | 2,170,659
__Reads unmapped__ | 225,603 | 2,030
__Reads MQ0__ | 10,973 | 2,101
Non-primary alignments | 6,204,293 | 1,255,712
Supplementary alignments | 4,331,364 | 734,111
Total length | 32,298,442,753 | 32,298,442,753
Bases mapped | 29,656,007,719 | 32,277,981,506
__Bases mapped (CIGAR)__ | 17,978,443,922 | 32,050,847,037
__Mismatches__ | 2,221,073,767 | 1,577,390,090
__Error rate__ | 12.35% | 4.92%
Average length | 14,866 bp | 14,866 bp
Maximum length | 52,767 bp | 52,767 bp
Average quality | 80.7 | 80.7

>stats with notable differences are bolded


### VCF stats comparison

__Chr. 9 versus Whole Genome__
Statistic | Chr. 9 | Whole Genome
-- | -- | --
Deletions | 15,608 | 41,156
Duplications | 529 | 174
Inversions | 204 | 334
Insertions | 13,754 | 33,394
Translocations | 0 | 2,828
Total structural variants | 30,095 | 77,886



__Chr. 9 Stats by fragment size__

Size range | Deletions | Duplications | Inversions | Insertions | Translocations 
-- | -- | -- | -- | -- | -- 
0–50 bp | 3,892 | 0 | 3 | 3,836 | 0 
50–100 bp | 3,110 | 0 | 4 | 3,030 | 0 | 
100–1,000 bp | 5,529 | 104 | 57 | 4,115 | 0 
1,000–10,000 bp | 2,411 | 338 | 73 | 2,712 | 0 
10,000+ bp | 666 | 87 | 67 | 61 | 0 | 0
Total | 15,608 | 529 | 204 | 13,754 | 0 


__Whole-genome stats by fragment size__
Size range | Deletions | Duplications | Inversions | Insertions | Translocations
-- | -- | -- | -- | -- | -- 
0–50 bp | 14,986 | 0 | 0 | 12,933 | 2,828
50–100 bp | 9,232 | 0 | 0 | 8,181 | 0 
100–1,000 bp | 9,570 | 8 | 103 | 8,405 | 0 
1,000–10,000 bp | 5,589 | 79 | 97 | 3,731 | 0 
10,000+ bp | 1,779 | 87 | 134 | 144 | 0 
Total | 41,156 | 174 | 334 | 33,394 | 2,828 



## Reflection

> Compare your minimap2 mapping stats from the lab (chromosome 9 only) against the whole-genome run. Which stats are red flags now that you have something to compare them to? Cite the actual numbers.

Comparing the minimap2 statistics of the chromosome 9 lab to the whole genome makes the chromosome 9 mapping seem significantly less reliable. My biggest concern when comparing the chromosome 9 run to the whole genome run is the error rate. The error rate for the whole genome is 4.92%, while for chr. 9 it is 12.35%. 
Another red flag is the number of non-primary and supplementary alignments. Chromosome 9 had 6,204,293 non-primary alignments and 4,331,364 supplementary alignments, while the whole genome has 1,255,712 and 734,111 of the same, respectively. This shows that the chromosome 9 mapping had many, many more reads that may have unresolved alternate genomic locations or repetitions that made it difficult to map reads. Chromosome 9 also had many more reads with mapping quality zero (MQ0) (10,973 versus 2,101 for the whole genome), showing more unresolved reads. 
The much higher CIGAR mapping value for the whole genome (32,050,847,037) than for chromosome 9 (17,978,443,922) also shows an issue in read alignment.


> How many SV calls on chromosome 9 did we get in lab, and how many do you get on chromosome 9 when you map to the whole genome? Break the comparison down by SV type. How do you interpret the change?

The SV calls for chromosome 9 mapped independently versus when chromosome 9 mapped along with the whole genome are shown below: 

__Chr. 9 alone versus Chr. 9 on Whole Genome__
Statistic | Chr. 9 | Whole Genome Chr. 9
-- | -- | --
Deletions | 15,608 | 3,349
Duplications | 529 | 13
Inversions | 204 | 19
Insertions | 13,754 | 2,573
Translocations | 0 | 84
Total structural variants | 30,095 | 6,038

Each of these statistics show the importance of having a complete view of the data when mapping genomes for structural variation. Very significant decreases in deletions, duplications, and inversions suggest that many of the initial calls were due to ambiguous read alignments and incorrect mapping due to insufficient reference content. The increase in translocations is expected because translocations are, by definition, between chromosomes. These can not be found when only mapping a single chromosome.


> This result is surprising. We normally map long reads to a complete reference, but can you think of a situation where you would only have a partial reference? Would this level of mismapping lead you to an incorrect conclusion in that situation? There is no single right answer — give a well-reasoned perspective.

You may only have a partial reference when working with limited DNA, like in the field of paleogenomics. Alternatively, procedures like RNA-seq experiments may only use a partial reference that targets the genes of interest. This level of mismapping could easily lead to incorrect conclusions depending on the objective of the research. Gene expression levels could be misestimated because of reads from similar genes or transcripts mapped to the wrong location. 
