## Prepare long reads
```
libs_path="path/to/libraries/directories"
fastq_output="path/to/fastq/output"
threads=5

guppy_basecaller --recursive -i $libs_path -s $fastq_output --config dna_r9.4.1_450bps_sup.cfg --trim_strategy dna --device 'auto' &> guppy_stdout.out
```
|file                     | format | type  | num_seqs        | sum_len | min_len | avg_len | max_len|
|-------------------------|--------|-------|-----------------|---------|---------|---------|--------|
|All_Nanopore_lib12.fastq | FASTQ  | DNA  | 6,658,898 | 43,744,429,219      | 52 | 6,569.3 | 272,293|
```
porechop-runner.py -i $fastq_output -o ${fastq_output%.fastq}_porechop.fastq -t $threads
```
|file                              | format | type  | num_seqs        | sum_len | min_len | avg_len | max_len|
|-------------------------|--------|-------|-----------------|---------|---------|---------|--------|
|All_Nanopore_lib12_porechop.fastq | FASTQ  | DNA  | 6,662,280 | 43,482,723,010      | 14 | 6,526.7 | 272,293|
```
NanoFilt -q 9 -l 10000 ${fastq_output%.fastq}_porechop.fastq > ${fastq_output%.fastq}_porechop_nanofilt_q9_l10k.fastq
```
|file                                               | format | type  | num_seqs        | sum_len | min_len  | avg_len | max_len|
|-------------------------|--------|-------|-----------------|---------|---------|---------|--------|
|All_Nanopore_lib12_porechop_nanofilt_q9_l10k.fastq | FASTQ  | DNA  | 1,438,621 | 27,937,795,880  | 10,000 | 19,419.8 | 272,293|
```
mkdir -p kraken_filter
kraken2 --paired --db /path/to/Kraken_plusPF_database_dir --threads $threads --report kraken_filter/long_reads_kraken.report --confidence 0.05 --minimum-hit-groups 4 --unclassified-out kraken_filter/long_reads_kraken_unc.fastq --output kraken_filter/long_reads_kraken.output $adapter_removal_output_1 $adapter_removal_output_2 \
| tee -a kraken_filter/long_reads_kraken.log
```
|Kraken results:|
|--------------|
|38929 sequences classified (2.71%)|
|1399692 sequences unclassified (97.29%)|

|file                                       | format | type  | num_seqs        | sum_len | min_len | avg_len | max_len|
|-------------------------------------------|--------|-------|-----------------|---------|---------|---------|--------|
|kraken_filter/long_reads_kraken_unc2.fastq | FASTQ  | DNA  | 1,399,692 | 27,264,664,973  | 10,000  | 19,479 | 220,226|
```
seqkit rmdup --by-name kraken_filter/long_reads_kraken_unc2.fastq -d kraken_filter/long_reads_kraken_unc2_dups.fastq -o kraken_filter/long_reads_kraken_unc2_nodups.fastq
```
|file                                              | format | type  | num_seqs        | sum_len | min_len  | avg_len | max_len|
|--------------------------------------------------|--------|-------|-----------------|---------|----------|---------|--------|
|kraken_filter/long_reads_kraken_unc2_nodups.fastq | FASTQ  | DNA  | 1,002,522 | 19,200,665,956  | 10,000 | 19,152.4 | 220,226|

## Prepare short reads
|file                                   | format | type    | num_seqs        | sum_len | min_len | avg_len | max_len|
|---------------------------------------|--------|---------|-----------------|---------|---------|---------|--------|
|../Raw_Reads/86-SA1_back_up_1.fastq.gz | FASTQ  | DNA  | 226,347,312 | 34,178,444,112     | 151     | 151     | 151|
|../Raw_Reads/86-SA1_back_up_2.fastq.gz | FASTQ  | DNA  | 226,347,312 | 34,178,444,112     | 151     | 151     | 151|
```
threads=5
reads1="path/to/reads_1_file"
reads2="path/to/reads_2_file"
AdapterRemoval --file1 $reads1 --file2 $reads2 --adapter1 AGATCGGAAGAGCACACGTCTGAACTCCAGTCAC --adapter2 AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT --minquality 30 --minlength 100 --trimns --trimqualities --threads $threads 2> adap_rem.log
```
|file                        | format | type    | num_seqs        | sum_len | min_len | avg_len | max_len|
|----------------------------|--------|---------|-----------------|---------|---------|---------|--------|
|Short_reads.pair1.truncated | FASTQ  | DNA  | 225,613,595 | 33,996,754,294     | 100   | 150.7     | 151|
|Short_reads.pair2.truncated | FASTQ  | DNA  | 225,613,595 | 33,959,834,341     | 100   | 150.5     | 151|
```
mkdir -p kraken_filter
kraken2 --paired --db /path/to/Kraken_plusPF_database_dir --threads $threads --minimum-base-quality 20 --report kraken_filter/short_reads_kraken.report --confidence 0.05 --minimum-hit-groups 4 --unclassified-out kraken_filter/short_reads_kraken_unc#.fastq --output kraken_filter/short_reads_kraken.output $adapter_removal_output_1 $adapter_removal_output_2 \
| tee -a kraken_filter/short_reads_kraken.log
```
|Kraken results|
|--------------|
|4655208 sequences classified (2.06%)|
|220958387 sequences unclassified (97.94%)|
  
