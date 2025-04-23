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
- Each color SNP is corresponding to linkage disequilibrium in relation to the chosen SNP. Points that are more red indicate greater linkage disequilibrium. Points that are more blue indicate the opposite.
- The "See hits in GWAS catalog" tab will shows us what traits other SNPs in the region have been associated with.
