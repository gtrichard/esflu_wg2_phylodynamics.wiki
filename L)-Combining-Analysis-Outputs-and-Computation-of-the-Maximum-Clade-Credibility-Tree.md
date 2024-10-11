Once you have generated the BEAST output files, we need to combine them and remove the burnin using the **LogCombiner** tool before we compute the Maximum Clade Credibility (MCC) us **TreeAnnotator**.

# Combine output files using LogCombiner

1. Open LogCombiner and drag-and-drop the two *.log.txt files into the window. For the purposes of this tutorial, a second copy of the `H1avN2_HA_srd06_ur_cs_50m` has been created with the **_run2** ending.