|file                                          | format | type       | num_seqs        | sum_len | min_len | avg_len | max_len|
|----------------------------------------------|--------|------------|-----------------|---------|---------|---------|--------|
|kraken_filter/short_reads_kraken_unc__1.fastq | FASTQ  | DNA     | 220,958,387 | 33,296,776,722     | 100   | 150.7     | 151|
|kraken_filter/short_reads_kraken_unc__2.fastq | FASTQ  | Protein | 220,958,387 | 33,260,865,943     | 100   | 150.5     | 151|

## Genome profiling
```
threads=5
short_reads="path/to/cleaned/short_reads_1" # Use "?" to select both directions
kat hist -t $threads -o kat_hist $short_reads
kat plot spectra-hist -x 300 -o kat_hist.png kat_hist
kat gcp -t $threads -o kat_gcp $short_reads #It should be taken as a single argument. Otherwise input manually within ''
kat plot spectra-mx -i -o kat_plot_spectramx kat_comp-main.mx
# Upload histogram to GenomeScope, kmer 21, ploidy 2, coverage limit 10000
```

```
# Create FILES file with paths to short read files
kmc -k21 -t90 -m500 -ci1 -cs10000 @FILES kmcdb tmp
kmc_tools transform kmcdb histogram kmcdb_k21.hist -cx10000
# Choose lower and upper coverage thresholds
L=$(smudgeplot.py cutoff kmcdb_k21.hist L)
U=$(smudgeplot.py cutoff kmcdb_k21.hist U)
# Extract kmers in the coverage range using kmc_dump
kmc_dump kmcdb_k21.hist -ci"$L" -cx"$U" dump -o kmcdb_L"$L"_U"$U".dump
kmc_tools transform kmcdb -ci"$L" -cx"$U" dump -s kmcdb_L"$L"_U"$U".dump
# Compute the set of kmer pairs
smudgeplot.py hetkmers -o kmcdb_L"$L"_U"$U" < kmcdb_L"$L"_U"$U".dump
# Report haploid kmer coverage reported by GenomeScope or let it be estimated for generating the smudgeplot
smudgeplot.py plot kmcdb_L"$L"_U"$U"_coverages.tsv
```

## Genome assembly and polishing
```
threads=5
reads1_cleaned="path/to/reads_1_cleaned_file"
reads2_cleaned="path/to/reads_2_cleaned_file"
long_reads_cleaned="path/to/long_reads_cleaned_file"

flye --nano-hq $long_reads --out-dir Assembly --threads $threads -i 0
```
|Flye summary:|
|-------------|
|Total length:   458993641|
|Fragments:      2477|
|Fragments N50:  1918040|
|Largest frg:    12625717|
|Scaffolds:      0|
|Mean coverage:  34|

|file           | format | type | num_seqs     | sum_len | min_len   | avg_len    | max_len    | Q1     | Q2     | Q3 | sum_gap       | N50 | N50_num | Q20(%) | Q30(%) | AvgQual | GC(%)|
|---------------|--------|------|--------------|---------|-----------|------------|------------|--------|--------|----|---------------|-----|---------|---------|--------|---------|------|
|assembly.fasta | FASTA  | DNA     | 2,477 | 458,993,641     | 509 | 185,302.2 | 12,625,717 | 7,100 | 15,527 | 52,293       | 0 | 1,918,040      | 58      | 0      | 0       | 0  | 34.5|

