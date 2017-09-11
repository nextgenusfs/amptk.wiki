#### Assigning Taxonomy in AMPtk:

AMPtk can assign taxonomy using Blast, RDP Classifier, Global Alignment, UTAX, and/or SINTAX.  The default method in AMPtk is 'hybrid' taxonomy assignment which calculates a consensus LCA (last common ancestor) taxonomy based on the results of Global Alignment (USEARCH/VSEARCH), UTAX, and SINTAX.  This method is a conservative estimate of taxonomy because of the use of a LCA algorithm, however, is more robust than using any of the searches individually.  The LCA method used here is applied twice, first in finding the LCA of identical Global Alignment hits and then again to compare the taxonomy from Global Alignment to the Bayesian Classifiers.  If there is no conflict between taxonomies from each method, the taxonomy string with most information is retained.

The hybrid taxonomy algorithm works as follows:
1) Global Alignment is performed on a reference database.  The method captures all of the top hits from the database that have Percent Identity higher than `--usearch_cutoff` (Default: 0.7).  The top hits that have the most taxonomy information (levels) are retained and LCA is run on these hits.
2) UTAX Classifier is run generating a taxonomy string that scores better than `--utax_cutoff` (Default: 0.8).
3) SINTAX Classifier is run generating a taxonomy string that scores better than `--sintax_cutoff` (Default: 0.8).
4) The Bayesian Classifier results are compared, and the method that produces the most levels of taxonomy above the threshold is retained.
5) If the best Global Alignment result is less than 97% identical, then final taxonomy string defaults to the best Bayesian Classifier result (UTAX or SINTAX).
6) If the best Global Alignment result is greater than 97% identical then that hit is retained.  A final LCA algorithm is applied to the Global Alignment hit and the Best Bayesian Classifier hit.

The resulting taxonomy strings have the following format:
```
#OTUID	taxonomy
OTU1	GSL|100.0|KP776995;k:Fungi,p:Ascomycota,c:Sordariomycetes,o:Coniochaetales,f:Coniochaetaceae,g:Coniochaeta
OTU2	US|0.9389|HF674734;k:Fungi,p:Ascomycota
OTU3	GS|100.0|AY465463;k:Fungi,p:Ascomycota,c:Eurotiomycetes,o:Chaetothyriales,f:Herpotrichiellaceae,g:Phialophora
OTU4	GS|98.0|KX222656;k:Fungi,p:Ascomycota,c:Sordariomycetes,o:Sordariales,f:Lasiosphaeriaceae
OTU5	US|1.0000|FM200433;k:Fungi
OTU6	GS|100.0|KF850373;k:Fungi,p:Ascomycota,c:Sordariomycetes,o:Sordariales,f:Chaetomiaceae,g:Trichocladium,s:Trichocladium opacum
OTU7	GDL|100.0|KF660573;k:Fungi,p:Ascomycota,c:Dothideomycetes,o:Pleosporales
OTU8	GS|100.0|KX611531;k:Fungi,p:Ascomycota,c:Leotiomycetes,o:Helotiales,f:Helotiaceae,g:Varicosporium,s:Varicosporium elodeae
OTU9	GSL|100.0|JN655624;k:Fungi,p:Ascomycota,c:Sordariomycetes,o:Hypocreales,g:Ilyonectria
OTU10	SS|0.9000|KT197416;k:Fungi,p:Ascomycota,c:Leotiomycetes,o:Helotiales
```
Taxonomy information follows the `;` in the string.  The pre-taxonomy identifiers are coded to mean the following:
```
#OTUID	taxonomy
OTU1	Method|Pident/Score|Ref_DB ID;
```
Coding for the different methods:
+ **GS** - Global Alignment (G), Bayesian and Global Alignment Taxonomy is the Same (S)
+ **GSL** - Global Alignment (G), Bayesian and Global Alignment Taxonomy is the Same (S), LCA algorithm used (L)
+ **GDL** - Global Alignment (G), Bayesian and Global Alignment Taxonomy Discrepancy (D), LCA algorithm used (L)
+ **US** - UTAX Classifier (U), Bayesian and Global Alignment Taxonomy is the Same (S)
+ **SS** - SINTAX Classifier (S), Bayesian and Global Alignment Taxonomy is the Same (S)
