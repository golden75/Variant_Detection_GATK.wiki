### SAM to BAM Conversion
The BWA aligner will create the aligned files which is in the SAM format (Sequence Alignment/Map format). SAM files are human readable and can be large files. For the easy processing through the programs we will convert these files to binary format which is the BAM format using SAMtools.  

So the code will look like:
<pre>module load samtools/1.7
samtools view -@ 8 -bS ${INPUT_FILE_NAME}.sam > ${INPUT_FILE_NAME}.bam </pre> 

<pre>Useage: samtools view [options] 
-@    number of treads
-b    output in BAM format
-S    input format auto detected
</pre>

This will create BAM format files:
<pre>
<strong>align/</strong>
├── SRR1517848.sam
├── SRR1517878.sam
├── SRR1517884.sam
├── SRR1517906.sam
├── SRR1517991.sam
├── SRR1518011.sam
├── SRR1518158.sam
└── SRR1518253.sam
</pre>
