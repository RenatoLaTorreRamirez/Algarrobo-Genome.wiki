## Data preparation
### Prosopis alba
```
wget -O Prosopis_alba.pep.gz https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/004/799/145/GCF_004799145.2_ASM479914v2/GCF_004799145.2_ASM479914v2_protein.faa.gz
wget -O Prosopis_alba.gff.gz https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/004/799/145/GCF_004799145.2_ASM479914v2/GCF_004799145.2_ASM479914v2_genomic.gff.gz
gunzip Prosopis_alba.pep.gz
gunzip Prosopis_alba.gff.gz
```
### Prosopis cineraria
```
wget -O Prosopis_cineraria.pep.gz https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/029/017/545/GCF_029017545.1_ASM2901754v1/GCF_029017545.1_ASM2901754v1_protein.faa.gz
wget -O Prosopis_cineraria.gff.gz https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/029/017/545/GCF_029017545.1_ASM2901754v1/GCF_029017545.1_ASM2901754v1_genomic.gff.gz
gunzip Prosopis_cineraria.pep.gz
gunzip Prosopis_cineraria.gff.gz
```
### Bauhinia variegata
```
wget -O Bauhinia_variegata.pep.gz https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/022/379/115/GCA_022379115.2_ASM2237911v2/GCA_022379115.2_ASM2237911v2_protein.faa.gz
wget -O Bauhinia_variegata.gff.gz https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/022/379/115/GCA_022379115.2_ASM2237911v2/GCA_022379115.2_ASM2237911v2_genomic.gff.gz
gunzip Bauhinia_variegata.pep.gz
gunzip Bauhinia_variegata.gff.gz
```

### Senna tora
```
wget -O Senna_tora.pep.gz  https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/014/851/425/GCA_014851425.1_ASM1485142v1/GCA_014851425.1_ASM1485142v1_protein.faa.gz
wget -O Senna_tora.gff.gz https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/014/851/425/GCA_014851425.1_ASM1485142v1/GCA_014851425.1_ASM1485142v1_genomic.gff.gz
gunzip Senna_tora.pep.gz
gunzip Senna_tora.gff.gz
```

### Glycine max
```
wget -O Glycine_max.pep.gz https://ftp.ebi.ac.uk/ensemblgenomes/pub/release-59/plants/fasta/glycine_max/pep/Glycine_max.Glycine_max_v2.1.pep.all.fa.gz
wget -O Glycine_max.gff.gz https://ftp.ebi.ac.uk/ensemblgenomes/pub/release-59/plants/gff3/glycine_max/Glycine_max.Glycine_max_v2.1.59.gff3.gz
gunzip Glycine_max.pep.gz
gunzip Glycine_max.gff.gz
```

### Medicago truncatula
```
wget -O Medicago_truncatula.pep.gz https://ftp.ebi.ac.uk/ensemblgenomes/pub/release-59/plants/fasta/medicago_truncatula/pep/Medicago_truncatula.MtrunA17r5.0_ANR.pep.all.fa.gz
wget -O Medicago_truncatula.gff.gz https://ftp.ebi.ac.uk/ensemblgenomes/pub/release-59/plants/gff3/medicago_truncatula/Medicago_truncatula.MtrunA17r5.0_ANR.59.gff3.gz
gunzip Medicago_truncatula.pep.gz
gunzip Medicago_truncatula.gff.gz
```

### Prunus persica
```
wget -O Prunus_persica.pep.gz https://ftp.ebi.ac.uk/ensemblgenomes/pub/release-59/plants/fasta/prunus_persica/pep/Prunus_persica.Prunus_persica_NCBIv2.pep.all.fa.gz
wget -O Prunus_persina.gff.gz https://ftp.ebi.ac.uk/ensemblgenomes/pub/release-59/plants/gff3/prunus_persica/Prunus_persica.Prunus_persica_NCBIv2.59.gff3.gz
gunzip Prunus_persica.pep.gz
gunzip Prunus_persica.gff.gz
```

### Vitis vinifera
```
wget -O Vitis_vinifera.pep.gz https://ftp.ebi.ac.uk/ensemblgenomes/pub/release-59/plants/fasta/vitis_vinifera/pep/Vitis_vinifera.PN40024.v4.pep.all.fa.gz
wget -O Vitis_vinifera.gff.gz https://ftp.ebi.ac.uk/ensemblgenomes/pub/release-59/plants/gff3/vitis_vinifera/Vitis_vinifera.PN40024.v4.59.gff3.gz
gunzip Vitis_vinifera.pep.gz
gunzip Vitis_vinifera.gff.gz
```

