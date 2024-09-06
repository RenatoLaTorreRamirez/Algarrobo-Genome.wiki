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

grep -v "#" $gff_file \
| grep "protein_coding" \
| cut -f9 \
| sed 's/Name=/\t/' \
| cut -f2 \
| cut -d';' -f1 \
| grep -f - $gff_file > PCG_$gff_file

# Generate bed file for primary transcripts
python3 -m jcvi.formats.gff bed --type=mRNA --key=Parent --primary_only PCG_$gff_file -o PCG_${gff_file%gff}bed

# Catch protein sequences with bed names
cut -f4 PCG_${gff_file%gff}bed \
| grep -f - PCG_$gff_file \
| grep -P "\tCDS" \
| cut -f9 \
| sed 's/protein_id=/\t/' \
| cut -f2 \
| cut -d';' -f1 \
| sort \
| uniq \
| seqkit grep -f - $pep_file > PCG_${gff_file%gff}pep
```
### For data from Ensembl
```
pep_file="/path/to/protein_genomic"
gff_file="/path/to/gff"

grep -v "#" $gff_file \
| grep "protein_coding" \
| cut -f9 \
| sed 's/Name=/\t/' \
| cut -f2 \
| cut -d';' -f1 \
| grep -f - $gff_file > PCG_$gff_file

# Catch canonical transcripts (representatives)
grep -v "coding;transcript" PCG_$gff_file > PCG_${gff_file%.gff}canonical.gff

# Generate bed file with primary transcripts
python3 -m jcvi.formats.gff bed --type=mRNA --primary_only PCG_${gff_file%.gff}canonical.gff -o PCG_${gff_file%.gff}canonical.bed

# Catch peptide sequences with matching names in bed files
cut -f4 PCG_${gff_file%.gff}canonical.bed \
| sed 's/transcript://' \
| seqkit grep -f - $pep_file > PCG_${gff_file%gff}pep
```

### For Neltuma pallida
```
protein_file="/path/to/proteins"
transcript_file="/path/to/transcripts"
gff_file="/path/to/gff"

grep ">" $protein_file \
| cut -d' ' -f1 \
| sed 's/>//' > NP_transcript.names
cut -d'_' -f1,2 NP_transcript.names \
| sort \
| uniq > NP_genes.names
grep ">" $protein_file \
| sed 's/QI:/\t/' \
| cut -f2 \
| sed 's/|/\t/g' \
| paste NP_transcript.names - > NP_QImetrics.txt
while read gene; do
  grep $gene NP_QImetrics.txt \
  | sort -k10,10 -rn \
  | cut -f1 \
  | head -n1 >> NP_longesttranscript.txt;
  echo $gene;
