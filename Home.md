Welcome to the riboseq_data_processing wiki!
# Chapter 0
   * ## Introduction
*    ## Pipeline overview
_Insert updated picture of the pipeline here_

During preprocessing, adapters and UMI(?) are removed from the reads, as well as rRNAs that could have been retrontrasncribed. A quality assessment step is done, using fastaqc and multiqc. 
In this step, fastaqc reports for each input SRA file, and a multiqc report of the latters, are produced. 

_This is the “should we do it?” step of the pipeline: which informations here are key to our final decision? Which statistics are we taking in exam?_

If the quality of the data is acceptable, the processed reads are aligned to a reference genome or transcriptome. The output of this step is a SAM file, which is then converted to a BAM: this format contains the same information of a SAM, but organised in a more efficient way for a computer. The BAM output file is then sorted by read name.

If the alignment was done on a transcriptome, then the BAM file is converted  to a SQLITE format.

**If the alignment of the reads was done on a reference genome, then the sorted BAM is (bifurcation here) **

*    ## Directory content
*    ## Hardware & Software requirements
*    ## Quickstart
*    ## Why DSL2?

The DSL2 (Domain Specific Language 2) is the set of syntax rules which can be used to write a nextflow pipeline.

It has been adopted over the past version (DSL1) for several reasons, but with the same overall effect: DSL2 makes it easier to write and manage a pipeline.
This because in DSL2 process definition and execution are done separately in the pipeline script, thus granting more flexibility and making it easier to add or remove parts of the pipeline.

To give a bit more of insight: back in DSL1, when each process was defined, its input and outputs channel names were used to chain such processes together. Due to this, to modify the pipeline it was necessary to modify the processes themselves in the script.
In addition to this, conditional statements were obviously to be included among the processes, making the code less readable and harder to manipulate.

In DSL2, processes are first defined with no need to specify the names of input/output channels: they can be written as independent "bricks" of what makes the pipeline, with no need for indentations or similar.
The information chaining them together (or determining the conditional execution of a process instead of another) is given in a separate block of code called **workflow object**.

Because of this, adding another process, changing the order or adding "if…else" statements becomes a matter of writing just a line of code in a well delimited section of the script, making the pipeline more readable and easier to manage.


# Chapter 1 - Pipeline breakdown (first part)
*   ## Preprocessing: Remove Adapters
*   ## Preprocessing: Quality Assessment
*   ## Preprocessing: Remove rRNAs


# Chapter 2 - Pipeline breakdown (second part)
*   ## Transcriptome: Align to Transcriptome
*   ## Transcriptome: SAM to BAM conversion
*   ## Transcriptome: Sorting the BAM
*   ## Transcriptome: BAM to SQLITE

*   ## Genome: Align to Genome
*   ## Genome: SAM to BAM conversion
*   ## Genome: Sorting the BAM
*   ## Genome: Coverage Aggregates
*   ## Genome: Cov-BedGraphtoBigWig
*   ## Genome: Index Sorting the BAM
*   ## Genome: Conversion to Cov
*   ## Genome: Conversion to BED
*   ## Genome: Conversion to BigWig
*   ## Genome: Profile Aggregates
*   ## Genome: BedGraphToBigWig


# Chapter 3 - (something about the results?)

# Credits