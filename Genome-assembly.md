#### Connect to the server using ssh
```
<user>@38.43.142.252
```

#### Prepare long reads
```
libs_path="path/to/libraries/directories"
fastq_output="path/to/fastq/output"
threads=5

guppy_basecaller --recursive -i $libs_path -s $fastq_output --config dna_r9.4.1_450bps_sup.cfg --trim_strategy dna --device 'auto' &> guppy_stdout.out
porechop-runner.py -i $fastq_output -o ${fastq_output%.fastq}_porechop.fastq -t $threads
NanoFilt -q 9 -l 10000 ${fastq_output%.fastq}_porechop.fastq > ${fastq_output%.fastq}_porechop_nanofilt_q9_l10k.fastq

centrifuge-download -o taxonomy taxonomy
centrifuge-download -o library -m -d "nt-nonredundant" refseq > seqid2taxid.map
cat library/*/*.fna > input-sequences.fna

```
#### Prepare short reads
```
threads=5
reads1="path/to/reads_1_file"
reads2="path/to/reads_2_file"
AdapterRemoval --file1 $reads1 --file2 $reads2 --adapter1 AGATCGGAAGAGCACACGTCTGAACTCCAGTCAC --adapter2 AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT --minquality 30 --minlength 100 --trimns --trimqualities --threads $threads 2> adap_rem.log
mkdir -p kraken_filter
kraken2 --paired --db /path/to/Kraken_plusPF_database_dir --threads $threads --minimum-base-quality 20 --report kraken_filter/short_reads_kraken.report --confidence 0.05 --minimum-hit-groups 4 --unclassified-out kraken_filter/short_reads_kraken_unc.fastq --output kraken_filter/short_reads_kraken.output $adapter_removal_output_1 $adapter_removal_output_2 | tee -a kraken_filter/short_reads_kraken.log
```

#### Genome assembly
```
threads=5
reads1_cleaned="path/to/reads_1_cleaned_file"
reads2_cleaned="path/to/reads_2_cleaned_file"
long_reads_cleaned="parh/to/long_reads_cleaned_file"

flye --nano-hq $long_reads --out-dir Assembly --threads $threads -i 0

medaka_consensus -d Assembly/assembly.fasta -l $long_reads_cleaned -m r941_min_sup_g507 -o Med_output_r1 -t $threads
medaka_consensus -d Med_output_r1/assembly_Med1.fasta -l $long_reads_cleaned -m r941_min_sup_g507 -o Med_output_r2 -t $threads

bwa index Med_output_r2/assembly_Med2.fasta
bwa mem -t $threads Med_output_r2/assembly_Med2.fasta $reads1_cleaned $reads2_cleaned | samtools sort -@ $threads -o bwa_mapping_sort.bam
samtools index bwa_mapping_sort.bam



```


The assembly follows a hybrid strategy, first creating a draft assembly using long-read data, then polishing with both long-read and short-read data, and removal of haplotigs using long-read data again.
Reads need to be processed before being assembled. For the long-read data, the default basecalling depends on the sequencing kit. There are three basecalling algorithms, fast, hac (high accuracy) and sup (super accurate). For the LSK-SQK110 used for our data, the default is HAC, we need to basecall the data again with Guppy (now Dorado maybe).

`guppy_basecaller --recursive --input_path fast5_path --save_path fastq_path --config dna_r9.4.1_450bps_sup.cfg --records_per_fastq 0 --trim_strategy dna --disable_trim_barcodes --compress_fastq --calib_detect --device 'auto' &> stdout.txt`

For short read data, we check the quality and remove adapters. This may not be necessary if the fragment sizes are long enough, but it doesn't hurt to try. You can use your software of preference, whether Trimmomatic, fastp, or cutadapt. Also, after a given depth, additional data may only serve to increase the runtime, so its a good idea to subsample the data to a, say 50X or 60X depth.

¿But how do we know the depth without a good estimation of the genome size? We can obtain estimations about the size, heterozygosity and repetitive content using short-read data doing a genomic profiling. For this we are using KAT.

`kat hist -t 5 -o kat_hist Short_read_?.fastq.gz`
`kat plot spectra-hist -x 300 -o kat_hist.png kat_hist`

Describe the plot
We can detect contamination with GC bias

`kat gcp -t 50 -o kat_gcp 'Short_read_?.fastq.gz'`

Generate spectra plot

`kat plot spectra-mx -i -o kat_plot_spectramx kat_comp-main.mx`

Although this process gives us a genome size estimation, there is another way performing a genome model, first we need another kmer histogram.

`kmc -k21 -t90 -m500 -ci1 -cs10000 @FILES kmcdb tmp`
`kmc_tools transform kmcdb histogram kmcdb_k21.hist -cx 10000`

For the genome model we would need to estimate the ploidy, if we don't have that data from beforehand. We will use smudgeplot.
Choose automatically lowe and upper coverage thresholds

`L=$(smudgeplot.py cutoff kmcdb_k21.hist L)`
`U=$(smudgeplot.py cutoff kmcdb_k21.hist U)`

Extract kmers in the coverage range

`kmc_dump kmcdb_k21.hist -ci"$L" -cx"$U" dump -o kmcdb_L"$L"_U"$U".dump`
`kmc_tools transform kmcdb -ci"$L" -cx"$U" dump -s kmcdb_L"$L"_U"$U".dump`

Then to compute the set of kmer pairs and obtain the smudgeplot

`smudgeplot.py hetkmers -o kmcdb_L"$L"_U"$U" < kmcdb_L"$L"_U"$U".dump`
`smudgeplot.py plot kmcdb_L"$L"_U"$U"_coverages.tsv`

With this ploidy information we can submit the kmer histogram to Smudgeplot and characterize the genome based on kmers.
Describe how to submit data to GenomeScope.

We are going to assemble with Flye, which does not require cutting extremes, but a good filter is discarding reads shorted than 10 kb.

`seqkit seq -m 10000 Raw_reads.fastq > Filtered_reads.fastq`

`flye --nano-hq Filtered_reads.fastq --out_dir HQ_10k --threads 5 --iterations 0`