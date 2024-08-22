## Connect to the server
```
<user>@38.43.142.252
```
## Repeat library construction
```
threads=30
assembly="/path/to/assembly"
BuildDatabase -name Neltuma_pallida -engine ncbi $assembly
RepeatModeler -threads $threads -engine ncbi -database Neltuma_pallida 2>&1 | tee RepeatModeler.log

gt suffixerator -db $assembly -indexname $assembly -tis -suf -lcp -des -ssp -sds -dna
gt ltrharvest -index $assembly -minlenltr 100 -maxlenltr 7000 -mintsd 4 -maxtsd 6 -motif TGCA -motifmis 1 -similar 85 -vic 10 -seed 20 -seqids yes > ${assembly}.harvest.scn
perl /path/to/LTR_FINDER_parallel -seq $assembly -threads $threads -harvest_out -size 1000000 -time 300
cat ${assembly}.harvest.scn ${assembly}.finder.combine.scn > ${assembly}.rawLTR.scn
LTR_retriever -genome $assembly -inharvest ${assembly}.rawLTR.scn -threads $threads

cat consensi.fa.classified ${assembly}.LTRlib.fa > RepeatsTotal.fa
cat RepeatsTotal.fa | seqkit fx2tab | awk '{print "NelPal1_"$0}' | seqkit tab2fx > RepeatsTotal.prefix.fa
cat RepeatsTotal.prefix.fa | seqkit fx2tab | grep -v "Unknown" | seqkit tab2fx > RepeatsKnown.prefix.fa
cat RepeatsTotal.prefix.fa | seqkit fx2tab | grep "Unknown" | seqkit tab2fx > RepeatsUnknown.prefix.fa
```
## Repeat masking
```
threads=30
output_dir="/path/to/output_dir"
assembly="/path/to/assembly"
known_library="/path/to/known_repeats"
unknown_library="/path/to/unknown_repeats"

mkdir -p ${output_dir}/01_simple_out ${output_dir}/02_viridiplantae_out ${output_dir}/03_known_out ${output_dir}/04_unknown_out ${output_dir}/05_full_out ${output_dir}/logs
RepeatMasker -pa 30 -a -e ncbi -dir ${output_dir}/01_simple_out -noint -xsmall $assembly 2>&1 | tee ${output_dir}/logs/01_simplemask.log
RepeatMasker -pa 30 -a -e ncbi -dir ${output_dir}/02_viridiplantae_out -nolow -species viridiplantae ${output_dir}/01_simple_out/${assembly%.fasta}.simple_mask.masked.fasta 2>&1 | tee ${output_dir}/logs/02_viridiplantaemask.log
RepeatMasker -pa 30 -a -e ncbi -dir ${output_dir}/03_known_out -nolow -lib $known_library ${output_dir}/02_viridiplantae_out/${assembly%.fasta}.viridiplantae_mask.masked.fasta 2>&1 | tee ${output_dir}/logs/03_knownmask.log
RepeatMasker -pa 30 -a -e ncbi -dir ${output_dir}/04_unknown_out -nolow -lib $unknown_library ${output_dir}/03_known_out/${assembly%.fasta}.known_mask.masked.fasta 2>&1 | tee ${output_dir}/logs/04_unknownmask.log

cat ${output_dir}/01_simple_out/${assembly%.fasta}.simple_mask.cat.gz ${output_dir}/02_viridiplantae_out/${assembly%.fasta}.viridiplantae_mask.cat.gz ${output_dir}/03_known_out/${assembly%.fasta}.known_mask.cat.gz ${output_dir}/04_unknown_out/${assembly%.fasta}.unknown_mask.cat.gz > ${output_dir}/05_full_out/${assembly%.fasta}.full_mask.cat.gz

cat ${output_dir}/01_simple_out/${assembly%.fasta}.simple_mask.out <(cat ${output_dir}/02_viridiplantae_out/${assembly%.fasta}.viridiplantae_mask.out | tail -n +4) <(cat ${output_dir}/03_known_out/${assembly%.fasta}.known_mask.out | tail -n +4) <(cat ${output_dir}/04_unknown_out/${assembly%.fasta}.unknown_mask.out | tail -n +4) > ${output_dir}/05_full_out/${assembly%.fasta}.full_mask.out

cat ${output_dir}/01_simple_out/${assembly%.fasta}.simple_mask.out > ${output_dir}/05_full_out/${assembly%.fasta}.simple_mask.out

cat ${output_dir}/02_viridiplantae_out/${assembly%.fasta}.viridiplantae_mask.out <(cat ${output_dir}/03_known_out/${assembly%.fasta}.known_mask.out | tail -n +4) <(cat ${output_dir}/04_unknown_out/${assembly%.fasta}.unknown_mask.out | tail -n +4) > ${output_dir}/05_full_out/${assembly%.fasta}.complex_mask.out


ProcessRepeats -a -species viridiplantae ${output_dir}/05_full_out/${assembly%.fasta}.full_mask.cat.gz 2>&1 | tee ${output_dir}/logs/05_fullmask.log
```

