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

## Plink, GWAS, manhattan, and Q-Q plots
```r
system("~/Desktop/New_Gwas_Workshop/plink2 --bfile genotypes --glm --pheno plinkphenofile_problemset.txt --pheno-name RNphenotype --covar plink2.eigenvec --adjust --out sampleGWAS_probset")

prob_gwas_filtered <- fread("sampleGWAS_probset.RNphenotype.glm.linear") %>%
  filter(TEST == "ADD")

manhattan(prob_gwas_filtered,chr="#CHROM",bp="POS",snp="ID")
```
<img width="514" alt="Screenshot 2025-04-09 at 9 09 07 AM" src="https://github.com/user-attachments/assets/57321d25-1064-49be-b2e5-dc617169fc94" />

```r
qq(prob_gwas_filtered$P)
```
<img width="495" alt="Screenshot 2025-04-09 at 9 09 42 AM" src="https://github.com/user-attachments/assets/24b11f0b-366f-41a4-a74f-fd9266d9faf4" />
