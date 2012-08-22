If your transcripts are in a Microsoft Word format this tutorial will demonstrate one procedure for cleaning and importing your data into R for use with `qdap`.  An alternate method, described [here,](https://github.com/trinker/qdap/wiki/Import-Microsoft-Word-Transcript-Into-R-:-shorter-Method) relies on the `read.transcript` function and automates much of the parsing for the researcher.  It is recommended that the researcher use  the [`read.transcript` approach](https://github.com/trinker/qdap/wiki/Import-Microsoft-Word-Transcript-Into-R-:-shorter-Method) and only rely on the method described here if a problem arises with `read.transcript`.

###The following video demonstrates how to clean a Microsoft Word based transcript and read it into R.
------------------------INSERT VIDEO UPON APPROVAL---------------

### Some rich text characters to be aware of include:
<!-- html table generated in R 2.15.1 by xtable 1.7-0 package -->
<!-- Wed Aug 01 22:18:52 2012 -->
<TABLE border=1>
<TR>  <TH> name </TH> <TH> rich char </TH> <TH> replacement </TH>  </TR>
  <TR>  <TD> ellipsis </TD> <TD> … </TD> <TD> ... or (pause)</TD> </TR>
  <TR>  <TD> left curly quote </TD> <TD> “ </TD> <TD>  </TD> </TR>
  <TR>  <TD> right curly quote </TD> <TD> ” </TD> <TD>  </TD> </TR>
  <TR>  <TD> left curly apostrophe </TD> <TD> ‘ </TD> <TD> ' </TD> </TR>
  <TR>  <TD> right curly apostophe </TD> <TD> ’ </TD> <TD> ' </TD> </TR>
  <TR>  <TD> en dash </TD> <TD> – </TD> <TD> ... or (pause)</TD> </TR>
  <TR>  <TD> em dash </TD> <TD> — </TD> <TD> ... or (pause)</TD> </TR>
   </TABLE>
###Bracket types that `bracketX` and `bracketXtract` can parse:
<!-- html table generated in R 2.15.1 by xtable 1.7-0 package -->
<!-- Wed Aug 01 23:11:00 2012 -->
<TABLE border=1>
<TR>  <TH> bracket types </TH> <TH> names </TH>  </TR>
  <TR> <TD> &lt;text&gt;   </TD> <TD> angle </TD> </TR>
  <TR>  <TD> (text) </TD> <TD> round </TD> </TR>
  <TR> <TD> {text} </TD> <TD> curly </TD> </TR>
  <TR>  <TD> [text] </TD> <TD> square </TD> </TR>
   </TABLE>

### R code used in the clean and import video
```r
library(qdap);library(gdata)  

#doc is dependant on the name of the researcher's document
doc <- "TCH 7 Pre-data Les 2,  Year 1, 1-15-09.csv"     

dat1 <- read.csv(doc, header=FALSE,  strip.white = TRUE, sep=",", 
    as.is=FALSE, na.strings= " ") 

truncdf(dat1, 80)
htruncdf(dat1, 15, 80)
htruncdf(dat1)
left.just(htruncdf(dat1, 15, 80), 2)
```
The `bracketX` and `bracketXtract` functions
```r
examp2 <- examp2 <- structure(list(person = structure(c(1L, 2L, 1L, 3L), .Label = c("bob", 
    "greg", "sue"), class = "factor"), text = c("I love chicken [unintelligible]!", 
    "Me too! (laughter) It's so good.[interupting]", "Yep it's awesome {reading}.", 
    "Agreed. {is so much fun}")), .Names = c("person", "text"), row.names = c(NA, 
    -4L), class = "data.frame")    

examp2                                                              
bracketX(examp2$text, 'square')  
bracketX(examp2$text, 'curly')  
bracketX(examp2$text)  
                                              
examp2                                              
bracketXtract(examp2$text, 'square')  
bracketXtract(examp2$text, 'curly')  
bracketXtract(examp2$text)  

paste2(bracketXtract(examp2$text, 'curly'), " ")
```