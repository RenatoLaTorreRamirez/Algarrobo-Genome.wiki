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

```

# Apart from the statistics table (which is different from the HOG statistics used for CAFE analysis), upsetR was used to give a graphical output of shared and unique genes. Script is 3-Orthogroup_analysis.R

############################################### COMPARATIVE GENOMICS: GENE FAMILY DYNAMICS #######################
# For CAFE analysis, two inputs are needed: the rooted ultrametric tree and the filtered gene counts.
# Reformat the HOG table and remove orthogroups specific for 1 species and with >100 copies. The sript 3-Orthogroup_analysis.R was used
sed 's/\r$//' hog_gene_counts.tsv > hog_gene_counts.formated.tsv # This may be needed when copying from Windows
# For making the ultrametric tree, root node age was selected based on literature
make_ultrametric.py -r 125 RAxML_bipartitions.RaxMLTree
# Run CAFE analysis
cafe5 -c 50 -i hog_gene_counts.formated.tsv -t SCG3.raxml.bestTree.ultrametric.tre
# Summarize and plot results
cafeplotter -i results/ -o cafeplotter_results --ignore_branch_length
# Count changes significant at 0.05
printf "Sp\tSign\tSigExp\tSigCon\tExp\tCont\tNoChange\n"; while read line;
  do
  a=$(cat result_summary.tsv | awk -v sp=$line '$2 == sp' | awk '$5 < 0.05' | wc -l); \
  b=$(cat result_summary.tsv | awk -v sp=$line '$2 == sp' | awk '$5 < 0.05' | awk '$4 > 0' | wc -l); \
  c=$(cat result_summary.tsv | awk -v sp=$line '$2 == sp' | awk '$5 < 0.05' | awk '$4 < 0' | wc -l); \
  d=$(cat result_summary.tsv| awk -v sp=$line '$2 == sp' | awk '$4 > 0' | wc -l); \
  e=$(cat result_summary.tsv | awk -v sp=$line '$2 == sp' | awk '$4 < 0' | wc -l); \
  f=$(cat result_summary.tsv | awk -v sp=$line '$2 == sp' | awk '$4 == 0' | wc -l); \
  printf "$line\t$a\t$b\t$c\t$d\t$e\t$f\n"; \
done < <(cat result_summary.tsv | sed '1d' | cut -f2 | sort | uniq)
# Sp      Sign    SigExp  SigCon  Exp     Cont    NoChange
# 11      31      1       30      36      102     1653
# 12      33      15      18      255     81      1455
# 13      6       3       3       12      7       1772
# 14      193     172     21      367     183     1241
# 15      83      43      40      88      230     1473
# 16      186     157     29      334     123     1334
# 17      79      69      10      156     82      1553
# Bauhinia_variegata      201     142     59      432     501     858
# Glycine_max     528     467     61      887     244     660
# Medicago_truncatula     320     228     92      394     599     798
# Neltuma_alba    1352    1252    100     1260    111     420
# Neltuma_pallida 1122    94      1028    96      1151    544
# Prosopis_cineraria      141     118     23      320     364     1107
# Prunus_persica  72      52      20      174     1184    433
# Senna_tora      289     82      207     186     872     733
# Vitis_vinifera  71      64      7       277     870     644

printf "Sp\tOG\tCopies\n"; for i in $(seq 2 18); do a=$(cut -f $i Base_count.tab | head -n1); b=$(cut -f $i Base_count.tab | sed '1d' | awk '$1 > 0' | wc -l); c=$(cut -f $i Base_count.tab | sed '1d' | awk '{s+=$1}END{print s}'); printf "$a\t$b\t$c\n"; done
# Sp      OG      Copies
# Medicago_truncatula<1>  14865   24600
# Glycine_max<2>  15336   37632
# Neltuma_pallida<3>      13133   17995
# Neltuma_alba<4> 14776   30906
# Prosopis_cineraria<5>   14713   23307
# Senna_tora<6>   13915   19731
# Bauhinia_variegata<7>   15502   27701
# Prunus_persica<8>       15781   19927
# Vitis_vinifera<9>       17772   24715
# <10>    17772   25706
# <11>    17772   25208
# <12>    16930   24557
# <13>    16663   24297
# <14>    15864   25171
# <15>    15898   22458
# <16>    15432   22982
# <17>    15153   22935


### Significant orthogroups within Prosopis sl group including Npal not reducing significantly
cat ../Base_branch_probabilities.tab | sed '1d' | awk '$17 <= 0.05' | cut -f1 | grep -f - ../Base_change.tab | awk '$17 >= 0' | cut -f1 > 16SigExpanded.txt
cat ../Base_branch_probabilities.tab | sed '1d' | awk '$18 <= 0.05' | cut -f1 | grep -f - ../Base_change.tab | awk '$18 < 0' | cut -f1 | grep -vf - 16SigExpanded.txt > 16Sig17noSigExpanded.txt
cat ../Base_branch_probabilities.tab | sed '1d' | awk '$4 <= 0.05' | cut -f1 | grep -f - ../Base_change.tab | awk '$4 < 0' | cut -f1 | grep -vf - 16Sig17noSigExpanded.txt > 16Sig17noSigNpalnoSigExpanded.txt

cat ../Base_branch_probabilities.tab | sed '1d' | awk '$18 <= 0.05' | cut -f1 | grep -f - ../Base_change.tab | awk '$18 >= 0' | cut -f1 > 17SigExpanded.txt
cat ../Base_branch_probabilities.tab | sed '1d' | awk '$4 <= 0.05' | cut -f1 | grep -f - ../Base_change.tab | awk '$4 < 0' | cut -f1 | grep -vf - 17SigExpanded.txt > 17SigNpalnoSigExpanded.txt

cat ../Base_branch_probabilities.tab | sed '1d' | awk '$4 <= 0.05' | cut -f1 | grep -f - ../Base_change.tab | awk '$4 >= 0' | cut -f1 > NpalSigExpanded.txt

cat ../Base_branch_probabilities.tab | sed '1d' | awk '$5 <= 0.05' | cut -f1 | grep -f - ../Base_change.tab | awk '$5 >= 0' | cut -f1 > NalbSigExpanded.txt

cat ../Base_branch_probabilities.tab | sed '1d' | awk '$6 <= 0.05' | cut -f1 | grep -f - ../Base_change.tab | awk '$6 >= 0' | cut -f1 > PcinSigExpanded.txt

cat 16Sig17noSigNpalnoSigExpanded.txt 17SigNpalnoSigExpanded.txt NpalSigExpanded.txt | sort | uniq > Prosopis_Expanded.txt
# 411/821 genes for 120/194 gene families

cat Prosopis_Expanded.txt | grep -f - N0.tsv | cut -f8 | sed 's/, /\n/g' | sort | grep -f - Allgene_nameterms.txt > Prosopis_Expanded_geneterms.txt
# Same as before but only expanding in Npal branch
cat PcinSigExpanded.txt NalbSigExpanded.txt | sort | uniq | grep -v -f - NpalSigExpanded.txt > Algarrobo_Only_Expanded.txt
# 188/381 genes from 60/92 gene families

# Get groups present in Prosopis s.l group including Npal but absent in the others
cat N0.tsv | sed '1d' | cut -f1,11 | grep -Pv "\t$" > Groups/N0_Stor.txt # Do this for each species
cat N0_Bvar.txt N0_Gmax.txt N0_Mtru.txt N0_Pper.txt N0_Stor.txt N0_Vvin.txt | cut -f1 | sort | uniq | grep -v -f - N0_Npal.txt > N0_OtherAbsNpalPres.txt # 605/1309 genes from 452/878 gene families

# Significant orthogroups with N pallida significant
cat ../Base_family_results.txt | awk '$2 < 0.05' | cut -f1 | grep -f - ../Base_branch_probabilities.tab | awk '$4 < 0.05' > Sig_at_p.05_Npal.05.txt
# Changes of significantly rapidly evolving Families including Npal
cat Sig_at_p.05_Npal.05.txt | cut -f1 | grep -f - ../Base_change.tab > Change_at_p.05_Npal.05.txt
# Counts of significantly rapidly evolving Families including Npal
cat Sig_at_p.05_Npal.05.txt | cut -f1 | grep -f - ../Base_count.tab > Count_at_p.05_Npal.05.txt

# Get OG and CAFE p values to paste to GFF
cat Change_at_p.05_Npal.05.txt | awk '$4 > 0' | cut -f1 | grep -f - N0.tsv | cut -f8 | sed 's/, /\n/g' | cut -d'_' -f1,2 | grep -f - 2024-6-02_Npal_rnd3.merged.sorted.blast.interpro.emapper.decorated.gff | grep -P "\tmRNA\t" > Expanded_genes.gff
cat Expanded_genes.gff | cut -f9 | cut -d';' -f1 | sed 's/ID=//' > Expanded_gene_names.txt
while read line; do a=$(echo $line | cut -d'_' -f1,2 | grep -f - N0.tsv | cut -f1); b=$(grep $a ../3-CAFE/results/Base_family_results.txt | cut -f2); c=$(grep $a ../3-CAFE/results/Base_branch_probabilities.tab | cut -f4); d=$(grep $a OG_onlyNPal.txt); printf "$line\t$a\t$b\t$c\t$d\n"; done < Expanded_gene_names.txt > Expanded_gene_info.txt

############################################## COMPARATIVE GENOMICS: GO ENRICHMENT ANALYSIS #######################
# Append all gene models with GO terms
cat Npal_longesttranscript.txt | grep -f - 2024-6-02_Npal_rnd3.merged.sorted.blast.interpro.emapper.decorated.gff | grep -P "\tmRNA\t" | cut -f9 | grep "em_GOs=GO" | cut -d';' -f1 | sed 's/ID=//' > Allgene_names.txt
cat Npal_longesttranscript.txt | grep -f - 2024-6-02_Npal_rnd3.merged.sorted.blast.interpro.emapper.decorated.gff | grep -P "\tmRNA\t" | cut -f9 | grep "em_GOs=GO" | sed 's/em_GOs=GO/\tGO/' | cut -f2 | sed 's/,GO/, GO/g' > Allgene_terms.txt
paste Allgene_names.txt Allgene_terms.txt > Allgene_nameterms.txt # 12,860 genes with GO terms
awk '$4 > 0' Change_at_p.05_Npal.05.txt | cut -f1 | grep -f - N0.tsv | cut -f8 | sed 's/, /\n/g' | sort | grep -f - Allgene_nameterms.txt > Expanded_geneterms.txt #188/387 genes from 60/94 expanded families with GO terms

cat ../3-CAFE/results/Base_branch_probabilities.tab | awk '$4 <= 0.05' | awk '$2 > 0.05' | awk '$3 > 0.05' | awk '$5 > 0.05' | awk '$6 > 0.05' | awk '$7 > 0.05' | awk '$8 > 0.05' | awk '$9 > 0.05' | awk '$10 > 0.05' | cut -f1 | grep -f - Change_at_p.05_Npal.05.txt | awk '$4 > 0' | cut -f1 | grep -f - N0.tsv | cut -f8 | sed 's/, /\n/g' | sort | uniq | grep -f - Allgene_nameterms.txt > Expanded_NpalOnly_geneterms.txt
#45 OG significant only for Npal, 20 expanding, 25 contracting
#20 OG expanding with 111 genes, from which 73 had GO terms (from 17/20 orthogroups)

# In R, make the analysis using fisher exact test and weight01 algorithm with 4-TopGO_analysis.R

############################################### SYNTENY ANALYSIS #######################
## Pairwise comparisons using MCScanX. In each case will generate a dotplot and depth histogram pdf
python3 -m jcvi.compara.catalog ortholog --dbtype=prot --cscore=0.9 PCG_Npal PCG_Npal --no_strip_names
python3 -m jcvi.compara.synteny depth --histogram PCG_Npal.PCG_Npal.lifted.anchors &> PCG_Npal.histo
python3 -m jcvi.compara.synteny screen --simple PCG_Npal.PCG_Npal.anchors PCG_Npal.PCG_Npal.anchors.new
# Do the same for other comparisons
## Bed for circos (also Chr bed (no scaffold) and GC in 10kb windows) Copy the PCG_Npal.PCG_Npal.anchors.simple for circos link data
cat 2024-6-02_Npal_rnd3.merged.sorted.blast.interpro.emapper.decorated.gff | grep -P "\tgene\t" | cut -f1,4,5,9 | sed 's/;/\t/' | cut -f1-4 | sed 's/ID=//' | awk '{print $1 "\t" $2-1 "\t" $3 "\t" $4}' > Gene.bed
cat ../../../../Repeat_Library/Repeatmodeler/Masking/05_full_out/ppa_v1.asm.full_mask.gff3 | cut -f1,4,5,9 | sed 's/Target=//' | sed 's/ /_/g' | awk '{print $1 "\t" $2-1 "\t" $3 "\t" $4}' > Repeats.bed

# Colour the different links between chromosomes by adding at the start of the lines of anchors.simple a code based on the gene name and chromosome
# Define colors based on viridis palette
nano Colors.txt # Copy the following
# Chr1,#fde725
# Chr2,#cde11d
# Chr3,#98d83e
# Chr4,#67cc5c
# Chr5,#40bd72
# Chr6,#25ac82
# Chr7,#1f998a
# Chr8,#24878e
# Chr9,#2b748e
# Chr10,#34618d
# Chr11,#34618d
# Chr12,#453581
# Chr13,#481c6e
# Chr14,#440154
sed -i 's/,/\t/' Colors.txt

# Replace starts with colors
while read line;
do
  DUM=$(echo $line | cut -d' ' -f1 | grep -f - PCG_Npal.bed | cut -f1 | grep -w -f - Colors.txt | cut -f2); \
  echo $line | sed 's/^/'"$DUM"'*/'; \
done < PCG_Npal.PCG_Vvin_canonical.anchors.simple >> PCG_Npal.PCG_Vvin_canonical.anchors.simple.col

while read line;
do
  DUM=$(echo $line | cut -d' ' -f1 | grep -f - PCG_Npal.bed | cut -f1 | grep -w -f - Colors.txt | cut -f2); \
  echo $line | sed 's/^/'"$DUM"'*/'; \
done < PCG_Npal.PCG_Gmax_canonical.anchors.simple >> PCG_Npal.PCG_Gmax_canonical.anchors.simple.col

# Create seqids and layout files, chromosomes were rearranged based on visual inspection
nano seqids_Vvin.Npal.Gmax.col.txt
# Copy the following without comment
# 7,8,10,13,14,16,17,18,4,5,12,19,6,2,3,1,9,11,15
# Chr1,Chr2,Chr3,Chr4,Chr5,Chr6,Chr7,Chr8,Chr9,Chr10,Chr11,Chr12,Chr13,Chr14
# 3,10,19,16,4,6,12,14,2,11,13,8,5,20,17,1,15,18,9,7

nano layout_Vvin.Npal.Gmax.col.txt
# Copy the following without comment except for header
# # y, xstart, xend, rotation, color, label, va,  bed
#  .9,     .1,    .8,       0,      , Vitis vinifera, top, PCG_Vvin.bed
#  .5,     .1,    .8,       0,      , Neltuma pallida, top, PCG_Npal.bed
#  .1,     .1,    .8,       0,      , Glycine max, bottom, PCG_Gmax.bed
# # edges
# e, 0, 1, PCG_Npal.PCG_Vvin_canonical.anchors.simple.col
# e, 1, 2, PCG_Npal.PCG_Gmax_canonical.anchors.simple.col

# Draw the karyotype
python3 -m jcvi.graphics.karyotype seqids_Vvin.Npal.Gmax.col.txt layout_Vvin.Npal.Gmax.col.txt --figsize=32x9 -o Karyotype_Vvin.Npal.Gmax.col.pdf --nocircles

############################################### GENOME COUNTS #######################
## Assembly information was obtained from the NCBI/Ensemble webpage
# Gene characteristics using genestats script (similar for all species)
../../genestats.sh Algarrobo_rnd3_chr.gff > Algarrobo_rnd3_chr.stats &
../../genestats.sh Algarrobo_rnd3_scf.gff > Algarrobo_rnd3_scf.stats &
stats=Algarrobo_rnd3_chr.stats
# Average gene length
cat $stats | grep -P "\tgene\t" | awk '{print $3-$2}' | awk '{s+=$0} END {print s/NR}'
# Average transcript length
cat $stats | cut -f2 | awk '{s+=$0} END {print s/NR}'
# Average CDS length
cat $stats | cut -f8 | awk '{s+=$0} END {print s/NR}'
# Average number of exons
cat $stats | cut -f3 | awk '{s+=$0} END {print s/NR}'
# Average exon length
cat $stats | awk '$3>0' | awk '{print $4/$3}' | awk '{s+=$0} END {print s/NR}'
# Average intron length
cat $stats | awk '$5>0' |  awk '{print $6/$5}' | awk '{s+=$0} END {print s/NR}'
## BUSCO of all species
busco -i GCF_004799145.1.Nalb.fna -o Nalb_busco -m genome -c 20 --lineage embryophyta_odb10
busco -i GCA_014851425.1.Stor.fna -o Stor_busco -m genome -c 20 --lineage embryophyta_odb10
busco -i GCA_022379115.2.Bvar.fna -o Bvar_busco -m genome -c 20 --lineage embryophyta_odb10
busco -i Glycine_max.Glycine_max_v2.1.dna.toplevel.fa -o Gmax_busco -m genome -c 20 --lineage embryophyta_odb10
busco -i Medicago_truncatula.MedtrA17_4.0.dna.toplevel.fa -o Mtru_busco -m genome -c 20 --lineage embryophyta_odb10
busco -i Prunus_persica.Prunus_persica_NCBIv2.dna.toplevel.fa -o Pper_busco -m genome -c 20 --lineage embryophyta_odb10
busco -i Vitis_vinifera.PN40024.v4.dna.toplevel.fa -o Vvin_busco -m genome -c 20 --lineage embryophyta_odb10
busco -i ppa_v1.asm.fasta -o Npal_busco -m genome -c 20 --lineage embryophyta_odb10
busco -i GCA_029017545.1.Pcin.fna -o Pcin_busco -m genome -c 20 --lineage embryophyta_odb10
#############################################
```
