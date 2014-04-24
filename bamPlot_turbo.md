* [Overview](#Overview)  
* [Install](#Install)  
* [Usage](#Usage)
    * [bamliquidator_batch.py](#bamliquidator_batch)
    * [bamliquidator](#bamliquidator)
    * [flattener.py](#flattener)


<a name="Overview"/>
# Overview
* bamPlot_turbo is a set of scripts designed to create publication quality vector graphic plots of read density from nextgen sequencing data across specific genomic loci.

    * Read data must be in the form of sorted and indexed [BAM](http://samtools.sourceforge.net/) files
 
    * the read counts across multiple genomes are grouped, normalized, summarized, and graphed in interactive html files
    * for an interactive graph example, see this [summary](http://jdimatteo.github.io/Meta-Analysis/summary.html) and this [breakdown for a single chromosome](http://jdimatteo.github.io/Meta-Analysis/chr20.html)
    * a BAM file is a binary sequence alignment map -- see [SAMtools](http://samtools.sourceforge.net/) for more info
    * the read counts and summaries are stored in HDF5 format where they can be efficiently read via Python [PyTables](http://www.pytables.org) or the [HDF5 C apis](www.hdfgroup.org/HDF5/)
        * the HDF5 files can be viewed directly with the cross platform tool [HDFView](http://www.hdfgroup.org/products/java/hdf-java-html/hdfview/)
        * there is an option to output the data in tab delimited text files as well
* there is also a command line utility for counting the number of reads in specified portion of a chromosome, and the count is output to the console
* note: bamliquidator_batch.py is currently in beta testing, and defaults to sending performance measurements via email -- this can be disabled with the `--skip_email` argument (see this [sample email](bamliquidator_batch_sample_perf_tracking_email))
    * this feature will be removed (or at least not be the default) once bamliquidator_batch.py leaves beta status