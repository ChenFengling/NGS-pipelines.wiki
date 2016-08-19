this pipeline use mm10 mouse genome and bowtie2 to do the mapping
## 1.QC (refer to **small skills**)

        cutadapt -a AGATCGG  -A AGATCG --pair-filter=both --minimum-length=30  -o ${name}_r1_trim.fq -p ${name}_r2_trim.fq FF_${name}_r1.fq FF_${name}_r2.fq
## 2.bowtie2 mapping
prepare genome and index 

download mm10.2bit file from UCSC.

        twoBitToFa mm10.2bit mm10.fa

        bowtie-build mm10.fa mm10

mapping paired end reads 

	bowtie2 -p 8 -x ../0.reference/mouse/mm10B2index/mm10 -1 ${name}_r1_trim.fq -2 ${name}_r2_trim.fq -S ${name}.sam
	samtools view -b -S ${name}.sam > ${name}.bam
	rm ${name}.sam
 
## 3. ChIP-seq QC 
## 4. macs2 peak calling 

        macs2 callpeak  -t ${name}.bam -f BAMPE -n ${name} -g mm  -B
## 5.visulization

        #a1.see it on UCSC --signal
        sort -k1,1 -k2,2n sample_treat_pileup.bdg >sample_treat_pileup_sort.bdg
        bedGraphToBigWig sample_treat_pileup_sort.bdg /home/fchen/0.reference/mouse/mm10.chrom.sizes.txt sample.bw
        #a2.see it on UCSC --peak
        cut -f1-3 sample_peaks.narrowPeak>tmp
        bedToBigBed tmp /home/fchen/0.reference/mouse/mm10.chrom.sizes.txt sample.bb
        #b.see strand on igv  
        ${samtools} sort  sample.bam -o sample_sort.bam
        rm sample.bam
        ${samtools} index sample_sort.bam sample_sort.bam.bai