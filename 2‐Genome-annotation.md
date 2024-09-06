## Repeat library construction
```
threads=30
assembly="/path/to/assembly"
BuildDatabase -name Neltuma_pallida -engine ncbi $assembly
RepeatModeler -threads $threads -engine ncbi -database Neltuma_pallida 2>&1 \
| tee RepeatModeler.log

gt suffixerator -db $assembly -indexname $assembly -tis -suf -lcp -des -ssp -sds -dna
gt ltrharvest -index $assembly -minlenltr 100 -maxlenltr 7000 -mintsd 4 -maxtsd 6 -motif TGCA -motifmis 1 -similar 85 -vic 10 -seed 20 -seqids yes > ${assembly}.harvest.scn
perl /path/to/LTR_FINDER_parallel -seq $assembly -threads $threads -harvest_out -size 1000000 -time 300
cat ${assembly}.harvest.scn ${assembly}.finder.combine.scn > ${assembly}.rawLTR.scn
LTR_retriever -genome $assembly -inharvest ${assembly}.rawLTR.scn -threads $threads

cat consensi.fa.classified ${assembly}.LTRlib.fa > RepeatsTotal.fa
cat RepeatsTotal.fa | seqkit fx2tab | awk '{print "NelPal1_"$0}' \
| seqkit tab2fx > RepeatsTotal.prefix.fa
cat RepeatsTotal.prefix.fa \
| seqkit fx2tab \
| grep -v "Unknown" \
| seqkit tab2fx > RepeatsKnown.prefix.fa
cat RepeatsTotal.prefix.fa \
| seqkit fx2tab \
| grep "Unknown" \
| seqkit tab2fx > RepeatsUnknown.prefix.fa
```
|file                      |format  |type  |num_seqs    |sum_len  |min_len  |avg_len  |max_len|
|--------------------------|--------|------|------------|---------|---------|---------|-------|
|RepeatsTotal.prefix.fa    |FASTA   |DNA      |2,807  |4,878,273       |36  |1,737.9   |13,146|
|RepeatsKnown.prefix.fa    |FASTA   |DNA      |1,444  |3,768,436       |39  |2,609.7   |13,146|
|RepeatsUnknown.prefix.fa  |FASTA   |DNA      |1,363  |1,109,837       |36    |814.3   |11,442|

Five most abundant repeat types
|Number| Type|
|------|-----|
|  1363 |Unknown|
|    518 |LTR/unknown|
|    357 |LTR/Gypsy|
|    333 |LTR/Copia|
|     37 |DNA/CMC-EnSpm|

