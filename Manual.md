# DSTAR v1.0

Written by T. Quinn Smith

Principal Investigator: Zachary A. Szpiech

The Pennsylvania State University

## Install with Conda

```
conda install bioconda::dstar
dstar
```

## Building

Precompiled executables are found in the **bin/** directory of the git repo.

### Building on MacOS and Linux

```
make CC="gcc" CFLAGS="-c -Wall -g -I lib" LFLAGS="-g -o"
```

## Options

```
DSTAR v1.0
----------------------

Written by T. Quinn Smith
Principal Investigator: Zachary A. Szpiech
The Pennsylvania State University

Usage: dstar [options] <inFile.vcf.gz> <sampleToPop.tsv> <pop1>,<pop2>,<pop3>

<inFile.vcf.gz>                    The input VCF file.
<sampleToPop.tsv>                  Tab seperate file associating each sample with a population.
<pop1>,<pop2>,<pop3>               Names of the populations to test.


Prints to stdout by default.

Options:
    -g,--sampleSize        INT         The maximum standardized sample size. Site dropped if threshold not met.
                                           Default at each site take number of lineages in smallest population.
    -b,--blockSize         INT         Block size for weighted jackknife.
                                           Default 2 MB.
    -m,--MAF               DOUBLE      Biallelic sites with MAF <= DOUBLE are dropped.
                                           Default 0; monomorphic sites are dropped.
    -n,--missingAF         DOUBLE      Sites with proportion of missing genotype >= DOUBLE are dropped.
                                           Default 1.
    -r,--replicates        INT         Nonparametric bootstrap with INT number of replicates.
                                           Default 0. Weighted jackknife performed.
    -z,--standard                      Calculates parametric bootstrap with Z-distribution when -r is set.
    -o,--out               STR         The output file basename.
                                           Default stdout.
```

## Example Data

In the **/example** folder there are two files: **example.vcf.gz** containing the genotypes and **example.tsv** containing the sample population labels. The example contains a 10Mb simulated segment under the below demographic model. The fourth population is shown for completion and is not used by D*.

<img width="395" height="317" alt="demography" src="https://github.com/user-attachments/assets/58973d7e-cfd5-4703-a19d-8ad08adfe569" />

## Example

We run D* on the example with 50 Kb blocks and an empirical bootstrap using 100 replicates.

```
dstar -r 100 -b 50000 example.vcf.gz example.tsv P1,P2,P3
```

The full/expanded command is
```
dstar --blockSize 50000 --MAF 0.000000 --missingAF 1.000000 --replicates 100 example.vcf.gz example.tsv P1,P2,P3
```

## Citation

```
@article{10.1093/molbev/msag280,
    author = {Smith, T Quinn and Szpiech, Zachary A},
    title = {A rarefaction approach to identify local introgression in a three population tree},
    journal = {Molecular Biology and Evolution},
    volume = {43},
    number = {11},
    pages = {msag280},
    year = {2026},
    month = {11},
    issn = {1537-1719},
    doi = {10.1093/molbev/msag280},
    url = {https://doi.org/10.1093/molbev/msag280},
    eprint = {https://academic.oup.com/mbe/article-pdf/43/11/msag280/73795453/msag280.pdf},
}
```