done < NP_genes.names
seqkit grep -f NP_longesttranscript.txt $protein_file > PCG_${gff_file%gff}pep
seqkit grep -f NP_longesttranscript.txt $transcript_file > PCG_${gff_file%gff}dna
grep -f NP_longesttranscript.txt $gff_file > PCG_$gff_file
python3 -m jcvi.formats.gff bed --type=mRNA --primary_only PCG_$gff_file -o PCG_${gff_file%gff}bed
```

## Family gene inference
```
threads=30
orthofinder -t $threads -a $threads -f .ls
for SCgene in *.fa; do mafft --quiet $SCgene > ${SCgene%.fa}.aligned.fa; done
for SCgene in *.aligned.fa; do seqkit fx2tab $SCgene \
| cut -f2 > ${SCgene%.fa}.seq.tab; done
seqkit fx2tab  `ls | head -n1` \
| cut -f1 > zHeaders.txt
paste *.seq.tab \
| sed 's/\t//g' \
| paste zHeaders.txt - \
| seqkit tab2fx > SCgenes.merged.fa
trimal -in SCgenes.merged.fa -out SCgenes.merged.trimed.fa -automated1
modeltest-ng -p 30 -d aa -i SCgenes.merged.trimed.fa -t ml
raxml-ng --all --msa SCgenes.merged.trimed.fa --model JTT+I+G4+F --prefix SCG --threads 30 --seed 1 --tree pars{10} --bs-trees 100 --outgroup Vitis_vinifera
orthofinder -t $threads -a $threads -s SCG.raxml.bestTree -f .
```
**Statistics overall:** 
|                  |   | 
|------------------|---|
|Number of species      | 9|
|Number of genes | 346622|
|Number of genes in orthogroups | 312688|
|Number of unassigned genes     | 33934|
|Percentage of genes in orthogroups     | 90.2|
|Percentage of unassigned genes | 9.8|
|Number of orthogroups  | 28031|
|Number of species-specific orthogroups | 7819|
|Number of genes in species-specific orthogroups | 39020|
|Percentage of genes in species-specific orthogroups    | 11.3|
|Mean orthogroup size   | 11.2|
|Median orthogroup size | 10.0|
|G50 (assigned genes)   | 15|
|G50 (all genes) | 14|
|O50 (assigned genes)   | 6144|
|O50 (all genes) | 7337|
|Number of orthogroups with all species present | 10362|
|Number of single-copy orthogroups      | 247|

** Statistics per species:**  
|       |Bauhinia_variegata|Glycine_max|Medicago_truncatula|Neltuma_alba|Neltuma_pallida|Prosopis_cineraria|Prunus_persica|Senna_tora|Vitis_vinifera|
|-------|------------------------|----------------|------------------------|-----------------|----------------|------------------------|----------------|--------------|---------------|
|Number of genes|37677|55897|50444|42275|22409|30645|26873|45268|35134|
|Number of genes in orthogroups|34715|49267|43961|41229|21534|29797|24328|36816|31041|
|Number of unassigned genes|2962|6630|6483|1046|875|848|2545|8452|4093|
|Percentage of genes in orthogroups|92.1|88.1|87.1|97.5|96.1|97.2|90.5|81.3|88.4|
|Percentage of unassigned genes|7.9|11.9|12.9|2.5|3.9|2.8|9.5|18.7|11.6|
|Number of orthogroups containing species|16704|17884|17940|16776|14532|16271|15883|16453|16887|
|Percentage of orthogroups containing species|59.6|63.8|64.0|59.8|51.8|58.0|56.7|58.7|60.2|
|Number of species-specific orthogroups|571|1301|1813|390|73|250|560|1506|1355|
|Number of genes in species-specific orthogroups|2521|4109|10678|1867|188|999|2477|10009|6172|
|Percentage of genes in species-specific orthogroups|6.7|7.4|21.2|4.4|0.8|3.3|9.2|22.1|17.6|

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
IDs of nodes:(((Bauhinia_variegata<1>,((Medicago_truncatula<2>,Glycine_max<3>)<14>,(((Neltuma_alba<4>,Neltuma_pallida<5>)<17>,Prosopis_cineraria<6>)<16>,Senna_tora<7>)<15>)<13>)<12>,Prunus_persica<8>)<11>,Vitis_vinifera<9>)<10>  
|node ID|11|9|12|8|1|13|14|15|2|3|16|7|17|6|4|5|
|---------|----|---|----|---|---|----|----|----|---|---|----|---|----|---|---|---|
|Average Expansion|-0.0281547|-0.0555211|-0.0367138|-0.296019|0.175742|-0.0146405|0.0492708|-0.10406|-0.0325469|0.70263|0.0296751|-0.160989|-0.00242131|0.0184695|0.447998|-0.278507|
|Expansion|33|1997|410|1071|4282|12|1442|132|1295|9204|1137|859|502|1468|5941|279|
|Remain|17321|10735|16340|9686|11137|17470|15373|15694|12966|7795|15807|12751|16623|14723|11234|13314|
|Decrease|405|5027|1009|7002|2340|277|944|1933|3498|760|815|4149|634|1568|584|4166|
```
printf "Sp\tOG\tCopies\n"
for i in $(seq 2 18); do
  a=$(cut -f $i results/Base_count.tab | head -n1);
  b=$(cut -f $i results/Base_count.tab | sed '1d' | awk '$1 > 0' | wc -l);
  c=$(cut -f $i results/Base_count.tab | sed '1d' | awk '{s+=$1}END{print s}');
  printf "$a\t$b\t$c\n";