## Repeat masking
```
threads=30
output_dir="/path/to/output_dir"
assembly="/path/to/assembly"
known_library="/path/to/known_repeats"
unknown_library="/path/to/unknown_repeats"

mkdir -p ${output_dir}/01_simple_out ${output_dir}/02_viridiplantae_out ${output_dir}/03_known_out ${output_dir}/04_unknown_out ${output_dir}/05_full_out ${output_dir}/logs
RepeatMasker -pa 30 -a -e ncbi -dir ${output_dir}/01_simple_out -noint -xsmall $assembly 2>&1 \
| tee ${output_dir}/logs/01_simplemask.log
```
|Type          | Number of elments | Length occupied | Percentage of sequence|
|--------------|-------------------|-----------------|-----------------------|
|Simple repeats:|  167011      |7417610 bp|    1.84 %|
|Low complexity:|   40628      |2100656 bp|    0.52 %|
```
RepeatMasker -pa 30 -a -e ncbi -dir ${output_dir}/02_viridiplantae_out -nolow -species viridiplantae ${output_dir}/01_simple_out/${assembly%.fasta}.simple_mask.masked.fasta 2>&1 \
| tee ${output_dir}/logs/02_viridiplantaemask.log
```
|Type          | Number of elments | Length occupied | Percentage of sequence|
|--------------|-------------------|-----------------|-----------------------|
|Retroelements       | 53454    | 28879797 bp|    7.15 %|
|   SINEs:           |   254    |    24558 bp|    0.01 %|
|   Penelope:        |   388    |    25455 bp|    0.01 %|
|   LINEs:           |  6624    |  2873838 bp|    0.71 %|
|     RTE/Bov-B      |  1884    |  1114001 bp|    0.28 %|
|     L1/CIN4        |  4724    |  1759167 bp|    0.44 %|
|   LTR elements:    | 46576    | 25981401 bp|    6.43 %|
|     Ty1/Copia      | 16087    | 12455534 bp|    3.08 %|
|     Gypsy/DIRS1    | 29284    | 13085469 bp|    3.24 %|
|DNA transposons     | 31579    |  7102580 bp|    1.76 %|
|   hobo-Activator   |  5568    |  1075524 bp|    0.27 %|
|   Tc1-IS630-Pogo   |   679    |    50405 bp|    0.01 %|
|   MULE-MuDR        |  8595    |  1149465 bp|    0.28 %|
|   Tourist/Harbinger|  3201    |   835845 bp|    0.21 %|
|Rolling-circles     |  5017    |  1008258 bp|    0.25 %|
|Unclassified:       |   247    |    35860 bp|    0.01 %|
|Total interspersed repeats:|   | 36043692 bp|    8.92 %|
|Small RNA:          |   745    |   116254 bp|    0.03 %|
|Satellites:         |   414    |   128591 bp|    0.03 %|
```
RepeatMasker -pa 30 -a -e ncbi -dir ${output_dir}/03_known_out -nolow -lib $known_library ${output_dir}/02_viridiplantae_out/${assembly%.fasta}.viridiplantae_mask.masked.fasta 2>&1 \
| tee ${output_dir}/logs/03_knownmask.log
```
|Type          | Number of elments | Length occupied | Percentage of sequence|
|--------------|-------------------|-----------------|-----------------------|
|Retroelements      | 209649   | 106138982 bp|   26.28 %|
|   SINEs:          |   2444   |    308097 bp|    0.08 %|
|   LINEs:          |   7396   |   3469396 bp|    0.86 %|
|     L2/CR1/Rex    |    174   |     59649 bp|    0.01 %|
|     R2/R4/NeSL    |     52   |     42146 bp|    0.01 %|
|     RTE/Bov-B     |    927   |    136191 bp|    0.03 %|
|     L1/CIN4       |   6109   |   3191339 bp|    0.79 %|
|   LTR elements:   | 199809   | 102361489 bp|   25.34 %|
|     BEL/Pao       |    245   |    122700 bp|    0.03 %|
|     Ty1/Copia     |  58123   |  19284861 bp|    4.77 %|
|     Gypsy/DIRS1   |  56358   |  50452698 bp|   12.49 %|
|DNA transposons    |  39789   |  16208558 bp|    4.01 %|
|   hobo-Activator  |  12354   |   6231279 bp|    1.54 %|
|   Tc1-IS630-Pogo  |   1492   |    211776 bp|    0.05 %|
|   MULE-MuDR       |   7386   |   3268712 bp|    0.81 %|
|   Tourist/Harbinger|  4995   |   1267144 bp|    0.31 %|
|Rolling-circles     |  4286   |   1868879 bp|    0.46 %|
|Total interspersed repeats:|  | 122347540 bp|   30.29 %|
|Small RNA:          |  2389   |    273413 bp|    0.07 %|
|Simple repeats:     |     5   |       179 bp|    0.00 %|
```
RepeatMasker -pa 30 -a -e ncbi -dir ${output_dir}/04_unknown_out -nolow -lib $unknown_library ${output_dir}/03_known_out/${assembly%.fasta}.known_mask.masked.fasta 2>&1 \
| tee ${output_dir}/logs/04_unknownmask.log
```
|Type          | Number of elments | Length occupied | Percentage of sequence|
|--------------|-------------------|-----------------|-----------------------|
|Unclassified:|       234369     |46230614 bp|   11.45 %|
|Total interspersed repeats:|    |46230614 bp|   11.45 %|
```
cat ${output_dir}/01_simple_out/${assembly%.fasta}.simple_mask.cat.gz ${output_dir}/02_viridiplantae_out/${assembly%.fasta}.viridiplantae_mask.cat.gz ${output_dir}/03_known_out/${assembly%.fasta}.known_mask.cat.gz ${output_dir}/04_unknown_out/${assembly%.fasta}.unknown_mask.cat.gz > ${output_dir}/05_full_out/${assembly%.fasta}.full_mask.cat.gz

ProcessRepeats -a -species viridiplantae ${output_dir}/05_full_out/${assembly%.fasta}.full_mask.cat.gz 2>&1 \
| tee ${output_dir}/logs/05_fullmask.log
```
|Type          | Number of elments | Length occupied | Percentage of sequence|
|--------------|-------------------|-----------------|-----------------------|
|Retroelements      | 250781  |  128890664 bp|   31.91 %|
|   SINEs:          |   2703  |     330762 bp|    0.08 %|
|   Penelope:       |    135  |       7533 bp|    0.00 %|
|   LINEs:          |  13314  |    6005228 bp|    1.49 %|
|     L2/CR1/Rex    |    176  |      57712 bp|    0.01 %|
|     R1/LOA/Jockey |     56  |       6854 bp|    0.00 %|
|     R2/R4/NeSL    |     53  |      41219 bp|    0.01 %|
|     RTE/Bov-B     |   2776  |    1174091 bp|    0.29 %|
|     L1/CIN4       |  10165  |    4694227 bp|    1.16 %|
|   LTR elements:   | 234764  |  122554674 bp|   30.34 %|
|     BEL/Pao       |    249  |     121077 bp|    0.03 %|
|     Ty1/Copia     |  70773  |   30608989 bp|    7.58 %|
|     Gypsy/DIRS1   |  74683  |   60692743 bp|   15.03 %|
|DNA transposons    |  59580  |   21966440 bp|    5.44 %|
|   hobo-Activator  |  17060  |    6980161 bp|    1.73 %|
|   Tc1-IS630-Pogo  |   1759  |     237777 bp|    0.06 %|
|   MULE-MuDR       |  11712  |    4092183 bp|    1.01 %|
|   Tourist/Harbinger|  7531  |    1957286 bp|    0.48 %|
|Rolling-circles     |  6908  |    2666739 bp|    0.66 %|
|Unclassified:       |236044  |   44046675 bp|   10.90 %|
|Total interspersed repeats:| |  194911312 bp|   48.25 %|
|Small RNA:         |   3135  |     387624 bp|    0.10 %|
|Satellites:        |    367  |      37676 bp|    0.01 %|
|Simple repeats:    | 166634  |    6914633 bp|    1.71 %|
|Low complexity:    |  40565  |    1933635 bp|    0.48 %|

