# Table of Contents
### Week 1: [20.9.2017](https://github.com/mschecht/Unknown_unknowns/wiki/Week1#2092017), [21.9.2017](https://github.com/mschecht/Unknown_unknowns/wiki/Lab_notebook#2192017), [22.9.2017](https://github.com/mschecht/Unknown_unknowns/wiki/Lab_notebook#2292017)
### Week 2: [25.9.2017](https://github.com/mschecht/Unknown_unknowns/wiki/Lab_notebook#objectives-3), [26.9.2017](), [27.9.2017](), [28.9.2017](), [29.9.2017]()
--------------------------------------------------------------------------------------------------------------------------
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

### 21.9.2017
## Objectives
* Finish parsing out headers from ORF file
* learn more about database management (R data.table, SQLite)
* Read:
	* ~/Desktop/msc/lit/steinegger2016.pdf
	* ~/Desktop/msc/lit/hauser2016.pdf
	* ~/Desktop/msc/lit/uniclust.pdf
* 20 min of python code academy
## Notes
* steinegger2016.pdf:
	* MMSeq2 can potentially increase the annotated fraction of metagenomic analyis
	* central step to metagenomic analysis is the annotation of ORFs by searching for similar protein sequences in databases
	* BLAST uses see-and-extend approach with kmers which are matched and extended to a full gap alignment
	* a large fraction of species found in metagenomic data may be distantly related to a well-known annotated genome, thus a large proportion of metagenomic sequences may be left unannotated
	* MMSeq2 is for querying protein sequence... MMSeq (hauser2016.pdf) has the clustering function!
* hauser2016.pdf:
	* MMSeq -> deep clustering of large datasets
	* three modules
		1. pre-filtering -> kmer based similarity score between all "query sequences" and all "target sequences"
		2. alignment -> Smith-Waterman alignment
		3. clustering -> 
	* databases such as UniProt are becoming large and have redundant sequences -> a solution to this is to calculate a representative subset of sequences by clustering them by their similarity
* uniclust.pdf:
	* due to the rapidly increases number of protein sequences in databases such as UniProt, it is more efficient to work with representative subsets of sequences rather than the total amount to lower computational time
	* cluster evaluation: functional homogeneity of clusters assessed by comparing Gene Ontology terms
* Redoing (Parse names of samples of ORF database and bind them to sample metadata) with BASH commands

```
# parsing heads from GOS 
sed -e 's/-/\t/' GS.headers | cut -f1 | sort -u --parallel 32 -S20% > GS_parsed.headers

# parsing headers from Malaspina

cut -c 8- ICM.headers | sed 's/_/\t/g' | cut -f1 | sort -u --parallel 32 -S20% > ICM_parsed.headers
# cut -> remove first 8 characters of the file
# sed -> replace first "_" with "\t"
# cut -> cut out field 1
# sort -> sort file so that only one copy of each header is left... parallel -> do this on 32 cores... -> S20% using 20% of the memory

# parsing headers from OSD

sed 's/_spades/\t/g' OSD.headers | cut -f1 | sort -u --parallel 32 -S20% > OSD_parsed.headers
# sed -> replace "_spades" with "\t"
# cut -> cut out field 1
# sort -> sort file so that only one copy of each header is left... parallel -> do this on 32 cores... -> S20% using 20% of the memory

# parsing headers from TARA

cut -f1-4 -d '_' TARA.headers | sort -u --parallel 32 -S20% > TARA_parsed.headers
# cut -> cut out fields 1-4 but file is now delimited by '_' (essentially cut at the 4th '_'
# sort -> sort file so that only one copy of each header is left... parallel -> do this on 32 cores... -> S20% using 20% of the memory
```

* There may be issues with the Malaspina data headers from the ORF file... some headers are different from the metadata file (i.e. usually MP(\d){4} but ORF file has MP427.0)
* In the TARA data, there are multiple samples with the same sample name. It appears that many samples were taken at the same site in the beginning of the expedition to test methods.

* worked on data wrangling the [contextual data](https://github.com/mschecht/ms_mgg/blob/master/src/contextual_data/contextual_data.R#L1-L42)


## Outlook

### 22.9.2017

## Objectives
- [X] Finish cleaning up the ORF headers and contextual data
- [X] Map samples to world map with ggplot
- [X] Make a box plot for environmental parameters and explore the data

## Notes
- [contextual_data_boxplots](https://github.com/mschecht/Unknown_unknowns/blob/master/src/contextual_data/contextual_data_boxplots.Rmd)
- [sample_map](https://github.com/mschecht/Unknown_unknowns/blob/master/src/contextual_data/sample_map.Rmd)


# Outlook
- continue reading literature referenced in Chiara's wiki
- Start to explore the protein clusters and see how they react to different environmental parameters

<<<<<<< HEAD
# 25.9.2017

=======
>>>>>>> a86a1bb74118109316bac9ac5810e4353f0e1c7b
## Objectives
- [x] 20 min of python academy
- [] read:
	- ~/Desktop/msc/lit/pfam.pdf
## Notes
- pfam.pdf:
	- protein families are built on reference proteomes
- NEW OFFICE! 
- colored sample map based on salinity and temperature
	- the low salinity areas tend to be near the costs due to possible fresh water input
	- temperature corrolates with latitude
- worked on folder structure for clustering data
## Outlook
- finish reading pfam.pdf
- finish making graphic for file structure wiki
- start working with Chiara on hmmer script