done
```
|Sp     | Filtered OGs | Filtered Copies|
|-------|--------|-------|
|Bauhinia_variegata<1>|15490|27652|
|Medicago_truncatula<2>|14855|24568|
|Glycine_max<3>|15343|37624|
|Neltuma_alba<4>|14779|30863|
|Neltuma_pallida<5>|13126|17961|
|Prosopis_cineraria<6>|14715|23278|
|Senna_tora<7>|13925|19564|
|Prunus_persica<8>|15783|19926|
|Vitis_vinifera<9>|17759|24697|
|<10>|17759|25683|
|<11>|17759|25183|
|<12>|16927|24531|
|<13>|16661|24271|
|<14>|15858|25146|
|<15>|15905|22423|
|<16>|15436|22950|
|<17>|15156|22907|
```
cafeplotter_output="/path/to/result_summary.tsv"
# Count changes significant at 0.05
printf "Sp\tSign\tSigExp\tSigCon\tExp\tCont\tNoChange\n"
while read line; do
  a=$(cat $cafeplotter_output | awk -v sp=$line '$2 == sp' | awk '$5 < 0.05' | wc -l);
  b=$(cat $cafeplotter_output | awk -v sp=$line '$2 == sp' | awk '$5 < 0.05' | awk '$4 > 0' | wc -l);
  c=$(cat $cafeplotter_output | awk -v sp=$line '$2 == sp' | awk '$5 < 0.05' | awk '$4 < 0' | wc -l);
  printf "$line\t$a\t$b\t$c\n";
done < <(cat $cafeplotter_output | sed '1d' | cut -f2 | sort | uniq)
```
|Sp     | Sig   | SigExp | SigCon |
|-------|-------|--------|--------|
|Bauhinia_variegata|186|130|56|
|Glycine_max|480|420|60|
|Medicago_truncatula|308|219|89|
|Neltuma_alba|1269|1154|115|
|Neltuma_pallida|1065|83|982|
|Prosopis_cineraria|132|109|23|
|Prunus_persica|69|51|18|
|Senna_tora|278|79|199|
|Vitis_vinifera|72|65|7|
|11|30|1|29|
|12|31|13|18|
|13|6|3|3|
|14|178|160|18|
|15|77|37|40|
|16|182|156|26|
|17|75|65|10|

```
cd results
sed '1d' Base_branch_probabilities.tab \
| awk '$17 <= 0.05' \
| cut -f1 \
| grep -f - Base_change.tab \
| awk '$17 >= 0' \
| cut -f1 > 16SigExpanded.txt
sed '1d' Base_branch_probabilities.tab \
| awk '$18 <= 0.05' \
| cut -f1 \
| grep -f - Base_change.tab \
| awk '$18 < 0' \
| cut -f1 \
| grep -vf - 16SigExpanded.txt > 16Sig17noSigExpanded.txt
sed '1d' Base_branch_probabilities.tab \
| awk '$5 <= 0.05' \
| cut -f1 \
| grep -f - Base_change.tab \
| awk '$5 < 0' \
| cut -f1 \
| grep -vf - 16Sig17noSigExpanded.txt > 16Sig17noSigNpalnoSigExpanded.txt
sed '1d' Base_branch_probabilities.tab \
| awk '$18 <= 0.05' \
| cut -f1 \
| grep -f - Base_change.tab \
| awk '$18 >= 0' \
| cut -f1 > 17SigExpanded.txt
sed '1d' Base_branch_probabilities.tab \
| awk '$6 <= 0.05' \
| cut -f1 \
| grep -f - Base_change.tab \
| awk '$6 < 0' \
| cut -f1 \
| grep -vf - 17SigExpanded.txt > 17SigNpalnoSigExpanded.txt
sed '1d' Base_branch_probabilities.tab \
| awk '$6 <= 0.05' \
| cut -f1 \
| grep -f - Base_change.tab \
| awk '$6 >= 0' \
| cut -f1 > NpalSigExpanded.txt
sed '1d' Base_branch_probabilities.tab \
| awk '$5 <= 0.05' \
| cut -f1 \
| grep -f - Base_change.tab \
| awk '$5 >= 0' \
| cut -f1 > NalbSigExpanded.txt
sed '1d' Base_branch_probabilities.tab \
| awk '$7 <= 0.05' \
| cut -f1 \
| grep -f - Base_change.tab \
| awk '$7 >= 0' \
| cut -f1 > PcinSigExpanded.txt
cat 16Sig17noSigNpalnoSigExpanded.txt 17SigNpalnoSigExpanded.txt NpalSigExpanded.txt \
| sort \
| uniq > Prosopis_Expanded.txt