### For data from NCBI
```
pep_file="/path/to/protein_genomic"
gff_file="/path/to/gff"

grep -v "#" $gff_file | grep "protein_coding" | cut -f9 | sed 's/Name=/\t/' | cut -f2 | cut -d';' -f1 | grep -f - $gff_file > PCG_$gff_file

# Generate bed file for primary transcripts
python3 -m jcvi.formats.gff bed --type=mRNA --key=Parent --primary_only PCG_$gff_file -o PCG_${gff_file%gff}bed

# Catch protein sequences with bed names
cut -f4 PCG_${gff_file%gff}bed | grep -f - PCG_$gff_file | grep -P "\tCDS" | cut -f9 | sed 's/protein_id=/\t/' | cut -f2 | cut -d';' -f1 | sort | uniq | seqkit grep -f - $pep_file > PCG_${gff_file%gff}pep
```
### For data from Ensembl
```
pep_file="/path/to/protein_genomic"
gff_file="/path/to/gff"

grep -v "#" $gff_file | grep "protein_coding" | cut -f9 | sed 's/Name=/\t/' | cut -f2 | cut -d';' -f1 | grep -f - $gff_file > PCG_$gff_file

# Catch canonical transcripts (representatives)
grep -v "coding;transcript" PCG_$gff_file > PCG_${gff_file%.gff}canonical.gff

# Generate bed file with primary transcripts
python3 -m jcvi.formats.gff bed --type=mRNA --primary_only PCG_${gff_file%.gff}canonical.gff -o PCG_${gff_file%.gff}canonical.bed

# Catch peptide sequences with matching names in bed files
cut -f4 PCG_${gff_file%.gff}canonical.bed | sed 's/transcript://' | seqkit grep -f - $pep_file > PCG_${gff_file%gff}pep
```

### For Neltuma pallida
```
protein_file="/path/to/proteins"
transcript_file="/path/to/transcripts"
gff_file="/path/to/gff"

grep ">" $protein_file | cut -d' ' -f1 | sed 's/>//' > NP_transcript.names
cut -d'_' -f1,2 NP_transcript.names | sort | uniq > NP_genes.names
grep ">" $protein_files | sed 's/QI:/\t/' | cut -f2 | sed 's/|/\t/g' | paste NP_transcript.names - > NP_QImetrics.txt
while read gene; do grep $gene NP_QImetrics.txt | sort -k10,10 -rn | cut -f1 | head -n1 >> NP_longesttranscript.txt; done < NP_genes.names
seqkit grep -f NP_longesttranscript.txt $protein_file > PCG_${gff_file%gff}pep
seqkit grep -f NP_longesttranscript.txt $transcript_file > PCG_${gff_file%gff}dna
grep -f NP_longesttranscript.txt $gff_file > PCG_$gff_file
python3 -m jcvi.formats.gff bed --type=mRNA --primary_only PCG_$gff_file -o PCG_${gff_file%gff}bed
```

## Family gene inference
```
threads=30
orthofinder -t $threads -a $threads -f .
for SCgene in *.fa; do mafft --quiet SCgene > ${SCgene%.fa}.aligned.fa; done
for SCgene in *.aligned.fa; do seqkit fx2tab $SCgene | cut -f2 > ${SCgene%.fa}.seq.tab; done
seqkit fx2tab  `ls | head -n1` | cut -f1 > zHeaders.txt
paste *.seq.tab | sed 's/\t//g' | paste zHeaders.txt - | seqkit tab2fx > SCgenes.merged.fa
trimal -in SCgenes.merged.fa -out SCgenes.merged.trimed.fa -automated1
modeltest-ng -p 30 -d aa -i SCgenes.merged.trimed.fa -t ml
raxml-ng --msa SCgenes.merged.trimed.fa --model JTT+I+G4+F --prefix SCG3 --threads 30 --seed 1 --outgroup Vitis_vinifera
raxml-ng --all --msa SCgenes.merged.trimed.fa --model JTT+I+G4+F --prefix SCG --tree pars{10} --bs-trees 100 --threads $threads--seed 1 --outgroup Vitis_vinifera
orthofinder -t $threads -a $threads -s SCG.raxml.bestTree -f .
```
**Statistics overall:** 
|                  |   | 
|------------------|---|
|Number of species      | 9|
|Number of genes | 346668|
|Number of genes in orthogroups | 312730|
|Number of unassigned genes     | 33938|
|Percentage of genes in orthogroups     | 90.2|
|Percentage of unassigned genes | 9.8|
|Number of orthogroups  | 28037|
|Number of species-specific orthogroups | 7824|
|Number of genes in species-specific orthogroups | 39041|
|Percentage of genes in species-specific orthogroups    | 11.3|
|Mean orthogroup size   | 11.2|
|Median orthogroup size | 10.0|
|G50 (assigned genes)   | 15|
|G50 (all genes) | 14|
|O50 (assigned genes)   | 6146|
|O50 (all genes) | 7339|
|Number of orthogroups with all species present | 10363|
|Number of single-copy orthogroups      | 248|

