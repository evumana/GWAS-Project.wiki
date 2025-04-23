Welcome to the GWAS-Project wiki!

# Genome Wide Association Studies (GWAS)
- Extremely important tool for examining the relationship between specific genes and phenotypes
- Examines Single Nucleotide Polymorphisms (SNPs), which are small variations in the genome, and tests for their association with the phenotype being studied. 
- Very efficient as it can screen the hundreds of thousands of SNPs across a large group of subjects to find where these SNPs are. Once this information has been identified, various statistical anaylses and representations can be done to analyze these results.
- GWAS is useful as it can help find precisely what parts of the genome are associated with certain diseases, drug responses, or other risk factors to more efficiently and accurately develop treatments for these diseases. It can also be applied to specific individuals to test their genetic predisposition to a disease or predict their reaction to a drug.

# Installing R and R Studio

### What is R? 
- https://www.r-project.org/about.html

### Install R and R Studio

- R is available for Linux, Windows, and Mac OS
- The first step is to download R: https://www.r-project.org/about.html
- Then we can download R Studio: https://posit.co/downloads/
- Download R Studio Desktop, the free open source edition. 

# Download GWAS data
- Download and unzip the file called New_GWAS_Workshop.zip from the home page of this repo, then place it on your desktop.

# How to install PLINK2
PLINK2 is available for Linux, Windows, and Mac OS. While we are going to be using it through R, it is actually a command line program. So, we will be using system prompts within R studio to run plink when it is ready.

- Go to the PLINK2 installation website: https://www.cog-genomics.org/plink/2.0/
- Download the appropriate PLINK2 installation file based on your device. 
- After the file has downloaded, unzip it. Move the **plink2** file to the previous folder with the GWAS data, named "New_GWAS_Workshop"
# How to test PLINK2

## For Windows users, open your command prompt application. 
- Copy the path of your **New_GWAS_workshop** folder and switch to that directory using this code:
```sh
cd \Desktop\New_Gwas_Workshop\New_Gwas_Workshop
```
- Confirm installation by checking the version of plink using this code:
```sh
plink2 --version
```

## For Mac users, open the terminal application and enter the following commands
```sh
cd /Desktop/New_Gwas_workshop/
./plink
```
- If you get a security issue during any point in this process on Mac, go to settings -> privacy and security -> security
- Click open
- Click open anyway next to the plink notification within that tab
- Run the command again
- it should look something like this:
<img width="444" alt="Screenshot 2025-03-26 at 8 37 43 AM" src="https://github.com/user-attachments/assets/7c492eeb-b1c1-4de6-9bd7-af3d7fd26dae" />


