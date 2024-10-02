mapping is an important part of the transcript start site (TSS) analysis. Only with correct mapping results can correct TSS locations be obtained.

The splice-aware aligners commonly used today are mainly [hisat2](https://github.com/DaehwanKimLab/hisat2) and [STAR](https://github.com/alexdobin/STAR).

# Mapping with hisat2
hisat2 is an easy-to-use, extremely fast and accurate aligner. There are two main steps to using hisat2: **building an index** and **mapping**
## Build hisat2 index
```
hisat2-build -p 8 <ref.fasta> <ht2_index_base>
# for example:
hisat2-build -p 8 S288C_reference_sequence_R64-3-1_20210421.fsa S288C
```
Here are some explain of the options/parameters
- `-p`: number of threads
- `<ref.fasta>`: ref sequences
- `<prefix of index>`: write ht2 data to files with this dir/basename
## run hisat2 mapping
```
# Single-end data with no-softclip

hisat2 -x <ht2_index_base> -U <fastq.gz file> -p 8 \
--summary-file <log file> --new-summary --omit-sec-seq \
--no-softclip | samtools sort -@ 4 -o <output>.bam -
```
- `-p`: number of threads.
- `--summary-file & --new-summary`: Set up the log file and output it as machine-friendly.
- `--omit-sec-seq`: put '*' in SEQ and QUAL fields for secondary alignments. **Which can reduce the size of the final file.**
- `--no-softclip`: the `--no-softclip` option disables soft clipping. Softclip is a process where the aligner trims parts of the read that don't match well to the reference genome. By using this option, you force the aligner to include the entire read in the alignment, even if some sections don't align perfectly. This can result in more mismatches at the read ends but keeps the full read information intact.
- `|`: The pipe operator `|` in Unix/Linux is used to connect the output of one command directly as the input to another. It allows you to chain commands together, enabling efficient data processing without creating intermediate files. By default, hisat2 outputs a `.sam` file, but this file type is disk-occupied. When we pass hisat2 output directly to the samtools sort via the pipe operator, we can directly output a `.bam` format, which is much smaller than the `.sam` format.

- samtools sort`: generate a sorted `.bam` file.
- `-@`: Number of threads to use
- `-o`: Output file in `.bam` format.
#### some options/parameters maybe help:
- `--max-intronlen`: maximum intron length (500000). The default maximum intron length of hisat2 is very large and in some cases will cause a small portion of the beginning sequence to align to a particular location. Since we rely on the exact starting position of the alignment to infer the location of the TSS, Therefore, proper limit of maximum intron length can solve this problem to some extent
- `-t`: print wall-clock time taken by search phases.
- `--sensitive` and `--very-sensitive`: 

# Mapping with STAR
(Based on STAR version 2.7.11b)
## Build STAR index

```
STAR --runMode genomeGenerate \
--runThreadN 24 \
--genomeSAindexNbases 10 \
--sjdbGTFfile <gtf file of reference genome> \
--genomeDir <STAR index output folder> \
--genomeFastaFiles <reference genome in .fasta format>

# For example:
STAR --runMode genomeGenerate \
--runThreadN 24 \
--genomeSAindexNbases 10 \
--sjdbGTFfile yHMPu5000035644_yarrowia_deformans_180604.final.gtf \
--genomeDir Yarrowia_deformans_starIndex \
--genomeFastaFiles yHMPu5000035644_yarrowia_deformans_180604.fas
```
#### explanation
- `--runMode`: 
- `--runThreadN`: option defines the number of threads to be used for genome generation, it has to be set to the number of available cores on the server node
- `--genomeSAindexNbases`: For small genomes, the parameter **--genomeSAindexNbases must to be scaled down**, with a typical value of min(14, log2(GenomeLength)/2 - 1). For example, for 1 megaBase genome, this is equal to 9, for 100 kiloBase genome, this is equal to 7.
- `--sjdbGTFfile`: 
- `--genomeDir`: 
- `--genomeFastaFiles`: 

## run STAR mapping
STAR provides more detail and specific opinions and parameters for mapping.
### Best practice:
```
STAR --runMode alignReads --runThreadN 24 \
--outSAMtype BAM SortedByCoordinate
--outSAMorder Paired --outFileNamePrefix <output prefix> \
--genomeDir <STAR index folder> \
--readFilesIn <CAGE data> \
--readFilesCommand zcat \
--alignIntronMax 2000 \
--alignEndsType Extend5pOfRead1
```
#### explanation
- `--runMode`: alignReads: map reads.
- `--runThreadN`: 
- `--outSAMtype`: default: SAM. 
  1. 1st word:
    - BAM: output BAM without sorting
    - SAM: output SAM without sorting
    - None: no SAM/BAM output
  2. 2nd, 3rd:
    - Unsorted: standard unsorted
    - SortedByCoordinate: sorted by coordinate. This option will allocate extra memory for sorting which can be specified by --limitBAMsortRAM.
- `--outSAMorder`: default: Paired. type of sorting for the SAM output. The optional options are:
  1. Paired: one mate after the other for all paired alignments.
  2. PairedKeepInputOrder: one mate after the other for all paired alignments, the order is kept the same as in the input FASTQ files.
- `--outFileNamePrefix`: output files name prefix (including full or relative path). Can only be defined on the command line.
- `--genomeDir`: path to the directory where genome files are stored (for --runMode alignReads) or will be generated (for --runMode generateGenome).
- `--readFilesIn`: **name(s) (with path) of the files containing the sequences to be mapped (e.g. RNA-seq FASTQ files).** If using Illumina paired-end reads, the read1 and read2 files have to be supplied. STAR can process both FASTA and FASTQ files. Multi-line (i.e. sequence split in multiple lines) FASTA (but not FASTQ) files are supported. If the read files are compressed, use the --readFilesCommand UncompressionCommand option, where UncompressionCommand is the un-compression command that takes the file name as input parameter, and sends the uncompressed output to stdout. For example, for gzipped
files (*.gz) use --readFilesCommand zcat OR --readFilesCommand gunzip -c. For bzip2-compressed files, use --readFilesCommand bunzip2 -c.
- `--readFilesCommand`: Fastq files are typically compressed in `.gz` format. Therefore, you should use this parameter to specify gzip for decompression
- `--alignIntronMax`: default value is 1000000, which is far from the real-world situation. Sometimes, when viewing a BAM file in IGV, you may notice incorrect clipping, where the 5' end is mapped to an unexpectedly distant position. This issue could be due to the absence of a maximum intron length limit. Adjusting this parameter can help mitigate the problem to some extent.
- `--alignEndsType`: by default, is `Local`, you can choose from these four options:
  1. `Local`: standard local alignment with soft-clipping allowed.
  2. `EndToEnd`: force end-to-end read alignment, do not soft-clip
  3. `Extend5pOfRead1`: fully extend only the 5p of the read1, all other ends: local alignment
  4. `Extend5pOfRead12`: fully extend only the 5p of the both read1 and read2, all other ends: local alignment

  **As you may know, precise 5' end mapping is critical to TSS analysis, so this option should permit us to get accurate TSS locations.**
#### Some options/parameters may help:
- `--limitBAMsortRAM`: by default...TBA

- `--outWigType`: default: None. type of signal output, e.g. "bedGraph" OR "bedGraph read1 5p". **Requires sorted BAM: --outSAMtype BAM SortedByCoordinate**
  - 1st word:
    - None: no signal output
    - bedGraph: bedGraph format
    - wiggle: wiggle format
  - 2nd word: 
    - **read1_5p: signal from only 5’ of the 1st read, useful for CAGE/RAMPAGE etc**
    - read2: signal from only 2nd read
- `--outFilterMatchNmin`: default: 0 int: alignment will be output only if the number of matched bases is higher than or equal to this value.
- `--outFilterMatchNminOverLread`: default: 0.66 real: sam as `--outFilterMatchNmin`, but normalized to the read length (sum of mates’ lengths for paired-end reads).
- `--genomeLoad`: default: NoSharedMemory
mode of shared memory usage for the genome files. Only used with
--runMode alignReads.
LoadAndKeep
load genome into shared and keep it in memory after run
LoadAndRemove
load genome into shared but remove it after run
LoadAndExit
load genome into shared memory and exit, keeping the genome in
memory for future runs
Remove: do not map anything, just remove loaded genome from memory
NoSharedMemory: do not use shared memory, each job will have its own private copy of the genome
#### 2-pass Mapping
In the 2-pass mode, STAR performs the alignment in two steps:


> First pass: STAR aligns the RNA-seq reads to the genome and generates alignment files and splice junctions.

> Second pass: The genome indices are re-generated using the splice junctions obtained from the first pass. Then, STAR re-maps all the reads.
**The 2-pass mode is highly recommended if your goal is to robustly and accurately identify novel splice junctions for differential splicing analysis and variant discovery.**

`--twopassMode` string: 2-pass mapping mode.

- None: 1-pass mapping (default)
- Basic: basic 2-pass mapping, with all 1st pass junctions inserted into the genome indices on the fly

`--twopass1readsN` int: number of reads to process for the 1st step. Use very large number (or default -1) to map all reads in the first step. (default: -1)