```
# Generate output file for all, simple and complex repeats
cat ${output_dir}/01_simple_out/${assembly%.fasta}.simple_mask.out <(cat ${output_dir}/02_viridiplantae_out/${assembly%.fasta}.viridiplantae_mask.out | tail -n +4) <(cat ${output_dir}/03_known_out/${assembly%.fasta}.known_mask.out | tail -n +4) <(cat ${output_dir}/04_unknown_out/${assembly%.fasta}.unknown_mask.out | tail -n +4) > ${output_dir}/05_full_out/${assembly%.fasta}.full_mask.out

cat ${output_dir}/01_simple_out/${assembly%.fasta}.simple_mask.out > ${output_dir}/05_full_out/${assembly%.fasta}.simple_mask.out

cat ${output_dir}/02_viridiplantae_out/${assembly%.fasta}.viridiplantae_mask.out <(cat ${output_dir}/03_known_out/${assembly%.fasta}.known_mask.out | tail -n +4) <(cat ${output_dir}/04_unknown_out/${assembly%.fasta}.unknown_mask.out | tail -n +4) > ${output_dir}/05_full_out/${assembly%.fasta}.complex_mask.out

# Generate GFF3 file of all, simple and complex repeats
assembly="/path/to/assembly"
./rmOutToGFF3custom -o ${output_dir}/05_full_out/${assembly%.fasta}.full_mask.out > ${output_dir}/05_full_out/${assembly%.fasta}.full_mask.gff3
./rmOutToGFF3custom -o ${output_dir}/05_full_out/${assembly%.fasta}.simple_mask.out > ${output_dir}/05_full_out/${assembly%.fasta}.simple_mask.gff3
./rmOutToGFF3custom -o ${output_dir}/05_full_out/${assembly%.fasta}.complex.mask.out > ${output_dir}/05_full_out/${assembly%.fasta}.complex_mask.gff3

# Soft mask simple repeats and hard mask complex repeats
bedtools maskfasta -soft -fi $assembly -bed ${output_dir}/05_full_out/${assembly%.fasta}.simple_mask.gff3 -fo ${output_dir}/05_full_out/${assembly%.fasta}.simple_mask.soft.fasta
bedtools maskfasta -fi ${output_dir}/05_full_out/${assembly%.fasta}.simple_mask.soft.fasta -bed ${output_dir}/05_full_out/${assembly%.fasta}.complex_mask.gff3 -fo ${output_dir}/05_full_out/${assembly%.fasta}.simple_mask.soft.complex_mask.hard.fasta
```

## Transcriptome assembly
```
library="/path/to/library"
lib_name="Lib1"
kit_name="SQK-PCB109"
fastq_name="cDNA_alltissues.fastq"

guppy_basecaller --recursive --input_path $library -save_path $lib_name --config dna_r9.4.1_450bps_sup.cfg --records_per_fastq 0 --trim_strategy dna --disable_trim_barcodes --barcode_kits $kit_name --device 'auto'

cat */*/pass/*.fastq > $fastq_name
```

