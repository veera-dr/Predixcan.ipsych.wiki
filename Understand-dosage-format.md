

Imputation softwares such MACH, IMPUTE2 produce output files that are generally described as dosage files. However, there is a difference in the format of the dosage files created by different softwares.

### IMPUTE2 dosage format

IMPUTE2 dosage files have 3 columns for each SNP. Given the reference allele is `A` and the alternative allele is `B`, the three columns represents the probabilities of genotypes `AA`, `AB` and `BB` respectively. The three probabilities sums up to one. 

```
rs0001  A       C       0  1    0       0       0       1       0.9     0.1     0
rs0002  G       A       1  0    0       1       0       0       0       0.95    0.05
```