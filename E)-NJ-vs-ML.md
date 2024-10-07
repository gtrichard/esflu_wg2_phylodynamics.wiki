## NJ vs ML


Comparison of NJ with 1000 boostraps from MAFFT webserver (pink) vs 1000 Ultrafastbootstraps from IQ-TREE (blue), using the same alignment.


1. Some structures are similar between the two approaches, however the branches support is higher with ML phylogeny.

![image](https://github.com/user-attachments/assets/bd056701-057e-47ed-85c2-80b4a684794f)

![image](https://github.com/user-attachments/assets/b8b584d0-3c97-48fd-a424-3885d2e6eb35)

![image](https://github.com/user-attachments/assets/b6ba1ebc-f6b0-4dcc-8c30-2ef70349b74b)


2. However some other structures are differently related, especially concerning loosely supported branches with the NJ (pink) method. Here you have the example of the orange sequence that is differently related to the highlighted "long branch" group. This can potentially lead to wrong assumptions (sequences from the region France_50 being closely related to sequences from the regions France_44 and France_49).

![image](https://github.com/user-attachments/assets/f09e0209-5cb0-4497-99fd-e9165de82c8c)

While NJs can give a quick overview of a phylogenetic relationship, Maximum-likelihood analyses must be prefered because they are often more accurate, although slower to run. However, thanks to IQ-TREE ultrafast bootstrap, ML phylogenies are just slightly slower than NJ analyses, and can even be faster than NJ analyses that include a high number of bootstraps.