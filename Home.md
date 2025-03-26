Welcome to the GWAS-Project wiki!

# Genome Wide Association Studies (GWAS)
- Extremely important tool for examining the relationship between specific genes and phenotypes
- Examines Single Nucleotide Polymorphisms (SNPs), which are small variations in the genome, and tests for their association with the phenotype being studied. 
- Very efficient as it can screen the hundreds of thousands of SNPs across a large group of subjects to find where these SNPs are. Once this information has been identified, various statistical anaylses and representations can be done to analyze these results.
- GWAS is useful as it can help find precisely what parts of the genome are associated with certain diseases, drug responses, or other risl factors to more efficiently and accurately develop treatments for these diseases. It can also be applied to specific individuals to test their genetic predisposition to a disease or predict their reaction to a drug.

# Installing R and R Studio

### What is R? 
- https://www.r-project.org/about.html

### Install R and R Studio

- R is available for Linux, Windows, and Mac OS
- The first step is to download R: https://www.r-project.org/about.html
- Then we can download R Studio: https://posit.co/downloads/
- Download R Studio Desktop, the free open source edition. 

# Download GWAS data
- Download and unzip the file called New GWAs Workshop.zip from the home page of this repo, then place it on your desktop.

# How to install PLINK2
PLINK2 is available for Linux, Windows, and Mac OS

- Go to the PLINK2 installation website: https://www.cog-genomics.org/plink/2.0/
- Download the appropriate PLINK2 installation file based on your device. 
- After the file has downloaded, unzip it. Move the **plink2** file to the previous folder with the GWAS data

# How to test PLINK2

## For Windows users, open your command prompt application. 
- Copy the path of your **GWAS_workshop** folder and switch to that directory using this code:
```sh
cd [path]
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
![image](https://github.com/user-attachments/assets/7c2227cc-5ee9-484d-ad84-a8cab8692508)
![image](https://github.com/user-attachments/assets/0803d862-3b6d-414a-ab32-2ee0370dc850)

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
https://www.google.com/url?sa=i&url=https%3A%2F%2Fgiphy.com%2Fgifs%2Fgopop-dancing-friday-ascii-art-gw3LordAQW5GAWE8&psig=AOvVaw2b9NKZhD1v8mqX_0HTI_6Y&ust=1743085177487000&source=images&cd=vfe&opi=89978449&ved=0CBMQjRxqFwoTCNDp1Lv4p4wDFQAAAAAdAAAAABAE

Lets head back to R


## Examine the Distribution of the Phenotype in R
- Read in the data frame by using the following command and inserting the path to the **tutorial_phenotype** txt file
```r
data <- read.table([path])
```
- View the first three lines of the data using the following command
```r
data[1:3,]
```

- Results should look similar to this:
![image](https://github.com/user-attachments/assets/95419082-499b-4c46-b290-32d58bbd521a)

        # View the distribution of the phenotype 
        # Make histogram 
            hist(data$phenotype,cex.lab=0.7,cex.main=0.7,cex.axis=0.7)


![Rplot](https://github.com/user-attachments/assets/bb1ed10e-8d2b-406a-b092-61d6e0d05d03)





