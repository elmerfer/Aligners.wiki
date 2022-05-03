Assuming that you have the following subject directory "home/RNAseq") and the follosing subject into it as shown in the figure

![](https://github.com/elmerfer/Aligners/blob/main/www/AlignDir.png)

and assuming that you already install the Human Genomes ([see wiki](https://github.com/elmerfer/GenomeDB/wiki/Instalation-of-Human-Genomes)) using the [GenomeDB](https://github.com/elmerfer/GenomeDB) library. 
```
library(Aligners)
out.bam.filename <- RunSTAR(sbjFile = "/home/RNAseq/44129/44129_1.fastq", 
                            species = "Human", 
                            version = "GRCh38+GENECODE", #see GenomeDB
                            twoPass = "Basic", 
                            nThreads = 6L) # we assume that you have 6 core available
```
This function will recognize the second read pair if they are stored as 44129_2.fastq.
The possible fastqc filenames are:
* XXXX_1.fastq or XXXX_1.fastq.gz  and the pair will be just changing the "_1" by "_2
* XXXX_R1.fastq or XXXX_R1.fastq.gz and the pair will be just changing the "_R1" by "_R2"