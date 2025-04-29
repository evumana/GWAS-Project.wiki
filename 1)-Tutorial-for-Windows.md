# Plink2 Installation and Testing

### Open your "command prompt" application. 
1. Copy the path of your **New_GWAS_workshop** folder and switch to that directory using this code:
```sh
cd \Desktop\New_Gwas_Workshop\New_Gwas_Workshop
```
2. Confirm installation by checking the version of plink using this code:
```sh
plink2 --version
```
Confirmation of a successful installation of PLINK2 will look like this:
![image](https://github.com/user-attachments/assets/844a9fe7-8fe3-4e7d-92cd-313d8418caed)

### Viewing the different files
3. Open the different files in a txt file reader such as _Notepad_  
- The documentation provides an explanation for the different columns found in files: https://www.cog-genomics.org/plink/1.9/formats

PLINK2 .fam file
Headers:
- Family ID ('FID')
- Within-family ID ('IID'; cannot be '0')
- Within-family ID of father ('0' if father isn't in dataset)
- Within-family ID of mother ('0' if mother isn't in dataset)
- Sex code ('1' = male, '2' = female, '0' = unknown)
- Phenotype value ('1' = control, '2' = case, '-9'/'0'/non-numeric = missing data if case/control)

![image](https://github.com/user-attachments/assets/13985f60-f0af-4908-851f-afba39cea91b)

PLINK2 .bim file
Headers:
- Chromosome code (either an integer, 'X'/'Y'/'XY'/'MT'; '0' indicates unknown) or name
- Variant identifier
- Position in morgans or centimorgans (safe to use dummy value of '0')
- Base-pair coordinate (1-based; limited to (2^31)-2)
- Allele 1 (corresponding to clear bits in .bed; usually minor)
- Allele 2 (corresponding to set bits in .bed; usually major)

![image](https://github.com/user-attachments/assets/ea6289ec-cf00-4b07-a54b-fd96eb86397f)

If you've made it this far, great job!

<img src="https://github.com/user-attachments/assets/18fb6f97-bd7a-46a8-ae07-19637c524b41" width="100" height="100" alt="Ascii guy dancing">

**Lets head back to R!**

# Coding and Data Visualization in R

### **VERY IMPORTANT STEP DO NOT SKIP**
- For R to work correctly, you MUST make sure that you have all of your files in one place, including plink2, and you must set your working directory to that one place. For example your working directory could look something like this:

```r
C:\Users\Your_Name\OneDrive - Loyola University Chicago\Desktop\New_GWAS_Workshop\New_GWAS_Workshop
```
_**Make sure you unzipped your New_GWAS_Workshop.zip file by right clicking it and clicking "extract all here"**_

- Set your working directory with this line of code at the top of your empty R script:
```r
setwd("C:/Users/Your_Name/OneDrive - Loyola University Chicago/Desktop/New_GWAS_Workshop/New_GWAS_Workshop")
```

_**Again, this is just an example of a directory, please copy and paste your own directory using your file explorer**_

### Next, let's install some necessary libraries.
1. On the bottom right tab of your R Studio window, look for the "Packages" tab. Search and install the following libraries by checking the box next to them: data.table, dpylr, ggplot2, RNOmni. If they do not show up, press the "Install" button in that tab and search for the library names in the blank line, then hit install.
2. Now, enter the following lines of R code:
```r
library(data.table)
library(dplyr)
library(ggplot2)
library(RNOmni)
```

Now, we're ready to work with the data

### Examine the Distribution of the Phenotype in R ###
3. Read in the data frame by using the following command and declaring the tutorial_phenotype.txt file
```r
data = fread(tutorial_phenotype.txt)
```
4. View the first three lines of the data using the following command
```r
data[1:3,]
```
Your results should look like this:
![image](https://github.com/user-attachments/assets/95419082-499b-4c46-b290-32d58bbd521a)

### Distribution of the Phenotype via Histogram ###
5. Now we're going to view the distribution of the phenotype by making a histogram with the following code
```r
hist(data$phenotype)
```

And so it should look like this

![Rplot](https://github.com/user-attachments/assets/bb1ed10e-8d2b-406a-b092-61d6e0d05d03)

### Shapiro-Wilk Test ###
_The Shapiro-Wilk test is used to determine if a sample data set comes from a population that follows a normal distribution._
_A low p-value (<0.05) indicates that the data is not normally distributed._ 

6. To run a Shapiro-Wilk test 
```r
shapiro.test(data$phenotype)
```
Results Should Look Like This: 

<img width="661" alt="Screen Shot 2025-03-26 at 3 32 04 PM" src="https://github.com/user-attachments/assets/50c0d73e-65e8-43e4-b567-bd3e739bfba8" />

### Transform The Phenotype in R ###
_Our results from the Shapiro-Wilk test show us that our histogram was not normally distributed because our p-value (0.0001424) was <0.05. So we need transform our phenotype to be normally distributed._

7. Rank Normalized Phenotype
```r 
phenoRN = RankNorm(data$phenotype)
hist(phenoRN)
```
Results Should Look Like This:

![PhenoRN](https://github.com/user-attachments/assets/89b78ce1-092d-489b-a613-f3a952bcde8d)

8. Let's run another Shapiro-Wilk test on our Rank Normalized data to verify that our phenotype is normally distributed. 
```r
shapiro.test(phenoRN)
```

Results Should Look Like This:

<img width="352" alt="PhenoRN Shapiro Wilk" src="https://github.com/user-attachments/assets/d14ca933-5fa2-4ca0-b0a2-64188a433d51" />

_The Shapiro-Wilk test shows that our phenotype is normally distributed because the p-value is greater than 0.05_

9. Now we want to write the rank-normalized phenotype to a file for plink2. Run the command below:

To write rank-normalized phenotype to file for plink2:
```r
data = mutate(data, RNphenotype = phenoRN)
fwrite(data, 'sample_phenotype_RNphenotype.txt', quote=F, row.names = F,sep="\t")
```
The "sample_phenotype_RNphenotype.txt" file will be created in the home folder. 

### Genotype PCA ###

10. Now, let's use linkage disequilibrium to "trim" our SNPs down. This will find the "Functional" SNP (Or SNPs) in an LD block.
```r
system("plink2 --bfile genotypes --indep-pairwise 500kb 0.1")
```
- The system() function interacts with the computer's operating system. Plink is not an R command but runs through Window's command prompt. Anytime you see this function it passes to the command processor.

**Here is an explanation of each PLINK option we used:**

_`--bile` tells plink your data files that begin with genotypes are in binary format_

_`--indep-pairwise 500kb 0.1` tells plink that pairs of variants in the current window with a squared correlation greater than the threshold (0.1) are noted in the "plink2.prune.in" file and the IDS of all excluded variants (ones that did not reach the threshold) are written to the "plink2.prune.out" file._

After running step 10 you should have a similar message to the screenshot down below. 
You should also have the following files: plink2.log, plink2.prune.in, and plink2.prune.out

<img width="617" alt="Screen Shot 2025-04-02 at 4 20 07 PM" src="https://github.com/user-attachments/assets/7c305ef9-f90a-4847-8cea-c02bfb96caff" />


11. Calculate ten Principal Components (PCs) using our pruned SNP set. This helps us account for population structure in further analyses.

```r
system("plink2 --bfile genotypes --extract plink2.prune.in --pca 10")
```

**Here is an explanation of each PLINK option we used:**

_`--bile` tells plink your data files that begin with genotypes are in binary format_

_`--extract` accepts a text input file that contains a list of variant IDS_

_`--pca 10` extracts the top 10 principal components of the variance standardized relationship. PCA shows the similarities between groups of samples in a dataset._

After running step 11 you should have a similar message to the screenshot down below. 
You should also have the following files: plink2.eigenval and plink2.eigenvec

<img width="656" alt="Screen Shot 2025-04-02 at 4 28 38 PM" src="https://github.com/user-attachments/assets/368fe285-7aa3-47c9-8411-3441142b54e9" />


<img width="729" alt="Screen Shot 2025-04-02 at 4 29 21 PM" src="https://github.com/user-attachments/assets/e8102bed-0ed2-4173-b373-0fb18f43040d" />


12. Let's plot the PCs!
```r
pcs = fread("plink2.eigenvec")
ggplot(pcs, aes(x=PC1,y=PC2)) + geom_point()
```

Your resulting plot should look like this:

<img width="563" alt="Screenshot 2025-04-02 at 9 18 18 AM" src="https://github.com/user-attachments/assets/e9f13244-0ad2-40b6-ae47-eb2d43085258" />

13. Let's make it pretty(But also more functional). The following commands will color each population differently:

```r
popinfo = fread("genotypes_popinfo.txt")
pcs = left_join(pcs,popinfo,by = join_by(IID))
ggplot(pcs, aes(x=PC1,y=PC2,color=population)) + geom_point()
```

Now, we have this plot:

<img width="557" alt="Screenshot 2025-04-02 at 9 22 28 AM" src="https://github.com/user-attachments/assets/c0f24745-0496-4a42-b434-757e1b19e14d" />

**Here is an explanation of PCA (Principal Component Analysis)**

_PCA_ is a technique used to linearly transform the data into a coordinate system for the sake of reducing dimensionality (or simplifying data visualization) and allowing variations in the data to be easily detected. In our example, the data analyzed was taken from the 1000 Genomes Project data set. Samples were taken from 26 different populations with approximately 100 samples within each population. The YRI group is from Yoruba in Ibadan, Nigeria. CEU refers to Northern Europeans from Utah. TSI refers to Tuscans from Italy. GBR refers to British in England and Scotland. FIN refers to Finnish in Finland. 


### Running GWAS ###
14. GWAS Plink Command
```r
system("plink2 --bfile genotypes --glm --pheno sample_phenotype_RNphenotype.txt --pheno-name RNphenotype --covar plink2.eigenvec --adjust --out sampleGWAS")
```

**Here is an explanation of each option used for the GWAS PLINK command:**
- bfile: Tells plink your data files that begin with genotypes are in binary format
- glm: Tells plink to conduct association analyses to determine if theres a relationship between genetic variations.
- pheno: Tells plink the phenotype is located in a separate phenotype file
- pheno-name: Tells plink the column heading of the phenotype to use in the phenotype file (RNphenotype)
- covar: Tells plink the file to load covariates from.
- adjust: Tells plink to adjust the p-values for each SNP using various multiple-testing correction methods.
- out: Tells plink the text to begin each output file as "sampleGWAS"

### GWAS Output ###
Three output files will be produced: _sampleGWAS.log_ _sampleGWAS.RNphenotype.glm.linear_ _sampleGWAS.RNphenotype.glm.linear.adjusted_
The .log file will have the same initial message that was displayed when you ran the command

The .glm.linear file contains the results of the linear regression for each SNP
![image](https://github.com/user-attachments/assets/84408e83-1588-48a5-81ff-7e44db6b0d8a)

**Each column means:**

_`#CHROM` Chromosome code_

_`POS` Base-pair coordinate_

_`ID` Variant ID_

_`REF` Reference allele_

_`ALT` Alternate allele 1_

_`PROVISIONAL_REF?` Reports whether REF allele is provisional_

_`A1` Counted allele in regression_

_`OMITTED A1_FREQ` Omitted allele_

_`TEST` Test identifier_

_`OBS_CT` Number of samples in regression _

_`BETA` Regression coefficient (for A1 allele)_

_`SE` Standard error of log-odds (i.e. beta)_

_`T_STAT` t-statistic for linear regression_

_`P` Asymptotic p-value for T/chisq-stat_

_`ERRCODE` When result is 'NA', an error code describing the reason_

_The `.glm.linear.adjusted` file contains adjusted p-values for each SNP sorted by most significance_

![image](https://github.com/user-attachments/assets/bd39418f-3a94-4caf-b59b-9360d0496935)

Each column means: 

_`#CHROM` Chromosome code_

_`ID` Base-pair coordinate_

_`A1` Counted allele in regression_

_`UNADJ` Unadjusted p-value_

_`GC` Devlin & Roeder (1999) genomic control corrected p-value_

_**`BONF` Bonferroni correction**_

_`HOLM` Holm-Bonferroni (1979) adjusted p-value_

_`SIDAK_SS` Šidák single-step adjusted p-value_

_`SIDAK_SD` Šidák step-down adjusted p-value_

_`FDR_BH` Benjamini & Hochberg (1995) step-up false discovery control_

_`FDR_BY` Benhamini & Yekutieli (2001) step-up false discovery control_

**Here is a link for the documentation describing the different files: https://www.cog-genomics.org/plink/2.0/formats#glm_linear**

15. This is the command to create the filtered GWAS
```r
gwas_filtered = fread("sampleGWAS.RNphenotype.glm.linear") %>%
  filter(TEST == "ADD")
```

This is necessary because we are working through a boat load of data, so some devices may crash if this step is avoided.

### Creating a Manhattan Plot in R ###
16. Filter GWAS data (We need to filter the GWAS data so that it only plots data where the Test column is equal to "Add")

```r
# This is the command to create the filtered GWAS
gwas_filtered = fread("sampleGWAS.RNphenotype.glm.linear") %>%
  filter(TEST == "ADD")
```

### How to create a Manhattan Plot ###
17. To create a Manhattan Plot run the following command. 

```r
library(qqman)
manhattan(gwas_filtered,chr="#CHROM",bp="POS",snp="ID")
```

In the plot section you should see the following (This command can take up to 5-10 minutes to run): 

![Manhattan Plot](https://github.com/user-attachments/assets/58b96b41-33bc-4b4c-a3a5-1e3bc934e5fb)

_A Manhattan Plot is used in GWAS to display significant genetic associations between SNPs and a phenotype. Each black or grey dot represents a SNP. The x-axis shows which chromosome a SNP is located. The y-axis shows the significance with more significant SNPs being higher on the plot. The blue line (-log10(p) = 5) represents a significance threshold. The red line (-log10(p) = 8) is a genome-wide significance threshold. The red line represents the significance threshold after correcting for multiple hypothesis testing using Bonferroni correction._

### How to create a QQ Plot ###
18. To create a QQ Plot run the following command.

```r
qq(gwas_filtered$P)
```
In the plot section you should see the following:

<img width="419" alt="image" src="https://github.com/user-attachments/assets/d49bb433-a1df-47f1-9ce5-4057bd2f257b" />


**What is a qq plot?**
_A QQ plot allows us to visually test if a dataset is normally distributed. The x-axis represents the points of a standard normal distribution, and the y-axis represents the points of the data. If the data is normally distributed the points will cluster around a straight line. If the data is not from the same distribution the points will deviate from the straight line. This indicates the differences in the distribution._

**We will now be moving over to LocusZoom! Please proceed to the LocusZoom wiki page. After completing the LocusZoom work, please return to this tutorial to make a boxplot**

### How to create a boxplot of the top SNP ###
19. Please input the following code:
```r
system(plink2 --bfile --snp 5:96954943:C:T --recode A --out rs7705093_genotypes")

gts = fread(rs7705093_genotypes.raw)
pts = fread(sample_phenotype_RNphenotype.txt)

# the data must be merged because variable lengths differ
names(pts)
names(gts)
merged = merge(pts, gts, by ="IID")

boxplot(merged$RNphenotype~merged$`5:96954943:C:T_C`,
        ylab = "Rank-normalized phenotype",
        xlab = "rs7705093 genotype")
```
The results should look like this:

<img width="445" alt="image" src="https://github.com/user-attachments/assets/84a2a0fa-d871-437c-851f-e91324fef020" />

Great! We have a box plot. What is this actually showing us? Well, we are looking at a representation showing the distribution of phenotypes for each genotype group at our SNP. the "0" box is homozygous for the major allele, the "1" box is heterozygous, and the "2" box is homozygous for the minor allele. The higher the box on the y-axis, the more that allele is associated with the phenotype.

Congratulations on completing the tutorial! Feel free to review anything you're unsure of, and move to the problem set whenever you feel ready. We will be running through the same steps as this tutorial with some new data. Good luck!


