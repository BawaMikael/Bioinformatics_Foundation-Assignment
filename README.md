 Genome Annotation Analysis (GFF3)

 1. Organism Information

 Scientific Name: 
 
   Acanthochromis polyacanthus

 About the Organism:

   Acanthochromis polyacanthus, commonly known as the spiny chromis damselfish, is a marine fish species found in coral reefs of the Indo-Pacific region.
   It is unique among many reef fishes because it exhibits direct development, meaning it does not have a pelagic larval stage. 
   This makes it an important model organism for studying population structure, dispersal, and local adaptation. 
   The species is also widely used in climate change research, particularly in understanding how marine organisms respond to ocean warming and acidification.
   Its genome has been sequenced and annotated, providing valuable insights into evolutionary biology and ecological genomics.

 2. Download Command

wget https://ftp.ensembl.org/pub/current_gff3/acanthochromis_polyacanthus/Acanthochromis_polyacanthus.ASM210954v1.115.gff3.gz

 3. Unix Analysis
   
  3.1 Number of Sequence Regions (Chromosomes)
     command: grep "aquence-region" Acanthochromis_polyacanthus.ASM210954v1.115.gff3 | wc-1

      Result: 30,414

     Explaanation:
      
       I think this number is too much for expected chromosome count for vertebrate species, indicating that genome assembly is likely fragmented into 
       contigs instead of complete chromosomes
  
  3.2 Total Number of Features (no comments)
    commad: grep -v "^#" Acanthochromis_polyacanthus.ASM210954v1.115.gff3 | wc 
      
       Result: 867,410
  
  3.3 Number of Genes
    command: awk '$3=="gene"' Acanthochromis_polyacanthus.ASM210954v1.115.gff3 | wc -l
       
        Result: 24,027

  3.4 Feature Type
     command: cut -f3 Acanthochromis_polyacanthus.ASM210954v1.115.gff3 | grep -v "^#" | sort | uniq
         

        Selected Future: Long non-coding RNAs (lncRNAs)
       Definition: These are RNA molecules longer than 200bp that do not code for proteins but play regulatory roles in gene expression.
                    They are invilved in transcriptional regulation, chromatin remodelling and cellular defferentiation.

  3.5 Top 10 Most Frequent Feature Types
       command: cut -f3 Acanthochromis_polyacanthus.ASM210954v1.115.gff3 | grep -v "^#" | sort | uniq -c | sort -nr | head

    Results:

     Rank    Feature  Count
       1     exon      362956
       2     CDS       354727
       3     mRNA      34938
       4     region    30414
       5     5'_UTR    24415
       6     gene      24027
       7     3'_UTR    17755
       8    b_region   17091
       9    ncRNA_gene 509
       10   snoRNA     248

   3.6 The genome appeared to be well annotated, looking at the the high gene numbers and the presence of many features such as CDS, exons, UTRs, and lncRNAs. 

   3.7. The chromosome number appears to be unusual, suggesting that this genome assembly is fragmented into contigs. The number of exons is high, maybe due to alternative splicing.


4. IGV Visialization:

Genome Overview

![IGV_Overview] (IGV_Overview.png)

Gene Structure Zoomed View

![IGV_Gene_Feature_Zoomed] (IGV_Gene_Feature_Zoomed.png)