** Statistics per species:**  
|       | Bauhinia_variegata     | Glycine_max    | Medicago_truncatula    | Neltuma_pallida | Prosopis_alba  | Prosopis_cineraria     | Prunus_persica | Senna_tora     | Vitis_vinifera|
|-------|------------------------|----------------|------------------------|-----------------|----------------|------------------------|----------------|--------------|---------------|
|Number of genes | 37677  | 55897  | 50444  | 22455  | 42275  | 30645  | 26873  | 45268  | 35134|
|Number of genes in orthogroups | 34715  | 49262  | 43964  | 21576  | 41229  | 29798  | 24328  | 36816  | 31042|
|Number of unassigned genes     | 2962   | 6635   | 6480   | 879    | 1046   | 847    | 2545   | 8452   | 4092|
|Percentage of genes in orthogroups     | 92.1   | 88.1   | 87.2   | 96.1   | 97.5   | 97.2   | 90.5   | 81.3   | 88.4|
|Percentage of unassigned genes | 7.9    | 11.9   | 12.8   | 3.9    | 2.5    | 2.8    | 9.5    | 18.7   | 11.6|
|Number of orthogroups containing species       | 16704  | 17884  | 17940  | 14546  | 16776  | 16274  | 15883  | 16455  | 16888|
|Percentage of orthogroups containing species   | 59.6   | 63.8   | 64.0   | 51.9   | 59.8   | 58.0   | 56.7   | 58.7   | 60.2|
|Number of species-specific orthogroups | 571    | 1301   | 1812   | 78     | 390    | 250    | 560    | 1506   | 1356|
|Number of genes in species-specific orthogroups | 2521   | 4109   | 10676  | 207    | 1867   | 999    | 2477   | 10009  | 6176|
|Percentage of genes in species-specific orthogroups    | 6.7    | 7.4    | 21.2   | 0.9    | 4.4    | 3.3    | 9.2    | 22.1   | 17.6|

Analyze the results using 3-Orthogroup_analysis.R  

## Gene family dynamics
```
# Filter orthogroups using 3-Orthogroup_analysis.R script.
threads=30
families="/path/to/filtered_families"
scg_tree="/path/to/single_copy_genes_tree"

make_ultrametric.py -r 125 $scg_tree
cafe5 -c 50 -i $families -t ${scg_tree}.ultrametric.tre
cafeplotter -i results/ -o cafeplotter_results --ignore_branch_length
```
IDs of nodes: (((Bauhinia_variegata<1>,((Medicago_truncatula<2>,Glycine_max<3>)<14>,(((Neltuma_pallida<4>,Prosopis_alba<5>)<17>,Prosopis_cineraria<6>)<16>,Senna_tora<7>)<15>)<13>)<12>,Prunus_persica<8>)<11>,Vitis_vinifera<9>)<10>  
|node ID: | 11 | 9 | 12 | 8 | 1 | 13 | 14 | 15 | 2 | 3 | 16 | 7 | 17 | 6 | 4 | 5 |
|---------|----|---|----|---|---|----|----|----|---|---|----|---|----|---|---|---|
|Average Expansion:     | -0.0284315 | -0.0555681 | -0.0368765 | -0.296588  | 0.176331 | -0.0144691 |   0.048981 | -0.103761    | -0.0323725 | 0.701216   | 0.0296701 | -0.160511   | -0.0029276 | 0.0184101  | -0.278009 | 0.448204|
|Expansion:     |34|1982|       409|1061|      4289|12|       1446|135|      1299|9191|     1137|861|      497|1468|      283|5939|
|Remain:        |17320|10753|   16338|9695|    11133|17475|   15369|15694|   12973|7803|    15806|12752|   16630|14725|   13305|11232|
|Decrease:      |408|5027|      1015|7006|     2340|275|      947|1933|      3490|768|      819|4149|      635|1569|      4174|591|
```
printf "Sp\tOG\tCopies\n"
for i in $(seq 2 18);
  do
  a=$(cut -f $i results/Base_count.tab | head -n1);
  b=$(cut -f $i results/Base_count.tab | sed '1d' | awk '$1 > 0' | wc -l);
  c=$(cut -f $i results/Base_count.tab | sed '1d' | awk '{s+=$1}END{print s}');
  printf "$a\t$b\t$c\n";
done
```
|Sp     | Filtered OGs | Filtered Copies|
|-------|--------|-------|
|Bauhinia_variegata<1>  | 15496  | 27682|
|Medicago_truncatula<2> | 14863  | 24588|
|Glycine_max<3> | 15333  | 37618|
|Neltuma_pallida<4>     | 13134  | 17987|
|Prosopis_alba<5>       | 14774  | 30886|
|Prosopis_cineraria<6>  | 14716  | 23304|
|Senna_tora<7>  | 13924  | 19599|
|Prunus_persica<8>      | 15785  | 19937|
|Vitis_vinifera<9>      | 17762  | 24723|
|<10>   | 17762  | 25710|
|<11>   | 17762  | 25205|
|<12>   | 16924  | 24550|
|<13>   | 16660  | 24293|
|<14>   | 15858  | 25163|
|<15>   | 15903  | 22450|
|<16>   | 15433  | 22977|
|<17>   | 15155  | 22925|