for i in {4..12}; do
  species=$(cut -f $i N0.tsv | head -n1);
  sed '1d' N0.tsv \
  | cut -f1,$i \
  | grep -Pv "\t$" > N0_${species}.txt;
  number=$(wc -l N0_${species}.txt | cut -d' ' -f1);
  copies=$(cut -f2 N0_${species}.txt | sed 's/, /\n/g' | sort | uniq | wc -l);
  printf "$species\t$number\t$copies\n";
done
```
|Species  | OGs| Copies|
|---------|----|-------|
|Bauhinia_variegata|18095|34684|
|Glycine_max|19171|49245|
|Medicago_truncatula|19126|43916|
|Neltuma_alba|17981|41222|
|Neltuma_pallida|15380|21521|
|Prosopis_cineraria|17428|29782|
|Prunus_persica|17385|24267|
|Senna_tora|17458|36773|
|Vitis_vinifera|19147|30995|
```
cat N0_Bauhinia_variegata.txt N0_Glycine_max.txt N0_Medicago_truncatula.txt N0_Prunus_persica.txt N0_Senna_tora.txt N0_Vitis_vinifera.txt \
| cut -f1 \
| sort \
| uniq \
| grep -v -f - N0_Neltuma_pallida.txt > N0_OtherAbsNpalPres.txt
```
Get OG and CAFE p values to paste to GFF
```
gff_file="/path/to/gff"

cut -f1 Prosopis_Expanded.txt \
| grep -f - N0.tsv \
| cut -f 8 \
| sed 's/, /\n/g' \
| cut -d'_' -f1,2 \
| awk 'NF' \
| grep -f - $gff_file \
| grep -P "\tmRNA\t" > Prosopis_Expanded_genes.gff
grep -f Prosopis_Expanded.txt N0.tsv \
| cut -f8 \
| sed 's/, /\n/g' \
| awk 'NF' > Prosopis_Expanded_gene_names.txt

while read line; do
  a=$(echo $line | cut -d'_' -f1,2 | grep -f - N0.tsv | cut -f1);
  b=$(grep $a Base_family_results.txt | cut -f2);
  c=$(grep $a Base_branch_probabilities.tab | cut -f17);
  d=$(grep $a Base_branch_probabilities.tab | cut -f18);
  e=$(grep $a Base_branch_probabilities.tab | cut -f6);
  f=$(grep $a Base_change.tab | cut -f17);
  g=$(grep $a Base_change.tab | cut -f18);
  h=$(grep $a Base_change.tab | cut -f6);
  i=$(grep $a Base_count.tab | cut -f7);
  j=$(grep $a Base_count.tab | cut -f5);
  k=$(grep $a Base_count.tab | cut -f6);
  printf "$line\t$a\t$b\t$c\t$d\t$e\t$f\t$g\t$h\t$i\t$j\t$k\n";
