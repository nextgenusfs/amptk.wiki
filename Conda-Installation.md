

##### 1) Install Miniconda
```
#install Miniconda Python
wget https://repo.continuum.io/miniconda/Miniconda2-latest-MacOSX-x86_64.sh
bash Miniconda3-latest-MacOSX-x86_64.sh
```
##### 2) Setup conda 
```
conda config --add channels r
conda config --add channels bioconda
```
##### 3) Install modules and dependencies using conda
```
conda install --yes biopython natsort numpy pandas \
      matplotlib psutil biom-format r-base r-curl vsearch
```
##### 4) Install modules via pip
```
pip install -U edlib
```
##### 5) Now install AMPtk via Git:
```
git clone git://github.com/nextgenusfs/amptk.git
```
##### 6) Add AMPtk to path
```
sudo ln -s /path/to/amptk/amptk /usr/local/bin/amptk
```
##### 7) You will also need to install USEARCH9 - get it [here](http://www.drive5.com/usearch/download.html).  One way to make the program executable and move into your path:
```
#make executable
sudo chmod +x /path/to/usearch9.2.64_i86osx32
```
```
#create softlink to folder in $PATH
sudo ln -s /path/to/usearch9.2.64_i86osx32 /usr/local/bin/usearch9
```
##### 8) Test Installation
Open terminal, navigate to the `test_data` folder of amptk.  If you installed on Mac with homebrew, it should be here: `/usr/local/opt/amptk/libexec/test_data`.

```
#test scripts on Ion PGM data
amptk ion -i ion.test.fastq -o ion

#run clustering
amptk cluster -i ion.demux.fq -o ion
```
```
#test scripts on MiSeq data
amptk illumina -i illumina_test_data/

#run clustering
amptk cluster -i amptk.demux.fq -o miseq
```