```
cafeplotter_output="/path/to/result_summary.tsv"
# Count changes significant at 0.05
printf "Sp\tSign\tSigExp\tSigCon\tExp\tCont\tNoChange\n"
while read line;
  do
  a=$(cat $cafeplotter_output | awk -v sp=$line '$2 == sp' | awk '$5 < 0.05' | wc -l); \
  b=$(cat $cafeplotter_output | awk -v sp=$line '$2 == sp' | awk '$5 < 0.05' | awk '$4 > 0' | wc -l); \
  c=$(cat $cafeplotter_output | awk -v sp=$line '$2 == sp' | awk '$5 < 0.05' | awk '$4 < 0' | wc -l); \
  d=$(cat $cafeplotter_output| awk -v sp=$line '$2 == sp' | awk '$4 > 0' | wc -l); \
  e=$(cat $cafeplotter_output | awk -v sp=$line '$2 == sp' | awk '$4 < 0' | wc -l); \
  f=$(cat $cafeplotter_output | awk -v sp=$line '$2 == sp' | awk '$4 == 0' | wc -l); \
  printf "$line\t$a\t$b\t$c\t$d\t$e\t$f\n"; \
done < <(cat $cafeplotter_output | sed '1d' | cut -f2 | sort | uniq)
```
|Sp     | Sig   | SigExp | SigCon | Exp    | Cont   | NoChange|
|-------|-------|--------|--------|--------|--------|--------|
|Bauhinia_variegata     | 165    | 129    | 36     | 394    | 516    | 764|
|Glycine_max    | 466    | 406    | 60 | 791 | 242    | 641|
|Medicago_truncatula    | 304    | 215    | 89     | 377    | 538    | 759|
|Neltuma_pallida | 1050   | 87     | 963    | 89     | 1074   | 511|
|Prosopis_alba  | 1257   | 1137   | 120    | 1146   | 131    | 397|
|Prosopis_cineraria     | 131    | 108    | 23     | 297    | 390    | 987|
|Prunus_persica | 68     | 51     | 17 | 161 | 1120   | 393|
|Senna_tora     | 281    | 79     | 202    | 170    | 847    | 657|
|Vitis_vinifera | 73     | 66     | 7 | 273 | 782    | 619|
|11     | 29     | 1      | 28     | 34 | 105 | 1535|
|12     | 32     | 13     | 19     | 247    | 79     | 1348|
|13     | 5      | 3      | 2      | 12 | 9   | 1653|
|14     | 185    | 163    | 22     | 346    | 213    | 1115|
|15     | 75     | 37     | 38     | 84 | 220 | 1370|
|16     | 179    | 154    | 25     | 311    | 115    | 1248|
|17     | 75     | 64     | 11     | 148    | 78     | 1448|