|BUSCO Results with eudicots_odb10|
|---------------------------------|
|C:96.5%[S:90.5%,D:6.0%],F:1.5%,M:2.0%,n:2326|
```
medaka_consensus -d Assembly/assembly.fasta -i $long_reads_cleaned -m r941_min_sup_g507 -o Med_output_r1 -t $threads #Version 1.11.3
```
|file            | format | type | num_seqs     | sum_len | min_len   | avg_len    | max_len    | Q1     | Q2     | Q3 | sum_gap       | N50 | N50_num | Q20(%) | Q30(%) | AvgQual | GC(%)|
|----------------|--------|------|--------------|---------|-----------|------------|------------|--------|--------|----|---------------|-----|---------|--------|--------|---------|------|
|consensus.fasta | FASTA  | DNA     | 2,477 | 461,241,395     | 509 | 186,209.7 | 12,692,334 | 7,135 | 15,614 | 52,790       | 0 | 1,926,037      | 58      | 0      | 0       | 0 | 34.48|

|BUSCO Results with eudicots_odb10|
|---------------------------------|
|C:98.4%[S:91.9%,D:6.5%],F:0.6%,M:1.0%,n:2326|
```
medaka_consensus -d Med_output_r1/assembly_Med1.fasta -i $long_reads_cleaned -m r941_min_sup_g507 -o Med_output_r2 -t $threads
```
|file            | format | type | num_seqs     | sum_len | min_len   | avg_len    | max_len    | Q1     | Q2     | Q3 | sum_gap       | N50 | N50_num | Q20(%) | Q30(%) | AvgQual | GC(%)|
|----------------|--------|------|--------------|---------|-----------|------------|------------|--------|--------|----|---------------|-----|---------|--------|--------|---------|------|
|consensus.fasta | FASTA  | DNA     | 2,477 | 461,353,173     | 509 | 186,254.8 | 12,695,937 | 7,134 | 15,735 | 52,793       | 0 | 1,927,430      | 58      | 0      | 0       | 0 | 34.48|

|BUSCO Results with eudicots_odb10|
|---------------------------------|
|C:98.3%[S:91.8%,D:6.5%],F:0.6%,M:1.1%,n:2326|
```
bwa index Med_output_r2/assembly_Med2.fasta
bwa mem -t $threads Med_output_r2/assembly_Med2.fasta $reads1_cleaned $reads2_cleaned \
| samtools sort -@ $threads -o bwa_mapping_sort.bam
mkdir tmp
java -Xmx200g -Djava.io.tmpdir=`pwd`/tmp -jar /path/to/picard.jar MarkDuplicates INPUT=bwa_mapping_sort.bam OUTPUT=bwa_mapping_sort_marked.bam METRICS_FILE=bwa_mapping_sort_marked.txt VALIDATION_STRINGENCY=LENIENT
samtools index bwa_mapping_sort_marked.bam
```
|Mapping summary|
|---------------|
|442998546 + 0 in total (QC-passed reads + QC-failed reads)|
|441916774 + 0 primary|
|0 + 0 secondary|
|1081772 + 0 supplementary|
|50685379 + 0 duplicates|
|50685379 + 0 primary duplicates|
|436435711 + 0 mapped (98.52% : N/A)|
|435353939 + 0 primary mapped (98.51% : N/A)|
|441916774 + 0 paired in sequencing|
|220958387 + 0 read1|
|220958387 + 0 read2|
|427433198 + 0 properly paired (96.72% : N/A)|
|433853734 + 0 with itself and mate mapped|
|1500205 + 0 singletons (0.34% : N/A)|
|5662976 + 0 with mate mapped to a different chr|
|3399057 + 0 with mate mapped to a different chr (mapQ>=5)|
```
pilon --genome Med_output_r2/assembly_Med2.fasta --frags bwa_mapping_sort.bam --changes --diploid --fix bases -Xmx30G --output assembly_Med2_Pil1 --outdir Pilon_round1 2>&1 \
| tee Pilon_round1.log # Version 1.24
```
|Pilon results:|
|--------------|
|Number of changes: 2147010|

|file                     | format | type | num_seqs     | sum_len | min_len   | avg_len    | max_len    | Q1     | Q2     | Q3 | sum_gap       | N50 | N50_num | Q20(%) | Q30(%) | AvgQual | GC(%)|
|-------------------------|--------|------|--------------|---------|-----------|------------|------------|--------|--------|----|---------------|-----|----------|--------|--------|---------|------|
|assembly_Med2_Pil1.fasta | FASTA  | DNA     | 2,477 | 461,407,414     | 509 | 186,276.7 | 12,690,770 | 7,145 | 15,736 | 52,833       | 0 | 1,927,202      | 58      | 0      | 0       | 0 | 34.35|

