In this step we will reorder the SAM/BAM file to match the contig ordering in the reference fasta file, as to determine the exact name matching of contigs. Reads which are mapped to contigs which are absent in the new reference file are rejected or dropped. This step can run faster if we provide the indexed BAM file.

The following command will reorder the BAM file using PICARD tools:
<pre>
module load picard/2.9.2
export _JAVA_OPTIONS=-Djava.io.tmpdir=/scratch

cd ../${d5}/

java -jar $PICARD ReorderSam \
        INPUT=../${d4}/${INPUT_FILE_NAME}_rg.bam \
        OUTPUT=${INPUT_FILE_NAME}_karyotype.bam \
        REFERENCE=${hg19} \
        CREATE_INDEX=True
</pre>

This will create karyotype BAM files:
<pre>
<strong>reorder/</strong>
├── SRR1517848_karyotype.bai
├── SRR1517848_karyotype.bam
├── SRR1517878_karyotype.bai
├── SRR1517878_karyotype.bam
├── SRR1517884_karyotype.bai
├── SRR1517884_karyotype.bam
├── SRR1517906_karyotype.bai
├── SRR1517906_karyotype.bam
├── SRR1517991_karyotype.bai
├── SRR1517991_karyotype.bam
├── SRR1518011_karyotype.bai
├── SRR1518011_karyotype.bam
├── SRR1518158_karyotype.bai
├── SRR1518158_karyotype.bam
├── SRR1518253_karyotype.bai
└── SRR1518253_karyotype.bam
</pre>