```
cd results
sed '1d' Base_branch_probabilities.tab | awk '$17 <= 0.05' | cut -f1 | grep -f - Base_change.tab | awk '$17 >= 0' | cut -f1 > 16SigExpanded.txt
sed '1d' Base_branch_probabilities.tab | awk '$18 <= 0.05' | cut -f1 | grep -f - Base_change.tab | awk '$18 < 0' | cut -f1 | grep -vf - 16SigExpanded.txt > 16Sig17noSigExpanded.txt
sed '1d' Base_branch_probabilities.tab | awk '$5 <= 0.05' | cut -f1 | grep -f - Base_change.tab | awk '$5 < 0' | cut -f1 | grep -vf - 16Sig17noSigExpanded.txt > 16Sig17noSigNpalnoSigExpanded.txt
sed '1d' Base_branch_probabilities.tab | awk '$18 <= 0.05' | cut -f1 | grep -f - Base_change.tab | awk '$18 >= 0' | cut -f1 > 17SigExpanded.txt
sed '1d' Base_branch_probabilities.tab | awk '$5 <= 0.05' | cut -f1 | grep -f - Base_change.tab | awk '$5 < 0' | cut -f1 | grep -vf - 17SigExpanded.txt > 17SigNpalnoSigExpanded.txt
sed '1d' Base_branch_probabilities.tab | awk '$5 <= 0.05' | cut -f1 | grep -f - Base_change.tab | awk '$5 >= 0' | cut -f1 > NpalSigExpanded.txt
sed '1d' Base_branch_probabilities.tab | awk '$6 <= 0.05' | cut -f1 | grep -f - Base_change.tab | awk '$6 >= 0' | cut -f1 > NalbSigExpanded.txt
sed '1d' Base_branch_probabilities.tab | awk '$7 <= 0.05' | cut -f1 | grep -f - Base_change.tab | awk '$7 >= 0' | cut -f1 > PcinSigExpanded.txt
cat 16Sig17noSigNpalnoSigExpanded.txt 17SigNpalnoSigExpanded.txt NpalSigExpanded.txt | sort | uniq > Prosopis_Expanded.txt

for i in {4..12}; do species=$(cut -f $i N0.tsv | head -n1); sed '1d' N0.tsv | cut -f1,$i | grep -Pv "\t$" > N0_${species}.txt; number=$(wc -l N0_${species}.txt | cut -d' ' -f1); printf "$species\t$number\n"; done
```
|Species  | OGs| Copies|
|---------|----|-------|
|Bauhinia_variegata     | 18095  | 34682|
|Glycine_max    | 19157  | 49239|
|Medicago_truncatula    | 19130  | 43912|
|Neltuma_pallida | 15396  | 21563|
|Prosopis_alba  | 17972  | 41219|
|Prosopis_cineraria     | 17426  | 29783|
|Prunus_persica | 17384  | 24275|
|Senna_tora     | 17454  | 36781|
|Vitis_vinifera | 19150  | 31000|
```
cat N0_Bauhinia_variegata.txt N0_Glycine_max.txt N0_Medicago_truncatula.txt N0_Prunus_persica.txt N0_Senna_tora.txt N0_Vitis_vinifera.txt | cut -f1 | sort | uniq | grep -v -f - N0_Neltuma_pallida.txt > N0_OtherAbsNpalPres.txt
```
Get OG and CAFE p values to paste to GFF
```
gff_file="/path/to/gff"

cut -f1 Prosopis_Expanded.txt | grep -f - N0.tsv | cut -f 7 | sed 's/, /\n/g' | cut -d'_' -f1,2 | awk 'NF' | grep -f - $gff_file | grep -P "\tmRNA\t" > Prosopis_Expanded_genes.gff
grep -f Prosopis_Expanded.txt N0.tsv | cut -f7 | sed 's/, /\n/g' > Prosopis_Expanded_gene_names.txt

while read line;
  do
  a=$(echo $line | cut -d'_' -f1,2 | grep -f - N0.tsv | cut -f1);
  b=$(grep $a Base_family_results.txt | cut -f2);
  c=$(grep $a Base_branch_probabilities.tab | cut -f7);
  d=$(grep $a Base_branch_probabilities.tab | cut -f6);
  e=$(grep $a Base_branch_probabilities.tab | cut -f5);
  f=$(grep $a Base_change.tab | cut -f7);
  g=$(grep $a Base_change.tab | cut -f6);
  h=$(grep $a Base_change.tab | cut -f5);
  printf "$line\t$a\t$b\t$c\t$d\t$e\t$f\t$g\t$h\n";
done < Prosopis_Expanded_gene_names.txt > Prosopis_Expanded_gene_info.txt
```
## Enrichment analysis
```
grep -f Npal_longesttranscript.txt $gff_file | grep -P "\tmRNA\t" | cut -f9 | grep "em_GOs=GO" | cut -d';' -f1 | sed 's/ID=//' > Allgene_name.txt
grep -f Npal_longesttranscript.txt $gff_file | grep -P "\tmRNA\t" | cut -f9 | grep "em_GOs=GO" | sed 's/em_GOs=GO/\tGO/' | cut -f2 | sed 's/,GO/, GO/g' | cut -d';' -f1 > Allgene_terms.txt
paste Allgene_name.txt Allgene_terms.txt > Allgene_nameterms.txt
cat NpalSigExpanded.txt | cut -f1 | grep -f - N0.tsv | cut -f 7 | sed 's/, /\n/g' | sort | grep -f - Allgene_nameterms.txt > Expanded_geneterms.txt

grep -f Prosopis_Expanded.txt N0.tsv | cut -f7 | sed 's/, /\n/g' | sort | grep -f - Allgene_nameterms.txt > Prosopis_Expanded_geneterms.txt

# In R, make the analysis using fisher exact test and weight01 algorithm with 4-TopGO_analysis.R
```
**Ontology: BP**  
'weight01' algorithm with the 'fisher' test  
2758 GO terms scored: 94 terms with p < 0.01  
|Annotation data| All Prosopis | Neltuma pallida |
|---------------|--------------|-----------------|
|Terms wih p < 0.01| 94| 48|
|Annotated genes| 11133| 11133|
|Significant genes| 349| 155|
|Min. no. of genes annotated to a GO| 10| 10|
|Nontrivial nodes| 929| 572|

**Ontology: MF**  
'weight01' algorithm with the 'fisher' test  
724 GO terms scored: 52 terms with p < 0.01  
|Annotation data| All Prosopis | Neltuma pallida |
|---------------|--------------|-----------------|
|Terms wih p < 0.01| 52| 28|
|Annotated genes| 9599| 9599|
|Significant genes| 316| 143|
|Min. no. of genes annotated to a GO| 10| 10|
|Nontrivial nodes| 290| 177|

**Ontology: CC**  
'weight01' algorithm with the 'fisher' test  
401 GO terms scored: 9 terms with p < 0.01  
|Annotation data| All Prosopis | Neltuma pallida |
|---------------|--------------|-----------------|
|Terms wih p < 0.01| 9| 8|
|Annotated genes| 10953| 10953|
|Significant genes| 308| 123
|Min. no. of genes annotated to a GO| 10| 10|
|Nontrivial nodes| 136| 96|