|BUSCO Results with eudicots_odb10|
|---------------------------------|
|C:98.5%[S:91.9%,D:6.6%],F:0.6%,M:0.9%,n:2326|
```
# Repeat mapping and mark dups for a second round
```
|Mapping summary|
|---------------|
|442848427 + 0 in total (QC-passed reads + QC-failed reads)|
|441916774 + 0 primary|
|0 + 0 secondary|
|931653 + 0 supplementary|
|49657902 + 0 duplicates|
|49657902 + 0 primary duplicates|
|436464395 + 0 mapped (98.56% : N/A)|
|435532742 + 0 primary mapped (98.56% :  N/A)|
|441916774 + 0 paired in sequencing|
|220958387 + 0 read1|
|220958387 + 0 read2|
|429959648 + 0 properly paired (97.29% : N/A)|
|434095856 + 0 with itself and mate mapped|
|1436886 + 0 singletons (0.33% : N/A)|
|3648974 + 0 with mate mapped to a different chr|
|2121691 + 0 with mate mapped to a different chr (mapQ>=5)|
```
pilon --genome Pilon_round1/assembly_Med2_Pil1.fasta --frags bwa_mapping_sort.bam --changes --tracks --diploid --fix bases --Xmx30G --output assembly_Med2_Pil2 --outdir Pilon_round2 2>&1 \
| tee Pilon_round2.log
```
|Pilon results|
|-------------|
|Number of changes: 72839|

|file                     | format | type | num_seqs     | sum_len | min_len   | avg_len    | max_len    | Q1     | Q2     | Q3 | sum_gap       | N50 | N50_num | Q20(%) | Q30(%) | AvgQual | GC(%)|
|-------------------------|--------|------|--------------|---------|-----------|------------|------------|--------|--------|----|---------------|-----|----------|--------|--------|---------|------|
|assembly_Med2_Pil2.fasta | FASTA  | DNA     | 2,477 | 461,415,885     | 509 | 186,280.1 | 12,691,161 | 7,145 | 15,738 | 52,837       | 0 | 1,927,241      | 58      | 0      | 0       | 0 | 34.35|

|BUSCO Results with eudicots_odb10|
|---------------------------------|
|C:98.5%[S:91.9%,D:6.6%],F:0.6%,M:0.9%,n:2326|
```
# Repeat mapping and mark dups for a third round
```
|Mapping summary|
|---------------|
|442822944 + 0 in total (QC-passed reads + QC-failed reads)|
|441916774 + 0 primary|
|0 + 0 secondary|
|906170 + 0 supplementary|
|49494275 + 0 duplicates|
|49494275 + 0 primary duplicates|
|436444431 + 0 mapped (98.56% : N/A)|
|435538261 + 0 primary mapped (98.56% : N/A)|
|441916774 + 0 paired in sequencing|
|220958387 + 0 read1|
|220958387 + 0 read2|
|430095516 + 0 properly paired (97.33% : N/A)|
|434103492 + 0 with itself and mate mapped|
|1434769 + 0 singletons (0.32% : N/A)|
|3473102 + 0 with mate mapped to a different chr|
|2011763 + 0 with mate mapped to a different chr (mapQ>=5)|
```
pilon --genome Pilon_round2/assembly_Med2_Pil2.fasta --frags bwa_mapping_sort2.bam --changes --tracks --diploid --fix bases --Xmx30G --output assembly_Med2_Pil3 --outdir Pilon_round3 2>&1 \
| tee Pilon_round3.log
```
|Pilon results|
|-------------|
|Number of changes: 14893|

|file                                  | format | type | num_seqs     | sum_len | min_len | avg_len    | max_len    | Q1     | Q2     | Q3 | sum_gap       | N50 | N50_num | Q20(%) | Q30(%) | AvgQual | GC(%)|
|--------------------------------------|--------|------|--------------|---------|---------|------------|------------|--------|--------|----|-------------|-----|---------|--------|--------|---------|------|
|Pilon_round3/assembly_Med2_Pil3.fasta | FASTA  | DNA     | 2,477 | 461,410,503     | 509 | 186,278 | 12,690,874 | 7,145 | 15,738 | 52,839       | 0 | 1,927,215      | 58      | 0      | 0       | 0 | 34.35|

|BUSCO Results with eudicots_odb10|
|---------------------------------|
|C:98.5%[S:91.9%,D:6.6%],F:0.6%,M:0.9%,n:2326|

