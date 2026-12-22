# Variant calling and annotation of human test reads (Galaxy)

A learning project that takes a small public human FASTQ file through quality trimming, variant calling and annotation.

**The results are exploratory only.** About 2.5 Mb of sequence is far too little for reliable variant calling (under 0.001x of the human genome). Do not use these calls for any biological or clinical conclusion.

## Data
- Source: [hartwigmedical/testdata](https://github.com/hartwigmedical/testdata), folder `100k_reads_hiseq/TESTX`
- File: [TESTX_H7YRLADXX_S1_L001_R1_001.fastq.gz](https://github.com/hartwigmedical/testdata/raw/master/100k_reads_hiseq/TESTX/TESTX_H7YRLADXX_S1_L001_R1_001.fastq.gz)
- MD5: `dffe71a5a601f84f033258bf0b531cf8`
- This one file has 25,000 reads of 101 bp (read 1, lane 1, analysed as single-end). The "100k" in the folder name is not the number of reads used here.
- Repository licence: GPL-3.0. The FASTQ is not copied into this repository.

## Workflow
FastQC, Trimmomatic, BWA-MEM alignment of the trimmed reads (`hg38`), SAMtools sort (by coordinate), FreeBayes, SnpEff

### Trimmomatic (single-end)
    ILLUMINACLIP:TruSeq3-SE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36

These settings were checked by rerunning Trimmomatic 0.39: all 24,853 output reads matched the Galaxy output exactly. 147 reads were removed.

### FreeBayes 1.3.9
Input: SAMtools-sorted BAM. Reference: cached `hg38`. Parameter level: simple. Region limit: none. Read coverage limit: not set. With no custom filtering options, defaults apply, including:

| Setting | Default |
|---|---|
| Ploidy | 2 |
| Minimum alternate count | 2 |
| Minimum alternate fraction | 0.05 |
| Minimum mapping quality | 1 |
| Minimum base quality | 0 |
| Minimum coverage | 0 |

`--region` in the VCF header is Galaxy splitting the job into chunks, not a restriction to one region.

### SnpEff 5.2
Database `GRCh38.86`, options `-i vcf -o vcf -lof`.

## Results
| Measure | Value |
|---|---|
| VCF records / alternate alleles | 33 / 34 |
| Variant types | 28 SNP, 3 MNP, 3 insertion |
| Annotated effects | 47 (1 HIGH, 2 MODERATE, 44 MODIFIER) |
| Records passing QUAL >= 30 and DP >= 10 | 6, all in one suspect cluster on chr3 |

The QUAL and DP thresholds were applied afterwards, during review. See [the full report](report/variant_report.pdf).

## Files
| Path | Contents |
|---|---|
| `report/variant_report.pdf` | Full report |
| `results/variants.tsv` | All records. Gene and effect columns are inferred from position |
| `data/variants.vcf` | FreeBayes output |
| `data/snpeff_genes.txt` | SnpEff gene table |
| `scripts/make_report.py` | Rebuilds the table and PDF |

## Rebuild the report
    pip install -r requirements.txt
    python scripts/make_report.py data/variants.vcf