## Synteny Analysis
```
python3 -m jcvi.compara.catalog ortholog --dbtype=prot --cscore=0.9 PCG_Npal PCG_Npal --no_strip_names
python3 -m jcvi.compara.synteny depth --histogram PCG_Npal.PCG_Npal.lifted.anchors &> PCG_Npal.histo
```
**Genome PCG_Npal depths:**  
Depth 0: 5,464 of 22,455 (24.3%)  
Depth 1: 15,769 of 22,455 (70.2%)  
Depth 2: 1,109 of 22,455 (4.9%)  
Depth 3: 113 of 22,455 (0.5%)
```
python3 -m jcvi.compara.catalog ortholog --dbtype=prot --cscore=0.9 PCG_Npal PCG_Nalb --no_strip_names
python3 -m jcvi.compara.synteny depth --histogram PCG_Npal.PCG_Nalb.lifted.anchors &> PCG_Npal_PCG_Nalb.histo
```
**Genome PCG_Npal depths:**  
Depth 0: 1,893 of 22,455 (8.4%)  
Depth 1: 14,145 of 22,455 (63.0%)  
Depth 2: 5,827 of 22,455 (25.9%)  
Depth 3: 501 of 22,455 (2.2%)  
Depth 4: 81 of 22,455 (0.4%)  
Depth 5: 8 of 22,455 (0.0%)  
**Genome PCG_Nalb depths:**  
Depth 0: 13,864 of 42,275 (32.8%)  
Depth 1: 28,132 of 42,275 (66.5%)  
Depth 2: 279 of 42,275 (0.7%)  
**PCG_Npal vs PCG_Nalb syntenic depths**  
1:2 pattern
```
python3 -m jcvi.compara.catalog ortholog --dbtype=prot --cscore=0.9 PCG_Npal PCG_Pcin --no_strip_names
python3 -m jcvi.compara.synteny depth --histogram PCG_Npal.PCG_Pcin.lifted.anchors &> PCG_Npal_PCG_Pcin.histo
```
**Genome PCG_Npal depths:**  
Depth 0: 342 of 22,455 (1.5%)  
Depth 1: 19,285 of 22,455 (85.9%)  
Depth 2: 2,770 of 22,455 (12.3%)  
Depth 3: 58 of 22,455 (0.3%)  
**Genome PCG_Pcin depths:**  
Depth 0: 4,752 of 30,645 (15.5%)  
Depth 1: 23,523 of 30,645 (76.8%)  
Depth 2: 2,370 of 30,645 (7.7%)  
**PCG_Npal vs PCG_Pcin syntenic depths**  
1:2 pattern
```
sed -i 's/transcript://' PCG_Vvin_canonical.bed
sed -i 's/_t/_P/' PCG_Vvin_canonical.bed
python3 -m jcvi.compara.catalog ortholog --dbtype=prot --cscore=0.9 PCG_Npal PCG_Vvin_canonical --no_strip_names
python3 -m jcvi.compara.synteny depth --histogram PCG_Npal.PCG_Vvin_canonical.lifted.anchors &> PCG_Npal_PCG_Vvin.histo
python3 -m jcvi.compara.synteny screen --simple PCG_Npal.PCG_Vvin_canonical.anchors PCG_Npal.PCG_Vvin_canonical.anchors.new
```
**Genome PCG_Npal depths:**  
Depth 0: 3,127 of 22,455 (13.9%)  
Depth 1: 17,610 of 22,455 (78.4%)  
Depth 2: 1,648 of 22,455 (7.3%)  
Depth 3: 67 of 22,455 (0.3%)  
Depth 4: 3 of 22,455 (0.0%)  
**Genome PCG_Vvin_canonical depths:**  
Depth 0: 9,203 of 35,134 (26.2%)  
Depth 1: 7,396 of 35,134 (21.1%)  
Depth 2: 17,205 of 35,134 (49.0%)  
Depth 3: 1,127 of 35,134 (3.2%)  
Depth 4: 189 of 35,134 (0.5%)  
Depth 5: 14 of 35,134 (0.0%)  
**PCG_Npal vs PCG_Vvin_canonical syntenic depths**  
2:1 pattern
```
sed -i 's/transcript://' PCG_Mtru_canonical.bed
python3 -m jcvi.compara.catalog ortholog --dbtype=prot --cscore=0.9 PCG_Npal PCG_Mtru_canonical --no_strip_names
python3 -m jcvi.compara.synteny depth --histogram PCG_Npal.PCG_Mtru_canonical.lifted.anchors &> PCG_Npal_PCG_Mtru.histo
```
**Genome PCG_Npal depths:**  
Depth 0: 2,292 of 22,455 (10.2%)  
Depth 1: 7,174 of 22,455 (31.9%)  
Depth 2: 12,713 of 22,455 (56.6%)  
Depth 3: 276 of 22,455 (1.2%)  
**Genome PCG_Mtru_canonical depths:**  
Depth 0: 13,303 of 50,444 (26.4%)  
Depth 1: 13,386 of 50,444 (26.5%)  
Depth 2: 23,720 of 50,444 (47.0%)  
Depth 3: 35 of 50,444 (0.1%)  
**PCG_Npal vs PCG_Mtru_canonical syntenic depths**  
2:2 pattern
```
sed -i 's/transcript://' PCG_Gmax_canonical.bed
python3 -m jcvi.compara.catalog ortholog --dbtype=prot --cscore=0.9 PCG_Npal PCG_Gmax_canonical --no_strip_names
python3 -m jcvi.compara.synteny depth --histogram PCG_Npal.PCG_Gmax_canonical.lifted.anchors &> PCG_Npal_PCG_Gmax.histo
python3 -m jcvi.compara.synteny screen --simple PCG_Npal.PCG_Gmax_canonical.anchors PCG_Npal.PCG_Gmax_canonical.anchors.new
```
**Genome PCG_Npal depths:**  
Depth 0: 1,204 of 22,455 (5.4%)  
Depth 1: 851 of 22,455 (3.8%)  
Depth 2: 3,558 of 22,455 (15.8%)  
Depth 3: 3,277 of 22,455 (14.6%)  
Depth 4: 13,279 of 22,455 (59.1%)  
Depth 5: 216 of 22,455 (1.0%)  
Depth 6: 64 of 22,455 (0.3%)  
Depth 7: 0 of 22,455 (0.0%)  
Depth 8: 6 of 22,455 (0.0%)  
**Genome PCG_Gmax_canonical depths:**  
Depth 0: 5,177 of 55,897 (9.3%)  
Depth 1: 10,771 of 55,897 (19.3%)  
Depth 2: 39,685 of 55,897 (71.0%)  
Depth 3: 258 of 55,897 (0.5%)  
Depth 4: 6 of 55,897 (0.0%)  
**PCG_Npal vs PCG_Gmax_canonical syntenic depths**  
2:4 pattern
```
python3 -m jcvi.compara.catalog ortholog --dbtype=prot --cscore=0.9 PCG_Vvin_canonical PCG_Gmax_canonical --no_strip_names
python3 -m jcvi.compara.synteny screen --simple PCG_Vvin_canonical.PCG_Gmax_canonical.anchors PCG_Vvin_canonical.PCG_Gmax_canonical.anchors.new
```
Colour the different links between chromosomes by adding at the start of the lines of anchors.simple a code based on the gene name and chromosome.  
Define colors based on viridis palette.
```
nano Colors.txt # Copy the following
```
Chr1,#fde725  
Chr2,#cde11d  
Chr3,#98d83e  
Chr4,#67cc5c  
Chr5,#40bd72  
Chr6,#25ac82  
Chr7,#1f998a  
Chr8,#24878e  
Chr9,#2b748e  
Chr10,#34618d  
Chr11,#34618d  
Chr12,#453581  
Chr13,#481c6e  
Chr14,#440154
```
sed -i 's/,/\t/' Colors.txt
while read line;
do
  DUM=$(echo $line | cut -d' ' -f1 | grep -f - PCG_Npal.bed | cut -f1 | grep -w -f - Colors.txt | cut -f2);
  echo $line | sed 's/^/'"$DUM"'*/';
done < PCG_Npal.PCG_Vvin_canonical.anchors.simple >> PCG_Npal.PCG_Vvin_canonical.anchors.simple.col

while read line;
do
  DUM=$(echo $line | cut -d' ' -f1 | grep -f - PCG_Npal.bed | cut -f1 | grep -w -f - Colors.txt | cut -f2);
  echo $line | sed 's/^/'"$DUM"'*/';
done < PCG_Npal.PCG_Gmax_canonical.anchors.simple >> PCG_Npal.PCG_Gmax_canonical.anchors.simple.col
```
Create seqids and layout files, chromosomes were rearranged based on visual inspection
```
nano seqids_Vvin.Npal.Gmax.col.txt
```
7,8,10,13,14,16,17,18,4,5,12,19,6,2,3,1,9,11,15  
Chr1,Chr2,Chr3,Chr4,Chr5,Chr6,Chr7,Chr8,Chr9,Chr10,Chr11,Chr12,Chr13,Chr14  
3,10,19,16,4,6,12,14,2,11,13,8,5,20,17,1,15,18,9,7  
```
nano layout_Vvin.Npal.Gmax.col.txt
```
'# y, xstart, xend, rotation, color, label, va,  bed  
 .9,     .1,    .8,       0,      , Vitis vinifera, top, PCG_Vvin_canonical.bed  
 .5,     .1,    .8,       0,      , Neltuma pallida, top, PCG_Npal.bed  
 .1,     .1,    .8,       0,      , Glycine max, bottom, PCG_Gmax_canonical.bed  
