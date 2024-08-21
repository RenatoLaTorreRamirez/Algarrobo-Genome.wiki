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



