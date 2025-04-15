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

## Question 1 Answers 
```r
setwd("~/Desktop/New_Gwas_Workshop")
Problem_set_data <- fread("~/Desktop/New_GWAS_Workshop/problem_set_phenotype.txt")
```

```r
hist(Problem_set_data$phenotype)
shapiro.test(Problem_set_data$phenotype)
```
![Problem Set Histogram not RN](https://github.com/user-attachments/assets/5221c758-a0e2-419a-95db-fa3a29de2ace)

<img width="529" alt="Shapiro-Wilk Test Not RN PS" src="https://github.com/user-attachments/assets/f1907798-0f90-47f9-b059-7b4243fd79c6" />

No it is not normally distributed because p-value is <0.05. So we need to adjust the phenotype and make it normally distributed. 

```r
phenoRN = RankNorm(Problem_set_data$phenotype)
hist(phenoRN)
shapiro.test(phenoRN)
```
![RN Histogram for Prob Set](https://github.com/user-attachments/assets/8e0edb09-b09a-4849-bbcd-01be60cf6fcd)

<img width="409" alt="Shapiro Wilk Test RN PS" src="https://github.com/user-attachments/assets/ddcbe6ec-a3a7-435f-93fb-374ec3baa886" />

The p-value is now >0.05 so it is now normally distributed. 

Write the Rank Normalized Phenotype to a txt file
```r
# Write rank-normalized phenotype to file for plink2
Problem_set_data = mutate(Problem_set_data, RNphenotype = phenoRN)
fwrite(data, 'PS_phenotype_RNphenotype.txt', quote=F, row.names = F,sep="\t")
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

 