'# edges  
e, 0, 1, PCG_Npal.PCG_Vvin_canonical.anchors.simple.col  
e, 1, 2, PCG_Npal.PCG_Gmax_canonical.anchors.simple.col
```
python3 -m jcvi.graphics.karyotype seqids_Vvin.Npal.Gmax.col.txt layout_Vvin.Npal.Gmax.col.txt --figsize=32x9 -o Karyotype_Vvin.Npal.Gmax.col.pdf --nocircles
```
### Genome Statistics
```
gff_file="/path/to/gff"
grep -P "\tmaker\t" $gff_file | grep -P "^Chr" > ${gff_file%.gff}_Chr.gff
grep -P "\tmaker\t" $gff_file | grep -v -P "^Chr" > ${gff_file%.gff}_scf.gff
genestats.sh ${gff_file%.gff}_Chr.gff > ${gff_file%.gff}_Chr.stats
genestats.sh ${gff_file%.gff}_scf.gff > ${gff_file%.gff}_scf.stats
cat ${gff_file%.gff}_Chr.stats ${gff_file%.gff}_scf.stats > ${gff_file%.gff}_All.stats
segment="Chr scf All"

printf "Segment\tLength\tGene_number\tAvg_Gene_length\tTranscript_number\tAvg_transcript_length\tAvg_CDS_length\tAvg_exon_number\tAvg_exon_length\tAvg_intron_length\n"
for segment in $segment; do
if [ "$segment" == "All" ]; then
Length=$(grep -P "\tcontig\t" $gff_file | awk '{print $5-$4+1}' | awk '{s+=$0} END {print s}'); 
Avg_Gene_length=$(grep -P "\tgene\t" $gff_file | awk '{print $5-$4+1}' | awk '{s+=$0} END {print s/NR}'); else
Length=$(grep -P "\tcontig\t" $gff_file | grep -P "^$segment" - | awk '{print $5-$4+1}' | awk '{s+=$0} END {print s}');
Avg_Gene_length=$(grep -P "\tgene\t" $gff_file | grep -P "^$segment" | awk '{print $5-$4+1}' | awk '{s+=$0} END {print s/NR}'); fi
Gene_number=$(cut -f1 ${gff_file%.gff}_${segment}.stats | cut -d'_' -f1,2 | sort | uniq | wc -l)
Transcript_number=$(cut -f1 ${gff_file%.gff}_${segment}.stats | sort | uniq | wc -l)
Avg_transcript_length=$(cut -f2 ${gff_file%.gff}_${segment}.stats | awk '{s+=$0} END {print s/NR}')
Avg_CDS_length=$(cut -f8 ${gff_file%.gff}_${segment}.stats | awk '{s+=$0} END {print s/NR}')
Avg_exon_number=$(cut -f3 ${gff_file%.gff}_${segment}.stats | awk '{s+=$0} END {print s/NR}')
Avg_exon_length=$(awk '$3>0' ${gff_file%.gff}_${segment}.stats | awk '{print $4/$3}' | awk '{s+=$0} END {print s/NR}')
Avg_intron_length=$(awk '$5>0' ${gff_file%.gff}_${segment}.stats | awk '{print $6/$5}' | awk '{s+=$0} END {print s/NR}')
printf "$segment\t$Length\t$Gene_number\t$Avg_Gene_length\t$Transcript_number\t$Avg_transcript_length\t$Avg_CDS_length\t$Avg_exon_number\t$Avg_exon_length\t$Avg_intron_length\n"; done

```
|Segment | Length | Gene_number  | Avg_Gene_length | Transcript_number      | Avg_transcript_length | Avg_CDS_length  | Avg_exon_number | Avg_exon_length | Avg_intron_length|
|--------|--------|--------|--------|------------------------|-----------------------|-------------------|-----------------|-----------------|------------------|
|Chr    | 394713541      | 22164 | 3786.37 | 24337  | 3916.81 | 1223.69 | 6.14328 | 397.593 | 506.331|
|scf    | 9206847 | 291  | 3322.19 | 320   | 3381   | 1066.87 | 4.98125 | 343.719 | 600.075|
|All    | 403920388      | 22455 | 3780.35 | 24657  | 3909.86 | 1221.65 | 6.1282 | 396.894 | 507.558|

