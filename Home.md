Welcome to the GWAS-Project wiki!

# Installing R and R Studio

### What is R? 
- https://www.r-project.org/about.html

### Install R and R Studio

- R is available for Linux, Windows, and Mac OS
- The first step is to download R: https://www.r-project.org/about.html
- Then we can download R Studio: https://posit.co/downloads/
- Download R Studio Desktop, the free open source edition. 

# How to install PLINK2
PLINK2 is available for Linux, Windows, and Mac OS

- Go to the PLINK2 installation website: https://www.cog-genomics.org/plink/2.0/
- Download the appropriate PLINK2 installation file based on your device. 
- After the file has downloaded, unzip it. Move the **plink2** file to the previous folder with the GWAS data

#How to test PLINK2

## For Windows users, open your command prompt application. 
-Copy the path of your **GWAS_workshop** folder and switch to that directory using this code:
```sh
cd [path]
```
-Confirm installation by checking the version of plink using this code:
```sh
plink2 --version
```

## On Windows, confirmation of a successful installation of PLINK2 will look like this:
![image](https://github.com/user-attachments/assets/7c2227cc-5ee9-484d-ad84-a8cab8692508)
![image](https://github.com/user-attachments/assets/0803d862-3b6d-414a-ab32-2ee0370dc850)

# Viewing the different files on Windows

# Examine the Distribution of the Phenotype in R
        # View the distribution of the phenotype 
        # Make histogram 
            hist(data$phenotype,cex.lab=0.7,cex.main=0.7,cex.axis=0.7)


![Rplot](https://github.com/user-attachments/assets/bb1ed10e-8d2b-406a-b092-61d6e0d05d03)