```
assembly="/path/to/assembly"
output_dir="/path/to/output_dir"
./rmOutToGFF3custom -o ${output_dir}/05_full_out/${assembly%.fasta}.full_mask.out > ${output_dir}/05_full_out/${assembly%.fasta}.full_mask.gff3
./rmOutToGFF3custom -o ${output_dir}/05_full_out/${assembly%.fasta}.simple_mask.out > ${output_dir}/05_full_out/${assembly%.fasta}.simple_mask.gff3
./rmOutToGFF3custom -o ${output_dir}/05_full_out/${assembly%.fasta}.complex.mask.out > ${output_dir}/05_full_out/${assembly%.fasta}.complex_mask.gff3
```

```
assembly="/path/to/assembly"
output_dir="/path/to/output_dir"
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
samtools sort -@ $threads -o ${minimap_output%.sam}.sorted.bam $minimap_output
```

```
stringtie_output="transcriptome.gtf"
stringtie ${minimap_output%.sam}.sorted.bam -m 500 -t -c 1.5 -f 0.05 -s 4.5 -g 250 -p 35 -o $stringtie_output -l NPTR
# Convert gtf to gff3, extract sequences with isoforms and use for annotation.
```

## Protein database
```
perl varsplic.pl -input uniprot_sprot_plants.dat -check_vsps -crosscheck -error varsplic.err -fasta USP_plants.var.fasta
perl varsplic.pl -input uniprot_sprot_plants.dat -check_vsps -crosscheck -error varsplic.err -fasta USP_plants.fasta #Without variants
```

## Alternative transcriptomes
```
# Download from NCBI transcriptomes of P. cineraria, N. alba and N. juliflora
```

## Maker Annotation
```
maker -CTL
```
Add the masked assembly and turn off the repeat masking. Separate different databases using a comma and specify names preceded with a colon.
Turn on est2genome and protein2genome
Require a minimum of 50 aminoacids for protein length
Modify number of cores to allow parallel runs
```
maker -RM_off 2> maker1.err &
maker -RM_off 2> maker2.err &
maker -RM_off 2> maker3.err &
tail -f maker1.err
```

```
gff3_merge -n -s -d ${assembly}.master_datastore_index.log > ${assembly}_Round1_maker.gff
fasta_merge -o ${assembly}_Round1_maker -d ${assembly}.master_datastore_index.log
maker2zff -x 0.25 -l 50 -d ${assembly}.master_datastore_index.log
fathom genome.ann genome.dna -categorize 1000 > categorize.log 2>&1
fathom uni.ann uni.dna -export 1000 -plus > uni-plus.log 2>&1
mkdir params
cd params
forge ../export.ann ../export.dna > ../forge.log 2>&1
cd ..
hmm-assembler.pl genome params > ${assembly}_Round1.hmm

samtools faidx $assembly
awk -v OFS="\t" '{if ($3 == "mRNA") print $1, $4, $5 }' Round1_maker.gff | while read rna; do scaffold=`echo ${rna} | awk '{ print $1 }'`; end=`cat ppa_v1.asm.fa.fai | awk -v scaffold="${scaffold}" -v OFS="\t" '{ if ($1 == scaffold) print $2 }'`; echo ${rna} | awk -v end="${end}" -v OFS="\t" '{ if ($2 < 1000 && (end - $3) < 1000) print $1, "0", end; else if ((end - $3) < 1000) print $1, "0", end; else if ($2 < 1000) print $1, "0", $3+1000; else print $1, $2-1000, $3+1000 }'; done | bedtools getfasta -fi $assembly -bed - -fo ${assembly}_Round1_transcripts1000.fasta

busco -i ${assembly}_Round1_transcripts1000.fasta -o ${assembly}_Round1_maker -l embryophyta_odb10 -m genome -c $threads --long --augustus_species arabidopsis --tar --augustus_parameters=--progress=true
mkdir /opt/augustus/config/species/${assembly}_Round1_maker
cp ${assembly}_Round1_maker* /opt/augustus/config/species/${assembly}_Round1_maker/.
```

```
cat ${assembly}_Round1_maker.gff | grep -P "\test2genome" > ${assembly}_Round1_maker.est2genome.gff
cat ${assembly}_Round1_maker.gff | grep -P "\tcdna2genome" > ${assembly}_Round1_maker.cdna2genome.gff
cat ${assembly}_Round1_maker.gff | grep -P "\tprotein2genome" > ${assembly}_Round1_maker.protein2genome.gff
```
Add paths to trained models and gffs. Turn off est2genome and protein2genome.  
Repeat for a third round and activate alt_splice.  

