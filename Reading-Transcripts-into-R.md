----under construction---------

```r
library(qdap)
url_dl("transcript1.docx")
dat1 <- read.transcript("transcript1.docx") 
dat1 <- read.transcript("transcript1.docx", quote2bracket = c("f", "y")) 
dat1      

url_dl("transcript2.docx")
dat2 <- read.transcript("transcript2.docx")         #error
dat2 <- read.transcript("transcript2.docx", sep="-") 
dat2      

url_dl("transcript3.docx")
dat3 <- read.transcript("transcript3.docx")         #error
dat3 <- read.transcript("transcript3.docx", skip=1) 
dat3      


#tidy up and delete everything
lapply(c("transcript1.docx", "transcript2.docx","transcript3.docx"), delete)   
```