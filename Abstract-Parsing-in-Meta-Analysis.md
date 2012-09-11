The process of parsing through abstracts for exclusion/inclusion can be made more automated with thoughtful researcher choices for abstract parsing vocabulary and the `qdap` package's `termco.a` function.

The steps to importing a references library into R and parsing with `termco.a` depend on researcher choices and the citation program the researcher uses (Endnote, Zotero and Jabref [bibtex] are some of the key programs researchers use).  The following series of videos and scripts are meant as a _**choose your own destiny**_ style tutorial rather than a linear sequence of steps to pass through.  The following list is a general pathway a researcher may take (the eventual goal is to get your reference file into either a csv or bibtex format):

The following programs are open source tools used in this tutorial: [Zotero](http://www.zotero.org/), [Jabref](http://jabref.sourceforge.net/)

1. If you use Endnote export your Endnote (.enl) library to Zotero (.ris) [got to step 2]
2. If you use Zotero export you Zotero (.ris) library to bibtex (.bib) format [go to step 3]
3. If you use bibtex (.bib; I use Jabref) export to csv and then import into R

4. Make sure you gathered from non traditional data bases as well (eg [google Scholar](http://scholar.google.com/)) as these may be sources of unpublished work and dissertations.  Because often non significant results are never published and wind up on google scholar, using these works in your analysis can help reduce publication bias.

###Gathering  Reference Search Results from Various Data Bases
[Exporting From Database to Zotero (.ris)]()    
[Exporting From google Scholar to Zotero (.ris)]()    
[Exporting From Database to Jabref (.bib)]()    


###Preparing References for Importing Into R
[Exporting Endnote Library (.enl) to Zotero (.ris)](http://www.youtube.com/watch?v=yBEa5-RbYEA&feature=youtu.be)    
[Exporting Zotero Library (.ris) to Jabref Library (.bib)]()    
[Exporting Jabref Library (.bib) to .csv]()    

###Importing References Into R and Cleaning
Before importing into R it is recommended the researcher examine the data manually and eliminate duplicates from the list.

###Using `qdap` to Analyze Abstracts