done < Prosopis_Expanded_gene_names.txt > Prosopis_Expanded_gene_info.txt

while read line; do
  gene=$(echo $line | cut -d' ' -f9 | cut -d';' -f1 | sed 's/ID=//' | cut -d'_' -f1,2);
  newline=$(grep $gene Prosopis_Expanded_gene_info.txt);
  echo -e "$newline\t$line";
done < Prosopis_Expanded_genes.gff > Prosopis_Expanded_genes_merged.gff
```
## Enrichment analysis
```
grep -f NP_longesttranscript.txt $gff_file \
| grep -P "\tmRNA\t" \
| cut -f9 \
| grep "em_GOs=GO" \
| cut -d';' -f1 \
| sed 's/ID=//' > Allgene_name.txt
grep -f NP_longesttranscript.txt $gff_file \
| grep -P "\tmRNA\t" \
| cut -f9 \
| grep "em_GOs=GO" \
| sed 's/em_GOs=GO/\tGO/' \
| cut -f2 \
| sed 's/,GO/, GO/g' \
| cut -d';' -f1 > Allgene_terms.txt
paste Allgene_name.txt Allgene_terms.txt > Allgene_nameterms.txt
cut -f1 NpalSigExpanded.txt \
| grep -f - N0.tsv \
| cut -f 8 \
| sed 's/, /\n/g' \
| sort \
| grep -f - Allgene_nameterms.txt > Expanded_geneterms.txt
grep -f Npal_Only.txt N0.tsv \
| cut -f8 \
| sed 's/, /\n/g' \
| sort \
| grep -f - Allgene_nameterms.txt > Npal_Only_Expanded_geneterms.txt #Got list of sig expanded families only for Npal based on manual comparisons (venn diagram)
grep -f Prosopis_Expanded.txt N0.tsv \
| cut -f8 \
| sed 's/, /\n/g' \
| sort \
| awk 'NF' \
| grep -f - Allgene_nameterms.txt > Prosopis_Expanded_geneterms.txt