```
threads=30
fastq_name="cDNA_alltissues.fastq"
porechop-runner.py -i $fastq_name -o ${fastq_name%.fastq}_porechop.fastq -t $threads
NanoFilt -q 9 -l 500 ${fastq_name%.fastq}_porechop_nanofilt_q9_l500.fastq
```

```
threads=30
assembly="/path/to/assembly"
fastq_name="cDNA_alltissues.fastq"
minimap_output="cDNA_alignment_ref.sam"
minimap2 -N 1 -a -x splice -g2000 -G5k -t 35 $assembly ${fastq_name%.fastq}_porechop_nanofilt_q9_l500.fastq > $minimap_output
# N -> Output secondary alignments. When using long read cDNA it can output unspliced pseudogenes.
#-x splic means orientation of transcript is unknown and does two rounds of alignment to infer the orientation
# Do not take into account extremely long introns
samtools sort -@ $threads -o ${minimap_output%.sam}.sorted.bam $minimap_output
```
|Mapping summary|
|---------------|
|3952198 + 0 in total (QC-passed reads + QC-failed reads)|
|3547405 + 0 primary|
|257119 + 0 secondary|
|147674 + 0 supplementary|
|0 + 0 duplicates|
|0 + 0 primary duplicates|
|3860426 + 0 mapped (97.68% : N/A)|
|3455633 + 0 primary mapped (97.41% : N/A)|

```
stringtie_output="transcriptome.gtf"
stringtie ${minimap_output%.sam}.sorted.bam -m 500 -t -c 1.5 -f 0.05 -s 4.5 -g 250 -p 35 -o $stringtie_output -l NPTR
# Conservative parameters for assembly of transcripts based on reference genome. Also produces isoforms. Minimum 500 length, 4.5 per-base coverage for single exon transcript
# Results in exons, could be CDS or UTRs
# Convert gtf to gff3, extract sequences with isoforms and use for annotation.
```

## Protein database
```
perl varsplic.pl -input uniprot_sprot_plants.dat -check_vsps -crosscheck -error varsplic.err -fasta USP_plants.var.fasta
perl varsplic.pl -input uniprot_sprot_plants.dat -check_vsps -crosscheck -error varsplic.err -fasta USP_plants.fasta #Without variants
```

## Alternative transcriptomes
```
# Download from NCBI transcriptomes of P. cineraria and N. alba
```

## Maker Annotation
```
# Create control file for first round
maker -CTL
```
Add the masked assembly and turn off the repeat masking. Separate different databases using a comma and specify names preceded with a colon. Turn on est2genome and protein2genome. Require a minimum of 50 aminoacids for protein length. Modify number of cores to allow parallel runs.
```
maker -RM_off 2> maker1.err &
maker -RM_off 2> maker2.err &
maker -RM_off 2> maker3.err &
tail -f maker1.err # To monitor run
```

```
# Retrieve the results (fasta files and gff3)
gff3_merge -n -s -d ${assembly}.master_datastore_index.log > ${assembly}_Round1_maker.gff
fasta_merge -o ${assembly}_Round1_maker -d ${assembly}.master_datastore_index.log
```

|Results |C:79.2%[S:75.4%,D:3.8%],F:3.9%,M:16.9%,n:1614|
|--------|-----------------------------------------|
|1278    |  Complete BUSCOs (C)                    |
|1217    |  Complete and single-copy BUSCOs (S)    |
|61      |Complete and duplicated BUSCOs (D)       |
|63      |Fragmented BUSCOs (F)                    |
|273     | Missing BUSCOs (M)                      |
|1614    |  Total BUSCO groups searched            |

