For this pipe line we are using **NA12878** test sample


<pre style="color: silver; background: black;">
d1="raw_data"

cd ../${d1}

module load sratoolkit/2.8.2

list="SRR796868 SRR796869 SRR796870 SRR796871 SRR796872 
SRR796873 SRR796874 SRR796875 SRR796876 SRR796877 
SRR796878 SRR796879 SRR796880 SRR796881 SRX265476"

for file in $list; do
        echo $file
        fastq-dump --split-files $file
done
</pre>