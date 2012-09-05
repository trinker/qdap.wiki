----under construction---------

```r
require(RCurl);library(qdap)
bin <- getBinaryURL("https://dl.dropbox.com/u/61803503/Test2.docx",
           ssl.verifypeer=FALSE)  
con <- file("TEST5.docx", open = "wb")
writeBin(bin, con)
close(con)
dat <- read.transcript("TEST5.docx") 
dat      

delete("TEST5.docx")   
```