# Manual creation of taxonomy databases

This page will present an example of taxonomy database preparation for AMPtk.

Note that pre-formatted databases can be downloaded with AMPtk:
```
amptk install -i ITS LSU 16S COI
```


# ITS

Source files can be downloaded from [UNITE repository](https://unite.ut.ee/repository.php).

Specify the source files and folder to store the results:
```
## Full UNITE+INSD dataset
UNITE_FULL="UNITE_public_28.06.2017.fasta"

## General FASTA release (RepS/RefS of all SHs, adopting the dynamic clustering thresholds)
UNITEDB="sh_general_release_dynamic_s_28.06.2017_dev.fasta"

## Results folder
RESFLD="."  # results will be written in the current directory
```
Run the script for reformatting UNITE database and creating USEARCH/UTAX-compatible UBD databases:
```
## Full ITS region for USEARCH
amptk database \
  -i "$UNITE_FULL" \
  -o "$RESFLD"/ITS \
  --create_db usearch \
  -f ITS1-F -r ITS4 \
  --keep_all \
  --derep_fulllength

## ITS UTAX 
amptk database \
  -i "$UNITEDB" \
  -o "$RESFLD"/ITS_UTAX \
  --create_db utax \
  -f ITS1-F -r ITS4 \
  --keep_all \
  --derep_fulllength

## ITS1 UTAX
amptk database \
  -i "$UNITEDB" \
  -o "$RESFLD"/ITS1_UTAX \
  --create_db utax \
  -f ITS1-F -r ITS2 \
  --keep_all \
  --derep_fulllength

## ITS2 UTAX
amptk database \
  -i "$UNITEDB" \
  -o "$RESFLD"/ITS2_UTAX \
  --create_db utax \
  -f fITS7 -r ITS4 \
  --derep_fulllength
```
