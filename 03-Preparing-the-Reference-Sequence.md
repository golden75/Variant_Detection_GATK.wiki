The GATK needs two files when accessing the reference file:  
* A dictionary of the contig names and sizes
* An index file to access the reference fasta file bases

In here we are preparing these files upfront so the GATK will be able to use the FASTA file as a reference.

#### Generate the BWA index  

First run the following bwa command to create the index, given that you have reference hg19.fa file already downloaded in to the folder called `hg19`  

<pre style="color: silver; background: black;">
##################################################################
## Create BWA Index
##################################################################
hg19=../hg19/hg19.fa

module load bwa/0.7.17

echo "=========== hg19 BWA index  ================="
cd ../hg19/
bwa index ${hg19}
</pre>


