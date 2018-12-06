Once the singletons removed the BAM files are sorted using PICARD tools. For GATK analysis the BAM files need to be correctly formatted as well. The correct formatting includes:
* It must be aligned
* It must be sorted in coordinate order
* It must list the read groups with sample names in the header
* Every read must belong to a read group.
* The BAM file must pass Picard ValidateSamFile validation


The command is as follows:
<pre>
module load picard/2.9.2
export _JAVA_OPTIONS=-Djava.io.tmpdir=/scratch

java -jar $PICARD SortSam \
        INPUT=${INPUT_FILE_NAME}_filtered.bam \
        OUTPUT=${INPUT_FILE_NAME}_filtered_sort.bam \
        SORT_ORDER=coordinate \
        CREATE_INDEX=True
</pre>
