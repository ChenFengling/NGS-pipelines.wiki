Welcome to the small-skills wiki!
#1.deal with low mapping rate sequencing data
This low mapping rate may be related with pollution or adapter.

step1. do fastqc to see is there any over represented sequence. Use **cutadapt** to modify and filter the reads 

         cutadapt -a AGATCGG  -A AGATCG --pair-filter=both --minimum-length=30  -o ${name}_r1_trim.fq -p ${name}_r2_trim.fq FF_${name}_r1.fq FF_${name}_r2.fq

       
step2. trim the beginning bases if Kmer QC failed

step3. find reasons for low mapping rate 

use **samtools** to grep different kinds of reads from bam file

        samtools view -f 4 file.bam > unmapped.sam

see [sam Flag idioms](http://seqanswers.com/forums/showthread.php?p=197889) for more information 

use blast to see if there is some pollution.