Remove transcripts containing masked regions
```
protein_fasta="/path/to/proteins"
transcript_fasta="/path/to/transcripts"
gff_file="/path/to/gff"
seqkit grep -v --by-seq -p "X" $protein_fasta > ${protein_fasta%.fasta}.nomasked.fasta
seqkit fx2tab ${protein_fasta%.fasta}.nomasked.fasta | cut -f1 | cut -d' ' -f1 | seqkit grep -r -n -f - $transcript_fasta > ${transcript_fasta%.fasta}.nomasked.fasta
seqkit fx2tab ${protein_fasta%.fasta}.nomasked.fasta | cut -f1 | cut -d' ' -f1 > remove_names.txt
cat remove_names.txt | grep -v -f - $gff_file > ${gff_file%.gff}.filtered1.gff
cat remove_names.txt | cut -d'-' -f1-5 | grep -f - ${gff_file%.gff}.filtered1.gff | grep -P "\tmRNA\t" | cut -f9 | sed 's/Parent=/\t/' | cut -f2 | cut -d';' -f1 | sort | uniq | grep -v -f - remove_names.txt | cut -d'-' -f1-5 | sed 's/$/;/' | grep -v -f - ${gff_file%.gff}.filtered1.gff > ${gff_file%.gff}.filtered2.gff
```
Get predicted-only gene models without masked regions
```
non_overlapping_proteins="/path/to/predictions"
seqkit grep -v --by-seq -p "X" $non_overlapping_proteins > ${non_overlapping_proteins}.nomasked.fasta
```
Identify predicted-only gene models with Pfam domains
```
interproscan.sh -appl PfamA -iprlookup -goterms -f tsv -i ${non_overlapping_proteins}.nomasked.fasta
cut -f1 ${non_overlapping_proteins}.nomasked.fasta.tsv | sort | uniq | sed 's/processed/abinit/' | grep -f - $gff_file > ${gff_file%.gff}.predicted_wdom.gff
```
Run an additional maker run only to format the predicted gene models with domains.  

```
gff_predicted_file="/path/to/gff_predicted"
transcript_predicted="/path/to/transcripts_predicted"
protein_predicted="/path/to/proteins_predicted"

gff3_merge -o ${gff_file%.gff}.merged.gff.merged.gff ${gff_file%.gff}.filtered2.gff $gff_predicted_file
cat ${transcript_fasta%.fasta}.nomasked.fasta $transcript_predicted > ${transcript_fasta%.fasta}.merged.fasta
cat ${protein_fasta%.fasta}.nomasked.fasta $protein_predicted > ${protein_fasta%.fasta}.merged.fasta
```
Rename annotations
```
gff3sort.pl --precise --chr_order natural ${gff_file%.gff}.merged.gff > ${gff_file%.gff}.merged.sorted.gff
maker_map_ids --prefix NPAL_ --sufix _R --iterate 1 --justify 6 ${gff_file%.gff}.merged.sorted.gff > ${gff_file%.gff}.merged.sorted.map
map_gff_ids ${gff_file%.gff}.merged.sorted.map ${gff_file%.gff}.merged.sorted.gff
map_fasta_ids ${gff_file%.gff}.merged.sorted.map ${protein_fasta%.fasta}.merged.fasta
map_fasta_ids ${gff_file%.gff}.merged.sorted.map ${transcript_fasta%.fasta}.merged.fasta
```
Functional annotation
```
threads=10
uniprot_db="/path/to/uniprot_db"
makeblastdb -in $uniprot_db -input_type fasta -dbtype prot
blastp -db $uniprot_db -query ${protein_fasta%.fasta}.merged.fasta -out maker2uni.blastp -evalue .000001 -outfmt 6 -num_alignments 1 -seg yes -soft_masking true -lcase_masking -max_hsps 1 -num_threads $threads
maker_functional_fasta $uniprot_db maker2uni.blastp ${transcript_fasta%.fasta}.merged.fasta > ${transcript_fasta%.fasta}.merged.blast.fasta
seqkit fx2tab ${transcript_fasta%.fasta}.merged.blast.fasta | sort -k1,1 seqkit tab2fx > ${transcript_fasta%.fasta}.merged.sorted.blast.fasta
maker_functional_fasta $uniprot_db maker2uni.blastp ${protein_fasta%.fasta}.merged.fasta > ${protein_fasta%.fasta}.merged.blast.fasta
seqkit fx2tab ${protein_fasta%.fasta}.merged.blast.fasta | sort -k1,1 seqkit tab2fx > ${protein_fasta%.fasta}.merged.sorted.blast.fasta
maker_functional_gff $uniprot_db maker2uni.blastp ${gff_file%.gff}.merged.sorted.gff > ${gff_file%.gff}.merged.sorted.blast.gff
```




