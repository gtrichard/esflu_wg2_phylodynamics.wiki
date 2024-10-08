## AliView

This part uses AliView, if you do not have AliView installed on your computer, be sure to install it using the following links:
- Windows: https://ormbunkar.se/aliview/downloads/windows/windows-version-1.28/without_installer_version/
- Mac: https://ormbunkar.se/aliview/downloads/mac/AliView-1.28-app.zip
- Linux: https://ormbunkar.se/aliview/downloads/linux/linux-version-1.28/



## FASTA files content and visualization


1. FASTA files content

FASTA files contain genetic or protein sequences. They can also contain various metadata associated to the sequences.

A FASTA file is a text file that can be opened with any text editor (notepad, notepad++, visual studio code...).

For instance a fasta file containing three sequences will look like this

```
>sequence_1
AATGGTGTCCTTGGGATATGGCTCTCGATTGGCTCTCTGGATATGC

>sequence_2
AGGTTGGCTTGGCTGCTCGTTAGTAAGTAGCTGATGCTGATTTGAGGAGTGTTAGC

>sequence_3
AGGTTGAGGAGAGGATTTGGATGCTGCTGGTAGTCGCTCGCTCGCTTT
```

The FASTA files thus contain two types of information: 
- The headers, starting with `>` which describe the sequences name and information.
- The sequences, which contain the genetic information which follows the header.


2. Open the training school data located in  with Notepad or any text editor: [H1avN2_France_2020-2022.fasta](https://github.com/gtrichard/esflu_wg2_phylodynamics/tree/main/dataset/FASTA/H1avN2_France_2020-2022.fasta). You should see the following:

<div style="text-align:center"><img src="https://github.com/user-attachments/assets/cf4b8ea5-4caf-46c5-8791-e27e731b67c8" /></div>



As you can see, the data are not very easy to check and visualize. That is why specific tools were developped to visualize and edit FASTA files.


3. Open AliView.exe, click File > Open File > Select `H1avN2_France_2020-2022.fasta`.

![image](https://github.com/user-attachments/assets/2d61fbd4-c8ce-437e-9d37-39a0bca65ce4)

4. You can now browse and edit the FASTA file in a much easier manner.

![image](https://github.com/user-attachments/assets/e0335486-3dc4-4114-b513-1b46ce559f9f)

5. Using `-` or `+` or `Ctrl+Mouse Wheel` allows you to change the zoom level. Doing so allows you see the length of the sequences and the potential "holes" much more easily.
![image](https://github.com/user-attachments/assets/6fd48d63-b9fa-4b17-b9a7-8b33cb8efd1c)

As you can see in AliView, the FASTA file contains the 8 segments composing the Influenza A viruses genome for many strains. While keeping all the segments as a single FASTA database makes files management easier in the long run, it is important to only keep one segment per fasta file to perform alignements, phylogenies and so on.

## Extraction of FASTA sequences based on header information

7. We will now select sequences within the fasta file based on the header information:

* Type `_HA` in the top right corner search box of AliView, select it with your mouse and press `Ctrl+C`. Then click on any nucleotide in on any sequence once.

* Click on `Edit > Find sequence names from clipboard` or press `Ctrl+M`. All HA sequences are now selected.

* Click on `Edit > Copy as fasta` or press `Ctrl+C`. Click on `File > New` or press `Ctrl+N`. A new window opens, click on `Edit > Paste` or press `Ctrl+V`. You now only have HA sequences in this file.

![Select_sequences](https://github.com/user-attachments/assets/c8294d7f-8ac4-4c34-86ef-6961ca038a54)

10. You now only have HA sequences in this file. Click on `File > Save as Fasta` and save the file as `H1avN2_France_2020-2022.HA.fasta`.

![image](https://github.com/user-attachments/assets/12f36eea-2f11-4b86-85cf-8ec8402377f4)

## FASTA sequences cleaning

11. As you can see, some sequences contain a lot of `N` characters, it is important to remove these low quality sequences before performing any kind of analysis. To better see these sequences, zoom out (using tips from step 5). Misaligned sequences do not mean that they are of bad quality, focus on the **sequences with lots of `N` in the middle of sequence**.

![image](https://github.com/user-attachments/assets/1c88e2b7-84a4-4b40-a49f-669faaea0655)

12. Right click on a low quality sequence name and left click on "Delete selected sequence(s)". Do this for the **three** low quality sequences.

![image](https://github.com/user-attachments/assets/ad997ac8-46a1-42c7-bfc1-f06de20b0232)

13. Check that the file is clean by zooming out. Then click on `File > Save as Fasta` and save the file as `H1avN2_France_2020-2022.HA.clean.fasta`.

![image](https://github.com/user-attachments/assets/c8bce3d6-1136-4463-8ceb-c7f161d5673d)