## Haplotig removal
```
assembly="path/to/assembly"
long_reads="path/to/cleaned/long/reads"
output_prefix="Npallida"
pd_path="/path/to/purge_dups"
minimap2 -t 30 -I 10G -x map-ont $assembly $long_reads \
| gzip -c - > ${output_prefix}.paf.gz
${pd_path}/bin/pbcstat ${output_prefix}.paf.gz
${pd_path}/bin/calcuts PB.stat > cutoffs 2>calcults.log
${pd_path}/bin/split_fa $assembly > ${assembly}.split
minimap2 -t 30 -xasm5 -DP ${assembly}.split ${assembly}.split \
| gzip -c - > ${assembly}.split.self.paf.gz
python3 /path/to/purge_dups/scripts/hist_plot.py -c cutoffs PB.stat PB.cov.png #Check that automatic cutoffs look right, otherwise input manually
${pd_path}/bin/calcuts -l 5 -m 85 -u 200 PB.stat > cutoffs_manual
${pd_path}/bin/purge_dups -2 -T cutoffs_manual -c PB.base.cov ${assembly}.split.self.paf.gz > dups.man.bed 2> purge_dups.man.log
${pd_path}/bin/get_seqs -p manual -e dups.man.bed $assembly

#Visualize haplotig removal results
minimap2 -t 30 -I 10G -x map-ont manual.purged.fa $long_reads \
| gzip -c - > purged_${output_prefix}.paf.gz
mkdir purged
${pd_path}/bin/pbcstat -O purged/ ${output_prefix}.paf.gz
${pd_path}/bin/calcuts purged/PB.stat > purged/cutoffs 2>purged/calcults.log
python3 /path/to/purge_dups/scripts/hist_plot.py -c purged/cutoffs purged/PB.stat purged/PB.cov.png #Verify that a single peak is present
```
|file             | format | type | num_seqs     | sum_len | min_len   | avg_len    | max_len     | Q1      | Q2      | Q3 | sum_gap       | N50 | N50_num | Q20(%) | Q30(%) | AvgQual | GC(%)|
|-----------------|--------|------|--------------|---------|-----------|------------|-------------|---------|---------|----|---------------|-----|---------------|--------|--------|---------|------|
|manual.purged.fa | FASTA  | DNA       | 561 | 397,432,193     | 579 | 708,435.3 | 12,690,874 | 52,987 | 159,821 | 733,989       | 0 | 2,340,970      | 43      | 0      | 0       | 0 | 34.25|

|BUSCO Results with eudicots_odb10|
|---------------------------------|
|C:98.4%[S:93.3%,D:5.1%],F:0.6%,M:1.0%,n:2326|
```
threads=10
short_reads='/path/to/cleaned_short_reads_?.fq'
assembly="/path/to/assembly"
kat comp -t 30 -o pe_vs_assembly $short_reads $assembly
```
The assembly was screened for adapters and contaminants from foreign organisms using NCBI's FCS tool (Version 0.5.0) in Galaxy. Six contigs identified as fungi were removed.
|file                   | format | type | num_seqs     | sum_len | min_len   | avg_len    | max_len       | Q1      | Q2      | Q3 | sum_gap       | N50 | N50_num | Q20(%) | Q30(%) | AvgQual | GC(%)|
|-----------------------|--------|------|--------------|---------|-----------|------------|---------------|---------|---------|----|---------------|-----|---------|--------|--------|---------|------|
|Npallida_FCScleaned.fa | FASTA  | DNA       | 555 | 397,173,975     | 579 | 715,628.8 | 12,690,874 | 54,726.5 | 169,188 | 735,514       | 0 | 2,340,970      | 43      | 0      | 0       | 0 | 34.25|

|BUSCO Results with viridiplantae_odb10|
|--------------------------------------|
|C:99.3%[S:97.9%,D:1.4%],F:0.0%,M:0.7%,n:425|

|BUSCO Results with eudicots_odb10|
|---------------------------------|
|C:98.4%[S:93.3%,D:5.1%],F:0.6%,M:1.0%,n:2326|

|BUSCO Results with fabales_odb10|
|--------------------------------|
|C:91.1%[S:80.0%,D:11.1%],F:0.8%,M:8.1%,n:5366|

## Hi-C Scaffolding
|file             | format | type | num_seqs     | sum_len | min_len     | avg_len    | max_len     | Q1       | Q2      | Q3 | sum_gap        | N50 | N50_num | Q20(%) | Q30(%) | AvgQual | GC(%)|
|-----------------|--------|------|--------------|---------|-------------|------------|-------------|----------|---------|----|----------------|-----|-----------|--------|--------|---------|------|
|ppa_v2.asm.fasta | FASTA  | DNA        | 78 | 403,751,145  | 50,543 | 5,176,296.7 | 40,758,994 | 69,068 | 99,705.5 | 253,194       | 0 | 26,166,578       | 7      | 0      | 0       | 0 | 34.25|
