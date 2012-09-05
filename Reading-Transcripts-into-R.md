----under construction---------

```r
require(RCurl);library(qdap)
bin <- getBinaryURL("https://dl.dropbox.com/u/61803503/trancript1.docx",
           ssl.verifypeer=FALSE)  
con <- file("trans1.docx", open = "wb")
writeBin(bin, con)
close(con)
dat <- read.transcript("trans1.docx") 
dat      

delete("trans2.docx")   
```