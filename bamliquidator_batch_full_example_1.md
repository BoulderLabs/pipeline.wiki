Generated output directory can be downloaded here: http://jdimatteo.github.io/data/example_1_output.tar.gz 

```
jdm@tod:~/pipeline$ time python bamliquidator_batch.py /grail/annotations/ucsc_chromSize.txt /g
rail/bam/hg18/kbm7/
Sun Feb  9 12:17:42 EST 2014
Liquidating /grail/bam/hg18/kbm7/L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam (file 1 of 3, 12:17:42)     Liquidation completed in 1
59.476397 seconds
Liquidating /grail/bam/hg18/kbm7/L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam (file 2 of 3, 12:20:22)
Liquidation completed in 138.146123 seconds
Liquidating /grail/bam/hg18/kbm7/L228_164_KBM7_WCE.hg18.bwt.sorted.bam (file 3 of 3, 12:22:40)
Liquidation completed in 165.785428 seconds
cell_types = set(['kbm7'])
Processing chr1
 - populating count normalized_counts for cell_type kbm7 in file L228_164_KBM7_WCE.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam
 - populating percentiles for cell_type kbm7
 - populating percentiles for file L228_164_KBM7_WCE.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam in cell_type kbm7
 - plotting chr1 summary
 - plotting kbm7
Processing chr2
 - populating count normalized_counts for cell_type kbm7 in file L228_164_KBM7_WCE.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam
 - populating percentiles for cell_type kbm7
 - populating percentiles for file L228_164_KBM7_WCE.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam in cell_type kbm7
 - plotting chr2 summary
 - plotting kbm7
Processing chr3
 - populating count normalized_counts for cell_type kbm7 in file L228_164_KBM7_WCE.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam
 - populating percentiles for cell_type kbm7
 - populating percentiles for file L228_164_KBM7_WCE.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam in cell_type kbm7
 - plotting chr3 summary
 - plotting kbm7
Processing chr4
 - populating count normalized_counts for cell_type kbm7 in file L228_164_KBM7_WCE.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam
 - populating percentiles for cell_type kbm7
 - populating percentiles for file L228_164_KBM7_WCE.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam in cell_type kbm7
 - plotting chr4 summary
 - plotting kbm7
Processing chr5
 - populating count normalized_counts for cell_type kbm7 in file L228_164_KBM7_WCE.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam
 - populating percentiles for cell_type kbm7
 - populating percentiles for file L228_164_KBM7_WCE.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam in cell_type kbm7
 - plotting chr5 summary
 - plotting kbm7
Processing chr6
 - populating count normalized_counts for cell_type kbm7 in file L228_164_KBM7_WCE.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam
 - populating percentiles for cell_type kbm7
 - populating percentiles for file L228_164_KBM7_WCE.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam in cell_type kbm7
 - plotting chr6 summary
 - plotting kbm7
Processing chr8
 - populating count normalized_counts for cell_type kbm7 in file L228_164_KBM7_WCE.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam
 - populating percentiles for cell_type kbm7
 - populating percentiles for file L228_164_KBM7_WCE.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam in cell_type kbm7
 - plotting chr8 summary
 - plotting kbm7
Processing chr9
 - populating count normalized_counts for cell_type kbm7 in file L228_164_KBM7_WCE.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam
 - populating percentiles for cell_type kbm7
 - populating percentiles for file L228_164_KBM7_WCE.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam in cell_type kbm7
 - plotting chr9 summary
 - plotting kbm7
Processing chrX
 - populating count normalized_counts for cell_type kbm7 in file L228_164_KBM7_WCE.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam
 - populating percentiles for cell_type kbm7
 - populating percentiles for file L228_164_KBM7_WCE.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam in cell_type kbm7
 - plotting chrX summary
 - plotting kbm7
Processing chr10
 - populating count normalized_counts for cell_type kbm7 in file L228_164_KBM7_WCE.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam
 - populating percentiles for cell_type kbm7
 - populating percentiles for file L228_164_KBM7_WCE.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam in cell_type kbm7
 - plotting chr10 summary
 - plotting kbm7
Processing chr11
 - populating count normalized_counts for cell_type kbm7 in file L228_164_KBM7_WCE.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam
 - populating percentiles for cell_type kbm7
 - populating percentiles for file L228_164_KBM7_WCE.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam in cell_type kbm7
 - plotting chr11 summary
 - plotting kbm7
Processing chr12
 - populating count normalized_counts for cell_type kbm7 in file L228_164_KBM7_WCE.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam
 - populating percentiles for cell_type kbm7
 - populating percentiles for file L228_164_KBM7_WCE.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam in cell_type kbm7
 - plotting chr12 summary
 - plotting kbm7
Processing chr13
 - populating count normalized_counts for cell_type kbm7 in file L228_164_KBM7_WCE.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam
 - populating percentiles for cell_type kbm7
 - populating percentiles for file L228_164_KBM7_WCE.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam in cell_type kbm7
 - plotting chr13 summary
 - plotting kbm7
Processing chr14
 - populating count normalized_counts for cell_type kbm7 in file L228_164_KBM7_WCE.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam
 - populating percentiles for cell_type kbm7
 - populating percentiles for file L228_164_KBM7_WCE.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam in cell_type kbm7
 - plotting chr14 summary
 - plotting kbm7
Processing chr15
 - populating count normalized_counts for cell_type kbm7 in file L228_164_KBM7_WCE.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam
 - populating percentiles for cell_type kbm7
 - populating percentiles for file L228_164_KBM7_WCE.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam in cell_type kbm7
 - plotting chr15 summary
 - plotting kbm7
Processing chr16
 - populating count normalized_counts for cell_type kbm7 in file L228_164_KBM7_WCE.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam
 - populating percentiles for cell_type kbm7
 - populating percentiles for file L228_164_KBM7_WCE.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam in cell_type kbm7
 - plotting chr16 summary
 - plotting kbm7
Processing chr17
 - populating count normalized_counts for cell_type kbm7 in file L228_164_KBM7_WCE.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam
 - populating percentiles for cell_type kbm7
 - populating percentiles for file L228_164_KBM7_WCE.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam in cell_type kbm7
 - plotting chr17 summary
 - plotting kbm7
Processing chr18
 - populating count normalized_counts for cell_type kbm7 in file L228_164_KBM7_WCE.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam
 - populating percentiles for cell_type kbm7
 - populating percentiles for file L228_164_KBM7_WCE.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam in cell_type kbm7
 - plotting chr18 summary
 - plotting kbm7
Processing chr19
 - populating count normalized_counts for cell_type kbm7 in file L228_164_KBM7_WCE.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam
 - populating percentiles for cell_type kbm7
 - populating percentiles for file L228_164_KBM7_WCE.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam in cell_type kbm7
 - plotting chr19 summary
 - plotting kbm7
Processing chr20
 - populating count normalized_counts for cell_type kbm7 in file L228_164_KBM7_WCE.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam
 - populating percentiles for cell_type kbm7
 - populating percentiles for file L228_164_KBM7_WCE.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam in cell_type kbm7
 - plotting chr20 summary
 - plotting kbm7
Processing chr21
 - populating count normalized_counts for cell_type kbm7 in file L228_164_KBM7_WCE.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam
 - populating percentiles for cell_type kbm7
 - populating percentiles for file L228_164_KBM7_WCE.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam in cell_type kbm7
 - plotting chr21 summary
 - plotting kbm7
Processing chr22
 - populating count normalized_counts for cell_type kbm7 in file L228_164_KBM7_WCE.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam
 - populating count normalized_counts for cell_type kbm7 in file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam
 - populating percentiles for cell_type kbm7
 - populating percentiles for file L228_164_KBM7_WCE.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_163_KBM7_H3K27AC.hg18.bwt.sorted.bam in cell_type kbm7
 - populating percentiles for file L228_160_KBM7_H3K4ME3.hg18.bwt.sorted.bam in cell_type kbm7
 - plotting chr22 summary
 - plotting kbm7
Indexing normalized counts
Plotting summaries
 - plotting chr1 summary
 - plotting chr2 summary
 - plotting chr3 summary
 - plotting chr4 summary
 - plotting chr5 summary
 - plotting chr6 summary
 - plotting chr8 summary
 - plotting chr9 summary
 - plotting chrX summary
 - plotting chr10 summary
 - plotting chr11 summary
 - plotting chr12 summary
 - plotting chr13 summary
 - plotting chr14 summary
 - plotting chr15 summary
 - plotting chr16 summary
 - plotting chr17 summary
 - plotting chr18 summary
 - plotting chr19 summary
 - plotting chr20 summary
 - plotting chr21 summary
 - plotting chr22 summary
Creating table summary for chr1
Creating table summary for chr2
Creating table summary for chr3
Creating table summary for chr4
Creating table summary for chr5
Creating table summary for chr6
Creating table summary for chr8
Creating table summary for chr9
Creating table summary for chrX
Creating table summary for chr10
Creating table summary for chr11
Creating table summary for chr12
Creating table summary for chr13
Creating table summary for chr14
Creating table summary for chr15
Creating table summary for chr16
Creating table summary for chr17
Creating table summary for chr18
Creating table summary for chr19
Creating table summary for chr20
Creating table summary for chr21
Creating table summary for chr22
Sorting and indexing summaries
423.24user 31.53system 7:56.99elapsed 95%CPU (0avgtext+0avgdata 6256912maxresident)k
10176552inputs+109936outputs (0major+1239614minor)pagefaults 0swaps
jdm@tod:~/pipeline$
```