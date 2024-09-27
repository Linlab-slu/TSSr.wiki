mapping is an important part of the transcript start site (TSS) analysis. Only with correct mapping results can correct TSS locations be obtained.

The splice-aware aligners commonly used today are mainly [hisat2](https://github.com/DaehwanKimLab/hisat2) and [STAR](https://github.com/alexdobin/STAR).

# Mapping with hisat2
## Build hisat2 index
```
hisat2-build -p 8 <ref.fasta> <prefix of index>
# for example:
hisat2-build -p 8 S288C_reference_sequence_R64-3-1_20210421.fsa S288C
```
Here are some explain of the options/parameters
`-p`: number of threads


## run hisat2 mapping


# Mapping with STAR
## Build STAR index

## run STAR mapping