BUSCO of all species
```
busco -i GCF_004799145.1.Nalb.fna -o Nalb_busco -m genome -c 20 --lineage embryophyta_odb10
busco -i GCA_014851425.1.Stor.fna -o Stor_busco -m genome -c 20 --lineage embryophyta_odb10
busco -i GCA_022379115.2.Bvar.fna -o Bvar_busco -m genome -c 20 --lineage embryophyta_odb10
busco -i Glycine_max.Glycine_max_v2.1.dna.toplevel.fa -o Gmax_busco -m genome -c 20 --lineage embryophyta_odb10
busco -i Medicago_truncatula.MedtrA17_4.0.dna.toplevel.fa -o Mtru_busco -m genome -c 20 --lineage embryophyta_odb10
busco -i Prunus_persica.Prunus_persica_NCBIv2.dna.toplevel.fa -o Pper_busco -m genome -c 20 --lineage embryophyta_odb10
busco -i Vitis_vinifera.PN40024.v4.dna.toplevel.fa -o Vvin_busco -m genome -c 20 --lineage embryophyta_odb10
busco -i ppa_v1.asm.fasta -o Npal_busco -m genome -c 20 --lineage embryophyta_odb10
busco -i GCA_029017545.1.Pcin.fna -o Pcin_busco -m genome -c 20 --lineage embryophyta_odb10

```
Bed for circos (also Chr bed (no scaffold) and GC in 10kb windows)
```
grep -P "\tgene\t" $gff_file | cut -f1,4,5,9 | sed 's/;/\t/' | cut -f1-4 | sed 's/ID=//' | awk '{print $1 "\t" $2-1 "\t" $3 "\t" $4}' > Gene.bed
cut -f1,4,5,9 05_full_out/ppa_v1.asm.full_mask.gff3 | sed 's/Target=//' | sed 's/ /_/g' | awk '{print $1 "\t" $2-1 "\t" $3 "\t" $4}' > Repeats.bed
```