```
# Retrieve zff file for training SNAP
maker2zff -x 0.25 -l 50 -d ${assembly}.master_datastore_index.log # AED cutoff of 0.25, minimum protein length of 50
# Train SNAP, first time
fathom genome.ann genome.dna -categorize 1000 > categorize.log 2>&1
fathom uni.ann uni.dna -export 1000 -plus > uni-plus.log 2>&1
mkdir params
cd params
forge ../export.ann ../export.dna > ../forge.log 2>&1
cd ..
hmm-assembler.pl genome params > ${assembly}_Round1.hmm
# Obtain sequences for training augustus
samtools faidx $assembly
awk -v OFS="\t" '{if ($3 == "mRNA") print $1, $4, $5 }' Round1_maker.gff \
| while read rna; do
  scaffold=`echo ${rna} | awk '{ print $1 }'`
  end=`cat ppa_v1.asm.fa.fai | awk -v scaffold="${scaffold}" -v OFS="\t" '{ if ($1 == scaffold) print $2 }'`
  echo ${rna} \
  | awk -v end="${end}" -v OFS="\t" '{ if ($2 < 1000 && (end - $3) < 1000) print $1, "0", end; else if ((end - $3) < 1000) print $1, "0", end; else if ($2 < 1000) print $1, "0", $3+1000; else print $1, $2-1000, $3+1000 }'
done \
| bedtools getfasta -fi $assembly -bed - -fo ${assembly}_Round1_transcripts1000.fasta
# Train Augustus, first time
busco -i ${assembly}_Round1_transcripts1000.fasta -o ${assembly}_Round1_maker -l embryophyta_odb10 -m genome -c $threads --long --augustus_species arabidopsis --tar --augustus_parameters=--progress=true
mkdir /opt/augustus/config/species/${assembly}_Round1_maker
cp ${assembly}_Round1_maker* /opt/augustus/config/species/${assembly}_Round1_maker/.
```

```
# Get est, altest and protein alignments
cat ${assembly}_Round1_maker.gff \
| grep -P "\test2genome" > ${assembly}_Round1_maker.est2genome.gff
cat ${assembly}_Round1_maker.gff \
| grep -P "\tcdna2genome" > ${assembly}_Round1_maker.cdna2genome.gff
cat ${assembly}_Round1_maker.gff \
| grep -P "\tprotein2genome" > ${assembly}_Round1_maker.protein2genome.gff
```
Perform a second round turning off est2genome and protein2genome. Add paths to trained models and alignment files. Retrieve sequences, gff and training files as described above.  
|Results |C:86.5%[S:83.8%,D:2.7%],F:4.8%,M:8.7%,n:1614|
|--------|-----------------------------------------|
|1396    |  Complete BUSCOs (C)                    |
|1353    |  Complete and single-copy BUSCOs (S)    |
|43      |Complete and duplicated BUSCOs (D)       |
|78      |Fragmented BUSCOs (F)                    |
|140     | Missing BUSCOs (M)                      |
|1614    |  Total BUSCO groups searched            |

Retrain SNAP and Augustus and perform a third round as described above. Activate alt_splice to obtain isoform information. Retrieve files as described above.  
|Results |C:89.9%[S:78.4%,D:11.5%],F:3.0%,M:7.1%,n:1614|
|--------|-----------------------------------------|
|1451    |  Complete BUSCOs (C)                    |
|1266    |  Complete and single-copy BUSCOs (S)    |
|185      |Complete and duplicated BUSCOs (D)      |
|49      |Fragmented BUSCOs (F)                    |
|114     | Missing BUSCOs (M)                      |
|1614    |  Total BUSCO groups searched            |