## On Windows, confirmation of a successful installation of PLINK2 will look like this:
![image](https://github.com/user-attachments/assets/844a9fe7-8fe3-4e7d-92cd-313d8418caed)

## on Mac, successful installation should look like this:
<img width="476" alt="Screenshot 2025-03-26 at 8 41 50 AM" src="https://github.com/user-attachments/assets/f84b2538-bf29-4563-b365-d664f8b77c56" />


# Viewing the different files on Windows
- Open the different files in a txt file reader such as _Notepad_  
- The documentation provides an explanation for the different columns found in files: https://www.cog-genomics.org/plink/1.9/formats

## PLINK2 .fam file
Headers:
1. Family ID ('FID')
2. Within-family ID ('IID'; cannot be '0')
3. Within-family ID of father ('0' if father isn't in dataset)
4. Within-family ID of mother ('0' if mother isn't in dataset)
5. Sex code ('1' = male, '2' = female, '0' = unknown)
6. Phenotype value ('1' = control, '2' = case, '-9'/'0'/non-numeric = missing data if case/control)

![image](https://github.com/user-attachments/assets/13985f60-f0af-4908-851f-afba39cea91b)

## PLINK2 .bim file
Headers:
1. Chromosome code (either an integer, 'X'/'Y'/'XY'/'MT'; '0' indicates unknown) or name
2. Variant identifier
3. Position in morgans or centimorgans (safe to use dummy value of '0')
4. Base-pair coordinate (1-based; limited to (2^31)-2)
5. Allele 1 (corresponding to clear bits in .bed; usually minor)
6. Allele 2 (corresponding to set bits in .bed; usually major)

![image](https://github.com/user-attachments/assets/ea6289ec-cf00-4b07-a54b-fd96eb86397f)

If you've made it this far, great job!

<img src="https://github.com/user-attachments/assets/18fb6f97-bd7a-46a8-ae07-19637c524b41" width="100" height="100" alt="Ascii guy dancing">

Lets head back to R!

## First, let's install some necessary libraries.
- On the bottom right tab of your R Studio window, look for the "Packages" tab. Search and install the following libraries by checking the box next to them: data.table, dpylr, ggplot2, RNOmni. If they do not show up, press the "Install" button in that tab and search for the library names in the blank line, then hit install.
- Now, enter the following lines of R code:
```r
library(data.table)
library(dplyr)
library(ggplot2)
library(RNOmni)
```

- If it's not already, make sure that the "New_Gwas_Workshop" folder is downloaded and on your desktop
- Let's change our working directory (or folder) to the New Gwas Workshop
```r
setwd("~/Desktop/New_Gwas_Workshop")
```


## Examine the Distribution of the Phenotype in R
- Read in the data frame by using the following command and inserting the path to the **tutorial_phenotype** txt file
```r
data <- fread("~/Desktop/New_GWAS_Workshop/tutorial_phenotype.txt")
```
- View the first three lines of the data using the following command
```r
data[1:3,]
```

- Results should look similar to this:
![image](https://github.com/user-attachments/assets/95419082-499b-4c46-b290-32d58bbd521a)

        # View the distribution of the phenotype 
        # Make histogram 
            hist(data$phenotype)


![Rplot](https://github.com/user-attachments/assets/bb1ed10e-8d2b-406a-b092-61d6e0d05d03)


# Shapiro-Wilk Test
- The Shapiro-Wilk test is used to determine if a sample data set comes from a population that follows a normal distribution. 
- A low p-value (<0.05) indicates that the data is not normally distributed. 

        # To run a Shapiro-Wilk test 
            shapiro.test(data$phenotype)

Results Should Look Like This: 


<img width="661" alt="Screen Shot 2025-03-26 at 3 32 04 PM" src="https://github.com/user-attachments/assets/50c0d73e-65e8-43e4-b567-bd3e739bfba8" />

# Transform The Phenotype in R
- Our results from the Shapiro-Wilk test show us that our histogram was not normally distributed because our p-value (0.0001424) was <0.05. So we need transform our phenotype to be normally distributed. 

        # Rank Normalized Phenotype 
            phenoRN = RankNorm(data$phenotype)
            hist(phenoRN)

Results Should Look Like This:


![PhenoRN](https://github.com/user-attachments/assets/89b78ce1-092d-489b-a613-f3a952bcde8d)

- Let's run another Shapiro-Wilk test on our Rank Normalized data to verify that our phenotype is normally distributed. 


        # To run a Shapiro-Wilk test 
            shapiro.test(phenoRN)

Results Should Look Like This:



<img width="352" alt="PhenoRN Shapiro Wilk" src="https://github.com/user-attachments/assets/d14ca933-5fa2-4ca0-b0a2-64188a433d51" />

- The Shapiro-Wilk test shows that our phenotype is normally distributed because the p-value is greater than 0.05
- Now we want to write the rank-normalized phenotype to a file for plink2. Run the command below:

        # Write rank-normalized phenotype to file for plink2
            data = mutate(data, RNphenotype = phenoRN)
            fwrite(data, 'sample_phenotype_RNphenotype.txt', quote=F, row.names = F,sep="\t")

- The "sample_phenotype_RNphenotype.txt" file will be created in the home folder. 

# Genotype PCA

## Step 1: Now, let's use linkage disequilibrium to "trim" our SNPs down. This will find the "Functional" SNP (Or SNPs) in an LD block.
```r
system("~/Desktop/New_Gwas_Workshop/plink2 --bfile genotypes --indep-pairwise 500kb 0.1")
```

- Here is an explanation of each PLINK option we used:

`--bile` tells plink your data files that begin with genotypes are in binary format

`--indep-pairwise 500kb 0.1` tells plink that pairs of variants in the current window with a squared correlation greater than the threshold (0.1) are noted in the "plink2.prune.in" file and the IDS of all excluded variants (ones that did not reach the threshold) are written to the "plink2.prune.out" file.



- After running step 1 you should have a similar message to the screenshot down below. 
- You should also have the following files: plink2.log, plink2.prune.in, and plink2.prune.out

<img width="617" alt="Screen Shot 2025-04-02 at 4 20 07 PM" src="https://github.com/user-attachments/assets/7c305ef9-f90a-4847-8cea-c02bfb96caff" />


### Step 2: Calculate ten Principal Components (PCs) using our pruned SNP set. This helps us account for population structure in further analyses.
```r
system("~/Desktop/New_Gwas_Workshop/plink2 --bfile genotypes --extract plink2.prune.in --pca 10")
```

- Here is an explanation of each PLINK option we used:

`--bile` tells plink your data files that begin with genotypes are in binary format

`--extract` accepts a text input file that contains a list of variant IDS

`--pca 10` extracts the top 10 principal components of the variance standardized relationship. PCA shows the similarities between groups of samples in a dataset. 



- After running step 2 you should have a similar message to the screenshot down below. 
- You should also have the following files: plink2.eigenval and plink2.eigenvec

<img width="656" alt="Screen Shot 2025-04-02 at 4 28 38 PM" src="https://github.com/user-attachments/assets/368fe285-7aa3-47c9-8411-3441142b54e9" />


<img width="729" alt="Screen Shot 2025-04-02 at 4 29 21 PM" src="https://github.com/user-attachments/assets/e8102bed-0ed2-4173-b373-0fb18f43040d" />


### Let's plot the PCs!
```r
pcs = fread("plink2.eigenvec")
ggplot(pcs, aes(x=PC1,y=PC2)) + geom_point()
```

Your resulting plot should look like this:

<img width="563" alt="Screenshot 2025-04-02 at 9 18 18 AM" src="https://github.com/user-attachments/assets/e9f13244-0ad2-40b6-ae47-eb2d43085258" />

Let's make it pretty(But also more functional). The following commands will color each population differently:
```r
popinfo = fread("genotypes_popinfo.txt")
pcs = left_join(pcs,popinfo,by = join_by(IID))
ggplot(pcs, aes(x=PC1,y=PC2,color=population)) + geom_point()
```

Now, we have this plot:

<img width="557" alt="Screenshot 2025-04-02 at 9 22 28 AM" src="https://github.com/user-attachments/assets/c0f24745-0496-4a42-b434-757e1b19e14d" />

# Running GWAS
## GWAS Plink Command for Macs
```r
system("~/Desktop/New_Gwas_Workshop/plink2 --bfile genotypes --glm --pheno sample_phenotype_RNphenotype.txt --pheno-name RNphenotype --covar plink2.eigenvec --adjust --out sampleGWAS")
```
## Here is an explanation of each option used for the GWAS PLINK command:
- bfile: Tells plink your data files that begin with genotypes are in binary format 
- glm: Tells plink to conduct association analyses to determine if theres a relationship between genetic variations. 
- pheno: Tells plink the phenotype is located in a separate phenotype file
- pheno-name: Tells plink the column heading of the phenotype to use in the phenotype file (RNphenotype)
- covar: Tells plink the file to load covariates from. 
- adjust: Tells plink to adjust the p-values for each SNP using various multiple-testing correction methods. 
- out: Tells plink the text to begin

## GWAS Output
- Three output files will be produced: _sampleGWAS.log_ _sampleGWAS.RNphenotype.glm.linear_ _sampleGWAS.RNphenotype.glm.linear.adjusted_
- The .log file will have the same initial message that was displayed when you ran the command

## The .glm.linear file contains the results of the linear regression for each SNP
![image](https://github.com/user-attachments/assets/84408e83-1588-48a5-81ff-7e44db6b0d8a)
Each column means:

`#CHROM` Chromosome code

`POS` Base-pair coordinate

`ID` Variant ID

`REF` Reference allele

`ALT` Alternate allele 1

`PROVISIONAL_REF?` Reports whether REF allele is provisional

`A1` Counted allele in regression

`OMITTED A1_FREQ` Omitted allele

`TEST` Test identifier

`OBS_CT` Number of samples in regression 

`BETA` Regression coefficient (for A1 allele)

`SE` Standard error of log-odds (i.e. beta)

`T_STAT` t-statistic for linear regression

`P` Asymptotic p-value for T/chisq-stat

`ERRCODE` When result is 'NA', an error code describing the reason

## The `.glm.linear.adjusted` file contains adjusted p-values for each SNP sorted by most significance
![image](https://github.com/user-attachments/assets/bd39418f-3a94-4caf-b59b-9360d0496935)
Each column means: 

`#CHROM` Chromosome code

`ID` Base-pair coordinate

`A1` Counted allele in regression

`UNADJ` Unadjusted p-value

`GC` Devlin & Roeder (1999) genomic control corrected p-value

`BONF` Bonferroni correction

`HOLM` Holm-Bonferroni (1979) adjusted p-value

`SIDAK_SS` Šidák single-step adjusted p-value

`SIDAK_SD` Šidák step-down adjusted p-value 

`FDR_BH` Benjamini & Hochberg (1995) step-up false discovery control

`FDR_BY` Benhamini & Yekutieli (2001) step-up false discovery control

Here is a link for the documentation describing the different files: https://www.cog-genomics.org/plink/2.0/formats#glm_linear

## This is the command to create the filtered GWAS
gwas_filtered <- fread("sampleGWAS.RNphenotype.glm.linear") %>%
  filter(TEST == "ADD")

This is necessary because we are working through a boat load of data, so some devices may crash if this step is avoided.

# Creating a Manhattan Plot in R
## Filter GWAS data
- We need to filter the GWAS data so that it only plots data where the Test column is equal to "Add"

```r
# This is the command to create the filtered GWAS
gwas_filtered <- fread("sampleGWAS.RNphenotype.glm.linear") %>%
  filter(TEST == "ADD")
```

## How to create a Manhattan Plot for Macs 
- To create a Manhattan Plot run the following command. 
```r
library(qqman)
manhattan(gwas_filtered,chr="#CHROM",bp="POS",snp="ID")
```
- In the plot section you should see the following: 
- This command can take up to 5-10 minutes to run. 

![Manhattan Plot](https://github.com/user-attachments/assets/58b96b41-33bc-4b4c-a3a5-1e3bc934e5fb)
A Manhattan Plot is used in GWAS to display significant genetic associations between SNPs and a phenotype. Each black or grey dot represents a SNP. The x-axis shows which chromosome a SNP is located. The y-axis shows the significance with more significant SNPs being higher on the plot. The blue line (-log10(p) = 5) represents a significance threshold. The red line (-log10(p) = 8) is a genome-wide significance threshold. 

## How to create a QQ Plot
- To create a QQ Plot run the following command.
```r
qq(gwas_filtered$P)
```
- In the plot section you should see the following:
<img width="419" alt="image" src="https://github.com/user-attachments/assets/d49bb433-a1df-47f1-9ce5-4057bd2f257b" />


What is a qq plot?
- A QQ plot allows us to visually test if a dataset is normally distributed. The x-axis represents the points of a standard normal distribution, and the y-axis represents the points of the data. If the data is normally distributed the points will cluster around a straight line. If the data is not from the same distribution the points will deviate from the straight line. This indicates the differences in the distribution. 


## How to use LocusZoom to visualize GWAS results
- Go to http://locuszoom.org/

![image](https://github.com/user-attachments/assets/e7ab5ae6-8d8c-45de-b6c6-d55db6fe1a8a)

- Click on "MY.LOCUSZOOM.ORG"

![image](https://github.com/user-attachments/assets/10b9b2e9-102b-496a-b5e2-75ff6113efd6)

- Create an account. This allows the website to email you when their job is complete.
- On the top left of the webpage, click _Upload_

![image](https://github.com/user-attachments/assets/7f509af3-02a7-4e96-9145-d8a26f418cec)

- Set a _Label*_
- Set a _Build*_, in our case, choose GRch38

![image](https://github.com/user-attachments/assets/f3b85b5c-093b-4468-b12d-53ad52dd5f44)

- Choose a GWAS file, we are using the _.linear_ that we generated in the previous step
- Using the _Variant from columns_ tab, ensure that each distinction matches up with the columns in the _.linear_ file 

![image](https://github.com/user-attachments/assets/5d5a6728-f592-461c-9359-a3ac18ae56a1)

- After clicking _Next_, set _Allele Frequency_ to "Ref" and _Specify from_ to "Frequency". Set the "Frequency" to the appropriate header

![image](https://github.com/user-attachments/assets/1cbb50ee-51e8-4ae9-9753-11133fb1a1ce)

- After clicking _Accept options_, click _Submit_
- Now we wait for LocusZoom to do its job. 
- Feel free to take a snack break as the time for job completion varies depending on how many users are in the job queue. 

- After the job has completed, LocusZoom will send a confirmation email. Sometimes, you may have to check your junk/spam folder.
![image](https://github.com/user-attachments/assets/4b2c3df1-4126-42af-b4ac-4c9818b0aa90)

- Click on the top loci indicated by the greatest -log10(p)

![image](https://github.com/user-attachments/assets/16d5c66a-1e02-4605-90e8-3a7b67a6b2d8)

## LocusZoom plot of top hit rs7705093 / 5:96954943:C:T
![image](https://github.com/user-attachments/assets/d28c7c8d-0c81-4440-a116-9e60d9b2747a)
- To show the LD range as depicted by the example, hover over your LocusZoom plot and click _Show Legend_

## Making a boxplot of top SNP using R for windows
```r
system("C:\\Users\\rumyr\\Downloads\\New_Gwas_Workshop\\New_Gwas_Workshop\\plink2 --bfile \"C:\\Users\\rumyr\\Downloads\\New_Gwas_Workshop\\New_Gwas_Workshop\\genotypes\" --snp 5:96954943:C:T --recode A --out rs7705093_genotypes")

gts = fread("C:\\Users\\rumyr\\Downloads\\New_Gwas_Workshop\\New_Gwas_Workshop\\rs7705093_genotypes.raw")
pts = fread("C:\\Users\\rumyr\\Downloads\\New_Gwas_Workshop\\New_Gwas_Workshop\\sample_phenotype_RNphenotype.txt")

#the data must be merged because variable lengths differ
names(pts)
names(gts)
merged = merge(pts, gts, by ="IID")

boxplot(merged$RNphenotype~merged$`5:96954943:C:T_C`,
        ylab = "Rank-normalized phenotype",
        xlab = "rs7705093 genotype")
```

## For Mac
```r
system("~/Desktop/New_Gwas_Workshop/plink2 --bfile genotypes --snp 5:96954943:C:T --recode A --out rs7705093_genotypes")

gts = fread("rs7705093_genotypes.raw")
pts = fread("sample_phenotype_RNphenotype.txt")

names(pts)
names(gts)
merged = merge(pts, gts, by ="IID")

boxplot(merged$RNphenotype~merged$`5:96954943:C:T_C`,
        ylab = "Rank-normalized phenotype",
        xlab = "rs7705093 genotype")
```

- Results 

![image](https://github.com/user-attachments/assets/cf132e44-8b2a-497c-b37d-1ae0757a36ac)

Great! We have a box plot. What is this actually showing us? Well, we are looking at a representation showing the distribution of phenotypes for each genotype group at our SNP. the "0" box is homozygous for the major allele, the "1" box is heterozygous, and the "2" box is homozygous for the minor allele.

        


