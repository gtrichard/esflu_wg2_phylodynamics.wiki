## Nextstrain software

For that part you need to know how to use command line tools. For windows it's recommended to have WSL installed: https://learn.microsoft.com/en-us/windows/wsl/install

Once WSL works, you can install Nextstrain: https://docs.nextstrain.org/en/latest/install.html#install-nextstrain-cli

Once Nextstrain is installed, you can start nextstrain like so: `nextstrain shell .`

![image](https://github.com/user-attachments/assets/5d1c9fe7-3510-4818-b5ce-81bf239b86fa)

## Running Nextstrain

Nextstrain runs are based on few command lines only:

```
augur align --sequences HA.fasta -o HA.ns.fasta

augur tree -a HA.ns.fasta --override-default-args --tree-builder-args="-bb 1000 -nt 8 -redo" 

augur refine -a HA.ns.fasta --tree HA.ns.nwk --metadata metadata.tsv --timetree --date-confidence --max-iter 30

augur export v2 --tree HA.ns_tt.nwk --metadata metadata.tsv --node-data HA.ns.node_data.json --output swIAV-H1av-France-2019-2022_HA.json --maintainers "Your name <https://www.anylinkyouwant.com>" --title "Instance title" --geo-resolutions country --color-by-metadata country HA_clade --panels tree map --colors colors.tsv  --lat-long lat_long.tsv
```

That assuming the files from the following folder from the git: WIP

## Results visualisation

The easiest to check the Nextstrain output is to drag and drop the final json file `swIAV-H1av-France-2019-2022_HA.json` on the auspice webpage: https://auspice.us/