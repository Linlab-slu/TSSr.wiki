mapping is an important part of the transcript start site (TSS) analysis. Only with correct mapping results can correct TSS locations be obtained.

The splice-aware aligners commonly used today are mainly [hisat2](https://github.com/DaehwanKimLab/hisat2) and [STAR](https://github.com/alexdobin/STAR).

# Mapping with hisat2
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
- `-p`: 
- `--summary-file & --new-summary`: 
- `--omit-sec-seq`: put '*' in SEQ and QUAL fields for secondary alignments. Which can reduce the size of the final file
- `--no-softclip`: 
- `| samtools sort`: 
- `-@`: 
- `-o`: 
#### some options/parameters maybe help:
- `--max-intronlen`: maximum intron length (500000). The default maximum intron length of hisat2 is very large and in some cases will cause a small portion of the beginning sequence to align to a particular location. Since we rely on the exact starting position of the alignment to infer the location of the TSS, Therefore, proper limit of maximum intron length can solve this problem to some extent
- `-t`: print wall-clock time taken by search phases

# Mapping with STAR
## Build STAR index

## run STAR mapping