In this part, we will set up BEAST to run the XML files created in the previous section. BEAST can be run using either the graphical user interface (GUI) or the command line interface (CLI), but for this training, we will use the GUI.

# Load the XML file

1. Open BEAST. This will bring up a window where you can load the XML files and adjust the settings.

![BEAST](https://github.com/user-attachments/assets/f22dfbee-17a5-4d27-93a6-ab28c2b430a6)

2. Click on the **Choose File...** button. This brings up a window where you can select the XML file you want to run. These are stored in `dataset/BEAST model selection/` within the training repo. 

![Running_BEAST_1](https://github.com/user-attachments/assets/5f2da5ef-de65-4977-b78f-f17f2250200f)

3. Select one of the XML files and click **Open**. This will load the XML file into BEAST.

![Running_BEAST_2](https://github.com/user-attachments/assets/23502642-f616-430f-a2d8-d20f1aa74c27)

# Running BEAST

4. Click the **Run** button and this will begin the analysis. This can take a long time depending on the computing resources you have available, but the output does tell you how quickly the process is going so you can work this out.

![Running_BEAST_3](https://github.com/user-attachments/assets/5a4f872e-10bd-4013-8b76-2bff2e699442)

5. Whilst BEAST is running you will see multiple files generated all starting with the file name stem that you provided when setting up the XML in BEAUTi, but with different endings:
* ***.log.txt** contains all of the computations that are conducted as part of the analysis.
* ***.trees.txt** contains all of the trees that are generated as part of the analysis. With BEAST each chain generates a different tree, so that at the end of the analysis, this file will contain 10,000 different trees using the same dataset. We will process this later to generate a single tree.
* ***.ops.txt** this file won't be generated immediately but will be produced at the end of the initial BEAST analysis and before the MLE analysis begins. This file contains optimised operator values that have been determined during the BEAST analysis. If you were to repeat the analysis, you may want to consider these optimised values.
* ***.mle.log.txt** this file won't be generated immediately but will start after the initial BEAST analysis is completed and one the MLE analysis has started. Like with the *.log.txt file, this file contains the computations performed as part of the MLE analysis.
* ***.mle.log.result.txt** similar to the *.mle.log.txt file, won't be produced immediately and is only produced once the MLE analysis is finished.

# Launching BEAST through the command line

It is better to run BEAST through the command line on HPCs. This can be done using the following shell script:


`launch_beast.sh`
```
#!/bin/bash
#SBATCH --constraint=avx2

beast -beagle -beagle_CPU -beagle_SSE -threads 4 -overwrite ${1} >$(basename ${1} .xml).clusterlog 2>$(basename ${1} .xml).clustererr
```


You can store such code in the `launch_beast.sh` file, and launch a BEAUti XML with the following command line if you have a slurm-based cluster:
```
sbatch --mincpus 4 --mem-per-cpu 2Gb --constraint avx2 launch_beast.sh my_beauti_xml_file.xml
```

If you have an SGE-based job scheduler, you can use the following:
```
qsub -l select=1:ncpus=4 my_beauti_xml_file.xml
```