Additional steps to obtain a standard maker build, i.e. evidence-based gene models and predicted-only gene models encoding a functional domain.  
```
# Remove transcripts containing masked regions
protein_fasta="/path/to/proteins"
transcript_fasta="/path/to/transcripts"
gff_file="/path/to/gff"
seqkit grep -v --by-seq -p "X" $protein_fasta > ${protein_fasta%.fasta}.nomasked.fasta
seqkit fx2tab ${protein_fasta%.fasta}.nomasked.fasta \
| cut -f1 \
| cut -d' ' -f1 \
| seqkit grep -r -n -f - $transcript_fasta > ${transcript_fasta%.fasta}.nomasked.fasta
seqkit fx2tab ${protein_fasta%.fasta}.nomasked.fasta \
| cut -f1 \
| cut -d' ' -f1 > remove_names.txt
cat remove_names.txt \
| grep -v -f - $gff_file > ${gff_file%.gff}.filtered1.gff
cat remove_names.txt \
| cut -d'-' -f1-5 \
| grep -f - ${gff_file%.gff}.filtered1.gff \
| grep -P "\tmRNA\t" \
| cut -f9 \
| sed 's/Parent=/\t/' \
| cut -f2 \
| cut -d';' -f1 \
| sort \
| uniq \
| grep -v -f - remove_names.txt \
| cut -d'-' -f1-5 \
| sed 's/$/;/' \
| grep -v -f - ${gff_file%.gff}.filtered1.gff > ${gff_file%.gff}.filtered2.gff

# Get predicted-only gene models without masked regions
non_overlapping_proteins="/path/to/predictions"
seqkit grep -v --by-seq -p "X" $non_overlapping_proteins > ${non_overlapping_proteins}.nomasked.fasta
# Identify predicted-only gene models with Pfam domains
interproscan.sh -appl PfamA -iprlookup -goterms -f tsv -i ${non_overlapping_proteins}.nomasked.fasta
cut -f1 ${non_overlapping_proteins}.nomasked.fasta.tsv \
| sort \
| uniq \
| sed 's/processed/abinit/' \
| grep -f - $gff_file > ${gff_file%.gff}.predicted_wdom.gff
```
Run an additional maker run only to format the predicted gene models with domains. Only input pred_gff and turn on keep_preds. Retrieve sequences and gff as described above.
```
# Merge both gff files
gff_predicted_file="/path/to/gff_predicted"
transcript_predicted="/path/to/transcripts_predicted"
protein_predicted="/path/to/proteins_predicted"

gff3_merge -o ${gff_file%.gff}.merged.gff.merged.gff ${gff_file%.gff}.filtered2.gff $gff_predicted_file
cat ${transcript_fasta%.fasta}.nomasked.fasta $transcript_predicted > ${transcript_fasta%.fasta}.merged.fasta
cat ${protein_fasta%.fasta}.nomasked.fasta $protein_predicted > ${protein_fasta%.fasta}.merged.fasta
```
|Results |C:89.1%[S:77.6%,D:11.5%],F:3.2%,M:7.7%,n:1614|
|--------|-----------------------------------------|
|1437    |  Complete BUSCOs (C)                    |
|1252    |  Complete and single-copy BUSCOs (S)    |
|185     |Complete and duplicated BUSCOs (D)       |
|49      |Fragmented BUSCOs (F)                    |
|52      | Missing BUSCOs (M)                      |
|1614    |  Total BUSCO groups searched            |
```
# Rename annotations
gff3sort.pl --precise --chr_order natural ${gff_file%.gff}.merged.gff > ${gff_file%.gff}.merged.sorted.gff
maker_map_ids --prefix NPAL_ --sufix _R --iterate 1 --justify 6 ${gff_file%.gff}.merged.sorted.gff > ${gff_file%.gff}.merged.sorted.map
map_gff_ids ${gff_file%.gff}.merged.sorted.map ${gff_file%.gff}.merged.sorted.gff
map_fasta_ids ${gff_file%.gff}.merged.sorted.map ${protein_fasta%.fasta}.merged.fasta
map_fasta_ids ${gff_file%.gff}.merged.sorted.map ${transcript_fasta%.fasta}.merged.fasta
```
## Functional annotation
```
# BLAST similarity search
threads=10
uniprot_db="/path/to/uniprot_db"
makeblastdb -in $uniprot_db -input_type fasta -dbtype prot
blastp -db $uniprot_db -query ${protein_fasta%.fasta}.merged.fasta -out maker2uni.blastp -evalue .000001 -outfmt 6 -num_alignments 1 -seg yes -soft_masking true -lcase_masking -max_hsps 1 -num_threads $threads
maker_functional_fasta $uniprot_db maker2uni.blastp ${transcript_fasta%.fasta}.merged.fasta > ${transcript_fasta%.fasta}.merged.blast.fasta
seqkit fx2tab ${transcript_fasta%.fasta}.merged.blast.fasta \
| sort -k1,1 seqkit tab2fx > ${transcript_fasta%.fasta}.merged.sorted.blast.fasta
maker_functional_fasta $uniprot_db maker2uni.blastp ${protein_fasta%.fasta}.merged.fasta > ${protein_fasta%.fasta}.merged.blast.fasta
seqkit fx2tab ${protein_fasta%.fasta}.merged.blast.fasta \
| sort -k1,1 seqkit tab2fx > ${protein_fasta%.fasta}.merged.sorted.blast.fasta
maker_functional_gff $uniprot_db maker2uni.blastp ${gff_file%.gff}.merged.sorted.gff > ${gff_file%.gff}.merged.sorted.blast.gff

# InterPro functional annotation
interproscan.sh -appl PfamA -iprlookup -goterms -f tsv -i ${protein_fasta%.fasta}.merged.sorted.blast.fasta
ipr_update_gff ${gff_file%.gff}.merged.sorted.blast.gff ${protein_fasta%.fasta}.merged.sorted.blast.fasta.tsv > ${gff_file%.gff}.merged.sorted.blast.interpro.gff

# Annotation with EggNOG mapper
emapper.py -i ${protein_fasta%.fasta}.merged.sorted.blast.fasta --output_dir EM_Viridiplantae --cpu $threads --dbmem --report_orthologs --excel --decorate_gff ${gff_file%.gff}.merged.sorted.blast.interpro.gff -o ${gff_file%.gff}.merged.sorted.blast.interpro --tax_scope Viridiplantae
```
To evaluate the annotation, get some statistics and also isolate gffs to visualize with IGV.
```
QIfile="/path/to/QI_metrics"
awk '$2==0 && $9==0' $QIfile 
| wc -l
awk '$2>0 && $9>0' $QIfile \
| wc -l
awk '$2>0' $QIfile \
| wc -l
awk '$9>0' $QIfile \
| wc -l
cut -f2 $QIfile \
| awk '$1>0' \
| awk '{s+=$0}END{print s/NR}'
cut -f9 $QIfile \
| awk '$1>0' \
| awk '{s+=$0}END{print s/NR}'
awk '$4>0' $QIfile \
| wc -l
awk '$5>0' $QIfile \
| wc -l
awk '$4>0' $QIfile \
| cut -f4 \
| awk '$1>0' \
| awk '{s+=$0}END{print s/NR}'
awk '$5>0' $QIfile \
| cut -f5 \
| awk '$1>0' \
| awk '{s+=$0}END{print s/NR}'
awk '$8>1' $QIfile \
| wc -l
awk '$8>1' $QIfile \
| awk '$3>0' \
| wc -l
awk '$8>1' $QIfile \
| awk '$3>0' \
| cut -f3 \
| awk '{s+=$0}END{print s/NR}'
```
|Description | All|
|------------|----|
|Gene models without UTR:| 9,694|
|Gene models with both UTRs:| 11,405|
|Gene models with 5UTR:| 12,673|
|Gene models with 3UTR:| 13,645|
|Mean 5UTR length:| 314.173|
|Mean 3UTR length:| 500.219|
|Gene models with exons covered by EST:| 15,067|
|Gene models with exons covered by EST, or EST or Protein:| 19,641|
|Average fraction of exons covered by EST:| 0.857629|
|Average fraction of exons covered by EST or Protein:| 0.936047|
|Gene models with more than 1 exon:| 22,195|
|Gene models with more than 1 exon with splice sites covered by EST:| 14,527|
|Average fraction of splice sites covered by EST:| 0.876986|
```
## Functional annotation statistics
GFFfile=2024_Algarrobo_rnd6.genes.maker.ipr.blast.emapper.decorated.gff
cut -f1 $Interpro_output \
| sort \
| uniq \
| wc -l
grep -P "\tmRNA" $GFFfile \
| cut -f9 \
| grep -v "Note=Protein of unknown function" \
| wc -l
grep -P "\tmRNA" $GFFfile \
| cut -f9 \
| grep "em_target" \
| wc -l
```
|Description | All|
|------------|----|
|Gene models annotated with InterPro:|20,947|
|Gene models annotated with SwissProt:|19,571|
|Gene models annotated with EggNOG:|23,818|
```
cat $GFFfile \
| grep -P "\tmRNA" \
| grep "em_COG" \
| sed 's/em_COG_cat=/#/' \
| cut -d'#' -f2 \
| cut -d';' -f1 \
| grep -v "None" \
| wc -l
```
|Description | All|
|------------|----|
|Gene models with COG categories:|22,440|
```
# Get list of COG categories for all gene models:
cat $GFFfile \
| grep -P "\tmRNA" \
| grep "em_COG" \
| sed 's/em_COG_cat=/#/' \
| cut -d'#' -f2 \
| cut -d';' -f1 \
| grep -v "None" \
| grep -o . \
| sort \
| uniq -c \
| sort -rn \
| head
```
|n      | COG category|
|-------|-------------|
|   7369| S|
|   2036| T|
|   2032| K|
|   1890| O|
|   1432| G|
|    940| U|
|    938| Q|
|    897| J|
|    758| E|
|    743| A|
```
# Get matches to SwissProt proteins:
grep -P "\tmRNA\t" $GFFfile \
| grep "Note=Similar to" \
| cut -f9 \
| sed 's/Note=/#/' \
| cut -d'#' -f2 \
| cut -d';' -f1 \
| sed 's/(Fragment/(fragment/' \
| sed 's/([A-Z][a-z][a-z]/\t/' \
| cut -f2 \
| cut -d')' -f1 \
| sort \
| uniq -c \
| sort -rn \
| head
```
|n      | BLAST sp. match|
|-------|----------------|
|  15328| Arabidopsis thaliana|
|    870| Oryza sativa subsp. japonica|
|    311| Glycine max|
|    213| Pisum sativum|
|    173| Solanum lycopersicum|
|    164| Nicotiana tabacum|
|    160| Medicago truncatula|
|    110| Vitis vinifera|
|    100| Solanum tuberosum|
|     87| Petunia hybrida|
```
# Get KEGG pathway list for all gene models
grep -P "\tmRNA" $GFFfile \
| grep "em_KEGG_Pathway" \
| sed 's/em_KEGG_Pathway=/\t/' \
| cut -f10 \
| cut -d';' -f1 \
| sed 's/n/\n/g' \
| sort \
| uniq -c \
| sort -rn \
| head
```
|n       | KEGG pathway list|
|--------|------------------|
|    316 |ko03010,map03010|
|    250 |ko04075,map04075|
|    161 |ko04626,map04626|
|    141 |ko03040,map03040|
|    129 |ko04010,ko04064,ko04620,ko04621,ko04624,ko04722,ko05133,ko05140,ko05142,ko05145,ko05152,ko05162,ko05164,...|
|    109 |ko04141,map04141|
|    107 |ko00940,ko01100,ko01110,map00940,map01100,map01110|
|    107 |ko00040,ko01100,map00040,map01100|
|     92 |ko03013,map03013|
|     89 |ko04144,map04144|
```
# Get PFAM list for all gene models
cut -f1,5 $Interpro_output \
| sort \
| uniq \
| cut -f2 \
| sort \
| uniq -c \
| sort -rn \
| head
```
|n      | PFAM   |
|-------|--------|
|    421| PF00069|
|    387| PF01535|
|    367| PF13041|
|    242| PF07714|
|    232| PF00560|
|    230| PF00067|
|    225| PF00400|
|    225| PF00076|
|    217| PF13639|
|    207| PF00249|
```
grep -P "\tmRNA" $GFFfile \
| grep "em_PFAMs=" \
| sed 's/em_PFAMs=/\t/' \
| cut -f10 \
| cut -d';' -f1 \
| grep -w "Pkinase" \
| wc -l
grep -P "\tmRNA" $GFFfile \
| grep "em_PFAMs=" \
| sed 's/em_PFAMs=/\t/' \
| cut -f10 \
| cut -d';' -f1 \
| grep -w "Pkinase_Tyr" \
| wc -l
grep -P "\tmRNA" $GFFfile \
| grep "em_PFAMs=" \
| sed 's/em_PFAMs=/\t/' \
| cut -f10 \
| cut -d';' -f1 \
| grep "LRR" \
| wc -l
grep -P "\tmRNA" $GFFfile \
| grep "em_PFAMs=" \
| sed 's/em_PFAMs=/\t/' \
| cut -f10 \
| cut -d';' -f1 \
| grep "PPR" \
| wc -l
grep -P "\tmRNA\t" $GFFfile \
| grep "map00710" \
| wc -l
grep -P "\tmRNA\t" $GFFfile \
| grep "map00710" \
| cut -f9 \
| cut -d'_' -f1,2 \
| sort \
| uniq \
| wc -l
grep -P "\tmRNA" $GFFfile \
| grep "map01110" \
| wc -l
grep -P "\tmRNA\t" $GFFfile \
| grep "map01110" \
| cut -f9 \
| cut -d'_' -f1,2 \
| sort \
| uniq \
| wc -l
grep -P "\tmRNA\t" $GFFfile \
| grep "map00940" \
| grep -v "map01110" \
| cut -f9 \
| cut -d'_' -f1,2 \
| sort \
| uniq \
| wc -l
grep -P "\tmRNA\t" $GFFfile \
| grep "map04075" \
| cut -f9 \
| cut -d'_' -f1,2 \
| sort \
| uniq \
| wc -l
grep -P "\tmRNA\t" $GFFfile \
| grep "map04626" \
| cut -f9 \
| cut -d'_' -f1,2 \
| sort \
| uniq \
| wc -l
grep -P "\tmRNA\t" $GFFfile \
| grep "map04016" \
| cut -f9 \
| cut -d'_' -f1,2 \
| sort \
| uniq \
| wc -l
```
|Description | All|
|------------|----|
|Protein kinase domains identified with EggNOG:|814|
|Protein kinase tyr domains identified with EggNOG:|568|
|LRR domains identified with EggNOG:|463|
|PPR domains identified with EggNOG:|465|
|Gene models involved in carbon fixation modules:|88|
|Genes involved in carbon fixation modules:|80|
|Gene models involved in biosynthesis of secondary metabolites:|1,775|
|Genes involved in biosynthesis of secondary metabolites:|1,658|
|Gene models also involved in biosynthesis of secondary metabolites:|15|
|Genes involved in signal transduction pathways:|312|
|Genes involved in plant-pathogen interaction:|245|
|Genes involved in MAPK signaling pathways:|188|

