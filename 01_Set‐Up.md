## Option 1 - Structural Variation
** Re-do the Cher Brave SV workflow from lab, but against the whole genome instead of chromosome 9 alone, and interpret what changes.**

To set-up, navigate to (pre-made) exam3 directory
```
 cd /lustre/isaac24/proj/UTK0505/rsalani/exam3
```

Make directories for raw data and analyses
```
mkdir raw_data
mkdir analyses
```

Copy materials from the folder Zane made for us and from the lab where we first ran fastplong. 
> we get to skip trimming with fastplong ☺
```
Cd raw_data
cp -r ../../../test3_option1/ .
cp ../../../module3/01_fastplong/CherBrave3.trimmed.fq.gz .
```