

Imputation softwares such MACH, IMPUTE2 produce output files that are generally described as dosage files. However, there is a difference in the format of the dosage files created by different softwares.

### IMPUTE2 dosage format

IMPUTE2 dosage files have 3 columns for each SNP. Given the reference allele is `A` and the alternative allele is `B`, the three columns represents the probabilities of genotypes `AA`, `AB` and `BB` respectively. The three probabilities sums up to one. 

```
rs0001  A       C       0 1 0   0 0 1   0.9 0.1  0
rs0002  G       A       1 0 0   1 0 0   0   0.95 0.05
```

### Plink dosage format

Plink has `--write-dosage` option, which converts the 3 column IMPUTE2 dosage file to 2 column dosage file (probably to reduce the file size). What it does is, it simply removes the third column of each SNP considering it as redundant since it can be calculated by subtracting the sum of other 2 columns from one (1-(C1+C2)). 

```
rs0001  A       C       0 1    0 0    0.9 0.1  
rs0002  G       A       1 0    1 0    0   0.95
```

### MACH dosage format 

The MACH dosage file has one column for each SNP, which is the probability for the alternate allele. It can be any value between 0 and 2. The alternate allele dosage can be calculated from genotype dosages using the formula, `B = AB + 2*BB` (BB had 2 alternate alleles.  

```
rs0001  A       C       1    2    0.1  
rs0002  G       A       0    0    1.05
```