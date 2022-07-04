Welcome to the riboseq_data_processing wiki!
# Chapter 0
   * ## Introduction
*    ## Pipeline overview
_Insert updated picture of the pipeline here_

![](https://github.com/JackCurragh/riboseq_data_processing/blob/main/images/riboseq-pipeline.png)

During preprocessing, adapters and UMI(?) are removed from the reads, as well as rRNAs that could have been retrotranscribed. A quality assessment step is done, using fastaqc and multiqc. 
In this step, fastaqc reports for each input SRA file, and a multiqc report of the latters, are produced. 

_This is the “should we do it?” step of the pipeline: which informations here are key to our final decision? Which statistics are we taking in exam?_

If the quality of the data is acceptable, the processed reads are aligned to a reference genome or transcriptome. The output of this step is a SAM file, which is then converted to a BAM: this format contains the same information of a SAM, but organized in a more efficient way for a computer. The BAM output file is then sorted by read name.

If the alignment was done on a transcriptome, then the BAM file is converted  to a SQLITE format.

**If the alignment of the reads was done on a reference genome, then the sorted BAM is (bifurcation here) **

*    ## Directory content
*    ## Hardware & Software requirements
*    ## Quickstart

In the execution directory, create a folder named "fastq" and insert the fastq files you are going to use in there.

*    ## Why DSL2?

The DSL2 (Domain Specific Language 2) is the set of syntax rules which can be used to write a nextflow pipeline.

It has been adopted over the past version (DSL1) for several reasons, but with the same overall effect: DSL2 makes it easier to write and manage a pipeline.
This because in DSL2 process definition and execution are done separately in the pipeline script, thus granting more flexibility and making it easier to add, remove, or swap the pipeline's processes.

To give a bit more of insight: back in DSL1, when each process was defined, its input and outputs channel names were used to chain such processes together. Due to this, to modify the pipeline it was necessary to modify the processes themselves in the script.
In addition to this, conditional statements were obviously to be included among the processes, making the code less readable and harder to manipulate due to the indentations.
In the example below, adding a "step_B" to the pipeline would require to change the input and output of the process "step_C". While trivial in this case, such a feat could become less intuitive in a more complex code.

~~~
process step_A {
    Input: item from channel_1
    Output: item into channel_2
    """
    [...Script...]
    """
}

process step_C {
    Input: item from channel_2
    Output: item into channel_3
    """
    [...Script...]
    """
}
~~~


In DSL2, processes are defined with no need to specify the names of input/output channels. Henceforth, they can be conceived and written as independent "bricks" of what makes the pipeline, in a similar fashion to how function are defined in programming languages such as Python.

The information chaining them together (or determining the conditional execution of a process instead of another) is given in a separate block of code called **workflow object**.

~~~
process step_A {
    Input: item
    Output: item
    """
    [...Script...]
    """
}

process step_C {
    Input: item
    Output: item
    """
    [...Script...]
    """
}

workflow { 
    my_data = Channel.fromPath(path/to/data.txt)
    step_A(my_data)
    step_C(step_A.out)
}
~~~
Because of this, adding another process, changing the order, or adding "if…else" statements becomes a matter of writing just a line of code in a well delimited section of the script, making the pipeline more readable and easier to manage.

# Chapter 1 - Pipeline breakdown (preprocessing)
*   ## Adapters Removal
*** THIS PARAGRAPH IS AN INTERIM PARAGRAPH, MORE ADJUSTMENTS WILL BE MADE ***

_Specify what we mean by adapters_

Adapters sequences are removed from the fastq files in the process of the pipeline defined as ***"clip_fastq"***.

*Input:* the raw fastq files. Nb. Sequences of adapters are given to the tool as *parameters* specified in a separate file.

*Output:* the clipped fastq files.

*Code:* 

~~~
"""
cutadapt --minimum-length=25 -a "file:$params.adapter_fasta" -o $raw_fastq"_clipped.fastq" $raw_fastq
"""
~~~

--minimum-length -> discards processed reads shorter than the specified value.

-a -> the 3' adapter sequence. It is given as a file, whose path is specified into the parameters.yaml file and stored as a variable ($params.adapter_fasta) when the pipeline is called.

-o -> the output file name.

The code can be executed in different ways, depending if one or two adapter sequences are specified among the parameters _(in the yaml file)_.


*   ## rRNAs Removal

rRNAs that have been retro-transcribed to cDNA need to be removed from the reads. 
As a reminder: due to the nature of a riboseq experiment, some rRNA could end up being retro-transcribed along with the mRNA footprints. Such sequences are of no use and are removed from the files using **bowtie** in the process ***"rRNA_mapping"***.

*Input:* clipped fastq files from the previous step.

*Output:* a .txt file where mapping rRNAs are detailed and a fastq file of all the reads on which rRNAs did not map (which will be used downstream).

*Code:* 

~~~
"""
bowtie -p 8 -v 3 --norc --phred33-qual $params.rRNA_index -q ${clipped_fastq} --un ${clipped_fastq.baseName}_less_rRNA.fastq > ${clipped_fastq.baseName}_rRNA_stats.txt 2>&1
"""
~~~

-p -> specifies the number of parallel search threads to launch (8 in this case).

-v -> Reports alignments with at most n mismatches (need to specify an integer).

--norc -> Tells bowtie to not attempt to align against the reverse-complement reference strand.

--phred33-qual -> Input qualities are ASCII chara equal to the Phred quality plus 33.

-q -> The query input files, in fastq format.

--un -> Allows to write all the reads that could not be aligned to a file with the specified name.

2>&1 -> Redirect the stderror of the program to the same location the stdout is being redirected. 

To summarise: we use the rRNA_index to check for rRNAs in our fastq file. Reads not mapping to any rRNAs are sent to a fastq file (*_less_rRNA.fastq) which will be used by the downstream pipeline.
Where there are reads mapping, the output is redirected to a txt file (*_rRNA_stats.txt).
(we are using the algorithm in “reverse”: it maps rRNAs, and we use it to get whatever does not map!).




*   ## Quality Assessment
To control the quality of the input SRA files, two tools are used: Fastqc and Multiqc.
Fastqc is a quality control tool for high throughput sequence data. It can be used to see if the data has any problems of which being aware.
In our pipeline, a fastqc report is produced for each SRA file used.
Intuitively, this leads to a long list of reports which could be quite daunting (and impractical) to read one by one. That’s where Multiqc comes into play.
This tools allows the aggregation of results from bioinformatics analyses into a single report, which therefore makes it easier to have a comprehensive view on the SRA files used as input.

Fastqc is implemented in the ***"fastqc_on_processed"*** process in the pipeline.

*Input:* the fastq file, once rRNAs and adapters have been removed.

*Output:* a html report for each file.

*Code:*
~~~
"""
fastqc -q $processed_fastq
"""
~~~

Multiqc is implemented in the ***"multqc_on_fastq"*** process.

*Input:* the html reports.

*Output:* a single html report and a file containing output data.

*Code:* 

~~~
"""
multiqc .
"""
~~~



# Chapter 2 - Pipeline breakdown ("Transcriptome Branch")
*   ## Align to Transcriptome

This step is performed in the *transcriptome_mapping* process of the pipeline.

*Input:* A fastq file with the reads (processed so to not have adapters, UMIs and rRNAs) and a bowtie index.

*Output:* An alignment file in SAM format.

*Code:*

~~~
"""
bowtie -p 8 --norc -a -m 100 -l 25 -n 2  -S  -x $params.transcriptome_index -q ${less_rrna_fastq} ${less_rrna_fastq.baseName}_transcriptome.sam  > ${less_rrna_fastq.baseName}_trips_alignment_stats.txt 2>&1
"""
~~~

-p -> specifies the number of parallel search threads to launch.

--norc -> tells to not align against the reverse complement.

-a -> Report all valid alignments per read

-m -> Represses all alignments for a read if more than 100 valid ones exist for that read.

-l -> Seed length, the number of bases of the high-quality end of the read to which the n-ceiling applies.

-n -> Maximum number of mismatches allowed in the seed (see above).

-S -> Print alignments in a SAM format.

-x -> Basename of the Bowtie index to be searched. Such index is among the parameters file.

-q -> Query input files.

2>&1 -> Redirect the stderror of the program to the same location the stdout is being redirected. 

In this snipped of code, the alignment is saved as a SAM file (${less_rrna_fastq.baseName}_transcriptome.sam), while the alignment stats are redirected to a txt file (${less_rrna_fastq.baseName}_trips_alignment_stats.txt).


*   ## SAM to BAM conversion

This step is performed in the *transcriptome_sam_to_bam* process of the pipeline.

*Input:* A SAM file.

*Output:* a BAM file.

*Code:*

~~~
"""
samtools view -@ 8 -b -S ${transcriptome_sam.baseName}.sam -o ${transcriptome_sam.baseName}.bam
"""
~~~

The command **view** of samtools is used to convert the file in a bam, along the following flags.

-@ -> Specifies the number of threads.

-b -> Indicates the output to be a BAM file.

-S -> Specifies the input is a SAM file. It was necessary for versions of samtools prior to 1.15, the more recent versions automatically detect the input format.

-o -> Indicates the output name.



*   ## Sorting the BAM

This step is performed in the *transcriptome_sam_to_bam* process of the pipeline.


*Input:* a BAM file.

*Output:* a sorted BAM file (.sorted_bam).

*Code:*

~~~
"""
samtools sort -m 1G -n -@ 8 ${transcriptome_sam.baseName}.bam > ${transcriptome_sam.baseName}.bam_sorted
"""
~~~

The *sort* command is used to sort the BAM file.

-m -> The max required memory per thread.

-n -> Sort by read names.

-@ -> Set the number of threads.


*   ## BAM to SQLITE conversion

This step is performed in the *bam_to_sqlite* process of the pipeline.

*Input:* A ".sorted_bam" file.

*Output:* A ".sqlite" file.

*Code:*

~~~
"""
bam_to_sqlite.py ${sorted_bam} $params.annotation_sqlite ${sorted_bam.baseName}
"""
~~~

To perform this step, the bam_to_sqlite script is used. 

The following python modules need to be installed for the script to run:
- sys
- pysam
- operator
- os
- time
- sqlite3
- slitedict

_NEED MORE INFO ON THE SCRIPT INPUT PARAMETERS_



# Chapter 3 - Pipeline breakdown ("Genome Branch")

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


# Chapter 4 - (something about the results?)

# Credits