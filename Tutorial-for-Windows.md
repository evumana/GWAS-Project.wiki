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
### Confirmation of a successful installation of PLINK2 will look like this:
![image](https://github.com/user-attachments/assets/844a9fe7-8fe3-4e7d-92cd-313d8418caed)

### Viewing the different files
3. Open the different files in a txt file reader such as _Notepad_  
- The documentation provides an explanation for the different columns found in files: https://www.cog-genomics.org/plink/1.9/formats

### PLINK2 .fam file
Headers:
- Family ID ('FID')
- Within-family ID ('IID'; cannot be '0')
- Within-family ID of father ('0' if father isn't in dataset)
- Within-family ID of mother ('0' if mother isn't in dataset)
- Sex code ('1' = male, '2' = female, '0' = unknown)
- Phenotype value ('1' = control, '2' = case, '-9'/'0'/non-numeric = missing data if case/control)

![image](https://github.com/user-attachments/assets/13985f60-f0af-4908-851f-afba39cea91b)

### PLINK2 .bim file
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

### Lets head back to R!

# Coding and Data Visualization in R

### **VERY IMPORTANT STEP DO NOT SKIP**
For R to work correctly, you must make sure that you have all of your files in one place, including plink2, and you must set your working directory to that one place. For example your working directory could look something like this:

```r
C:\Users\Your_Name\OneDrive - Loyola University Chicago\Desktop\New_GWAS_Workshop\New_GWAS_Workshop
```
**Make sure you unzipped your New_GWAS_Workshop.zip file by right clicking it and clicking "extract all here"**

Set your working directory with this line of code at the top of your empty R script:
```r
setwd("C:/Users/Your_Name/OneDrive - Loyola University Chicago/Desktop/New_GWAS_Workshop/New_GWAS_Workshop")
```

**Again, this is just an example of a directory, please copy and paste your own directory using your file explorer**

### Next, let's install some necessary libraries.
1. On the bottom right tab of your R Studio window, look for the "Packages" tab. Search and install the following libraries by checking the box next to them: data.table, dpylr, ggplot2, RNOmni. If they do not show up, press the "Install" button in that tab and search for the library names in the blank line, then hit install.
2. Now, enter the following lines of R code:
```r
library(data.table)
library(dplyr)
library(ggplot2)
library(RNOmni)
```