#Download genome sequences and GFF files
```
threads=30
orthofinder -t $threads -a $threads -f .
for SCgene in *.fa; do mafft --quiet SCgene > ${SCgene%.fa}.aligned.fa; done
for SCgene in *.aligned.fa; do seqkit fx2tab $SCgene | cut -f2 > ${SCgene%.fa}.seq.tab; done
seqkit fx2tab <(ls *.aligned.fa | head -n1) | cut -f1 > Headers.txt
paste *.seq.tab | sed 's/\t//g' > Pasted_seqs.txt
paste Headers.txt Pasted_seqs.txt | seqkit tab2fx > SCgenes.merged.fa
trimal -in SCgenes.merged.fa -out SCgenes.merged.trimed.fa -automated1

#Use modeltest-ng

raxml-ng --msa SCgenes.merged.trimed.fa --model XXXX --prefix SCG3 --threads $threads --seed 1 --outgroup Vitis_vinifera
```

