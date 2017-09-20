### 20.9.2017
## Objectives:
* Catch up on relavant literature relating to clustering method used in this project
* Parse names of samples of ORF database and bind them to sample metadata
## Notes:
* Strange repeated samples were deleted from GOS sampling campaign (JCVI_SMPL_1103283000058) repeated 5x
* print specific line in a text file
```
# prints the first line of a file
sed -n 1p filename
```
* line 55 from TARA_OSD_GOS.orf.aa.fasta is blank

* awk to parse out headers of ORF files

```
# Start with this command
# python script.py file > output

# python script to parse out headers 
import sys, re

fd = open(sys.argv[1], "r")
for line in fd:
#Malaspina
#       line = line[7:13]
#OSD
#       line = re.search('OSD(\d)+_', line).group(0)[:-1]
#TARA
        line = re.search('TARA_(\d)+_(\D)+_(.)+-(.)+_', line).group(0)[:-1]
#GOS
#        line = re.search('GS(\d)+(\D)*-', line).group(0)[:-1]
        sys.stdout.write(line+'\n')
#####################################################################
```
## Outlook:
* TARA may not of worked, re-run tomorrow