# In R, make the analysis using fisher exact test and weight01 algorithm with 4-TopGO_analysis.R
```
**Ontology: BP**  
'weight01' algorithm with the 'fisher' test  
2758 GO terms scored
|Annotation data| All Prosopis | Neltuma pallida | Neltuma pallida Only|
|---------------|--------------|-----------------|---------------------|
|Terms wih p < 0.01|94|45|44|
|Annotated genes|11133|11133|11133|
|Significant genes|349|155|105|
|Min. no. of genes annotated to a GO|10|10|10|
|Nontrivial nodes|929|584|454|

**Ontology: MF**  
'weight01' algorithm with the 'fisher' test  
724 GO terms scored
|Annotation data| All Prosopis | Neltuma pallida | Neltuma pallida Only|
|---------------|--------------|-----------------|---------------------|
|Terms wih p < 0.01| 52| 27| 23|
|Annotated genes| 9599| 9599| 9599|
|Significant genes| 316| 142| 93|
|Min. no. of genes annotated to a GO| 10| 10| 10|
|Nontrivial nodes| 290| 187| 142|

**Ontology: CC**  
'weight01' algorithm with the 'fisher' test  
401 GO terms scored 
|Annotation data| All Prosopis | Neltuma pallida | Neltuma pallida Only|
|---------------|--------------|-----------------|---------------------|
|Terms wih p < 0.01| 9| 7| 7|
|Annotated genes| 10953| 10953| 10953|
|Significant genes| 308| 123| 78|
|Min. no. of genes annotated to a GO| 10| 10| 10|
|Nontrivial nodes| 136| 103| 76|

## Synteny Analysis
```
python3 -m jcvi.compara.catalog ortholog --dbtype=prot --cscore=0.9 PCG_Npal PCG_Npal --no_strip_names
python3 -m jcvi.compara.synteny depth --histogram PCG_Npal.PCG_Npal.lifted.anchors &> PCG_Npal.histo
```
**Genome PCG_Npal depths:**  
Depth 0: 5,418 of 22,409 (24.2%)
Depth 1: 15,769 of 22,409 (70.4%)
Depth 2: 1,109 of 22,409 (4.9%)
Depth 3: 113 of 22,409 (0.5%)
```
python3 -m jcvi.compara.catalog ortholog --dbtype=prot --cscore=0.9 PCG_Npal PCG_Nalb --no_strip_names
python3 -m jcvi.compara.synteny depth --histogram PCG_Npal.PCG_Nalb.lifted.anchors &> PCG_Npal_PCG_Nalb.histo
```
**Genome PCG_Npal depths:**  
Depth 0: 1,847 of 22,409 (8.2%)  
Depth 1: 14,145 of 22,409 (63.1%)  
Depth 2: 5,827 of 22,409 (26.0%)  
Depth 3: 501 of 22,409 (2.2%)  
Depth 4: 81 of 22,409 (0.4%)  
Depth 5: 8 of 22,409 (0.0%)  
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
Depth 0: 303 of 22,409 (1.4%)  
Depth 1: 19,278 of 22,409 (86.0%)  
Depth 2: 2,770 of 22,409 (12.4%)  
Depth 3: 58 of 22,409 (0.3%)  
**Genome PCG_Pcin depths:**  
Depth 0: 4,781 of 30,645 (15.6%)  
Depth 1: 23,494 of 30,645 (76.7%)  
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
Depth 0: 3,081 of 22,409 (13.7%)  
Depth 1: 17,610 of 22,409 (78.6%)  
Depth 2: 1,648 of 22,409 (7.4%)  
Depth 3: 67 of 22,409 (0.3%)  
Depth 4: 3 of 22,409 (0.0%)  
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
Depth 0: 2,246 of 22,409 (10.0%)  
Depth 1: 7,174 of 22,409 (32.0%)  
Depth 2: 12,713 of 22,409 (56.7%)  
Depth 3: 276 of 22,409 (1.2%)  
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
Depth 0: 1,158 of 22,409 (5.2%)  
Depth 1: 851 of 22,409 (3.8%)  
Depth 2: 3,558 of 22,409 (15.9%)  
Depth 3: 3,277 of 22,409 (14.6%)  
Depth 4: 13,279 of 22,409 (59.3%)  
Depth 5: 216 of 22,409 (1.0%)  
Depth 6: 64 of 22,409 (0.3%)  
Depth 7: 0 of 22,409 (0.0%)  
Depth 8: 6 of 22,409 (0.0%)  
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
while read line; do
  DUM=$(echo $line | cut -d' ' -f1 | grep -f - PCG_Npal.bed | cut -f1 | grep -w -f - Colors.txt | cut -f2);
  echo $line \
  | sed 's/^/'"$DUM"'*/';
done < PCG_Npal.PCG_Vvin_canonical.anchors.simple >> PCG_Npal.PCG_Vvin_canonical.anchors.simple.col

while read line; do
  DUM=$(echo $line | cut -d' ' -f1 | grep -f - PCG_Npal.bed | cut -f1 | grep -w -f - Colors.txt | cut -f2);
  echo $line \
  | sed 's/^/'"$DUM"'*/';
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
grep -P "\tmaker\t" $gff_file \
| grep -P "^Chr" > ${gff_file%.gff}_Chr.gff
grep -P "\tmaker\t" $gff_file \
| grep -v -P "^Chr" > ${gff_file%.gff}_scf.gff
genestats.pl ${gff_file%.gff}_Chr.gff > ${gff_file%.gff}_Chr.stats
genestats.pl ${gff_file%.gff}_scf.gff > ${gff_file%.gff}_scf.stats
cat ${gff_file%.gff}_Chr.stats ${gff_file%.gff}_scf.stats > ${gff_file%.gff}_All.stats
segment="Chr scf All"

printf "Segment\tLength\tGene_number\tAvg_Gene_length\tTranscript_number\tAvg_transcript_length\tAvg_CDS_length\tAvg_exon_number\tAvg_exon_length\tAvg_intron_length\n"
for segment in $segment; do
  if [ "$segment" == "All" ]; then
    Length=$(grep -P "\tcontig\t" $gff_file | awk '{print $5-$4+1}' | awk '{s+=$0} END {print s}');
    Avg_Gene_length=$(grep -P "\tgene\t" $gff_file | awk '{print $5-$4+1}' | awk '{s+=$0} END {print s/NR}');
  else
    Length=$(grep -P "\tcontig\t" $gff_file | grep -P "^$segment" - | awk '{print $5-$4+1}' | awk '{s+=$0} END {print s}');
    Avg_Gene_length=$(grep -P "\tgene\t" $gff_file | grep -P "^$segment" | awk '{print $5-$4+1}' | awk '{s+=$0} END {print s/NR}');
  fi
  Gene_number=$(cut -f1 ${gff_file%.gff}_${segment}.stats | cut -d'_' -f1,2 | sort | uniq | wc -l);
  Transcript_number=$(cut -f1 ${gff_file%.gff}_${segment}.stats | sort | uniq | wc -l);
  Avg_transcript_length=$(cut -f2 ${gff_file%.gff}_${segment}.stats | awk '{s+=$0} END {print s/NR}');
  Avg_CDS_length=$(cut -f8 ${gff_file%.gff}_${segment}.stats | awk '{s+=$0} END {print s/NR}');
  Avg_exon_number=$(cut -f3 ${gff_file%.gff}_${segment}.stats | awk '{s+=$0} END {print s/NR}');
  Avg_exon_length=$(awk '$3>0' ${gff_file%.gff}_${segment}.stats | awk '{print $4/$3}' | awk '{s+=$0} END {print s/NR}');
  Avg_intron_length=$(awk '$5>0' ${gff_file%.gff}_${segment}.stats | awk '{print $6/$5}' | awk '{s+=$0} END {print s/NR}');
  printf "$segment\t$Length\t$Gene_number\t$Avg_Gene_length\t$Transcript_number\t$Avg_transcript_length\t$Avg_CDS_length\t$Avg_exon_number\t$Avg_exon_length\t$Avg_intron_length\n";
done

```
|Segment | Length | Gene_number  | Avg_Gene_length | Transcript_number      | Avg_transcript_length | Avg_CDS_length  | Avg_exon_number | Avg_exon_length | Avg_intron_length|
|--------|--------|--------|--------|------------------------|-----------------------|-------------------|-----------------|-----------------|------------------|
|Chr|394713541|22164|3786.37|24337|3916.81|1223.69|6.14328|397.593|506.331|
|scf|8976315|245|3610.32|270|3702.65|1151.26|5.05185|379.952|670.953|
|All|403689856|22409|3784.44|24607|3914.46|1222.89|6.1313|397.399|508.119|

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
grep -P "\tgene\t" $gff_file \
| cut -f1,4,5,9 \
| sed 's/;/\t/' \
| cut -f1-4 \
| sed 's/ID=//' \
| awk '{print $1 "\t" $2-1 "\t" $3 "\t" $4}' > Gene.bed
cut -f1,4,5,9 05_full_out/ppa_v1.asm.full_mask.gff3 \
| sed 's/Target=//' \
| sed 's/ /_/g' \
| awk '{print $1 "\t" $2-1 "\t" $3 "\t" $4}' > Repeats.bed
```
