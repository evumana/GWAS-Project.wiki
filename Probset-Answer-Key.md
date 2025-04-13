## Reading, analyzing, and adjusting problem set data
```r

data2 = fread('problem_set_phenotype.txt')

hist(data2$phenotype)

shapiro.test(data2$phenotype)

phenoRN_prob = RankNorm(data2$phenotype)
hist(phenoRN_prob)

data2 = mutate(data2, RNphenotype = phenoRN_prob)
fwrite(data2, 'plinkphenofile_problemset.txt', quote=F, row.names = F,sep="\t")

shapiro.test(phenoRN_prob)
```

## PLINK2, GWAS, manhattan, and Q-Q plots
```r
system("~/Desktop/New_Gwas_Workshop/plink2 --bfile genotypes --glm --pheno plinkphenofile_problemset.txt --pheno-name RNphenotype --covar plink2.eigenvec --adjust --out sampleGWAS_probset")

prob_gwas_filtered <- fread("sampleGWAS_probset.RNphenotype.glm.linear") %>%
  filter(TEST == "ADD")
```

## Question 3 Answers
```r
manhattan(prob_gwas_filtered,chr="#CHROM",bp="POS",snp="ID")
```
<img width="514" alt="Screenshot 2025-04-09 at 9 09 07 AM" src="https://github.com/user-attachments/assets/57321d25-1064-49be-b2e5-dc617169fc94" />

```r
qq(prob_gwas_filtered$P)
```
<img width="495" alt="Screenshot 2025-04-09 at 9 09 42 AM" src="https://github.com/user-attachments/assets/24b11f0b-366f-41a4-a74f-fd9266d9faf4" />

## Question 4 Explanation
- The Manhattan plot show the p-value (-log10) for each SNP tested in the GWAS across all chromosomes. Each black or grey dot represents a SNP. The y-axis represents the strength of association as compared to the phenotype. Dots above the red line indicate genome-wide significant SNPs. 
- The Q-Q plot compares observed p-values (-log10) to the expected distribution under the null hypothesis. The red line represents the expected values. Dots that deviate from the red line indicate that those SNPs are significantly associated with phenotype beyond what would be predicted by chance and a normal distribution. 

 