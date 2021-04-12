Information on snakemake


### Chunk file
To run the pipeline on chunks you can use your feature annotation file to create chunking file for the snakemake pipeline.

Below is the R code to create such a chunking file. You can put the numbers of genes per chunk yourself (currently 50).



```
library(matrixStats)

#### gene annotation
geneAnnot = read.delim("./featureAnnotation.tsv",as.is=T)
testCombinations = NULL

#
nGenes = 50
startPos = 0
endOffset = 1000000000

sink("./LCL_Feature_Chunks.txt")
for(chr in unique(geneAnnot$Chr)){
  #print(chr)
 
  annotationRel = geneAnnot[which(geneAnnot$Chr==chr),]
 
  annotationRel = annotationRel[order(annotationRel$Start,annotationRel$End),]
 
  ##First go through the list to fix genes to they all touch.
  annotationRel$Start[1] = startPos
  for(i in 2:nrow(annotationRel)){
    if(i == nrow(annotationRel)){
      annotationRel$End[i] = annotationRel$End[i]+endOffset
    }
    #If "overlapping" than we don't need to do anything.
    if((annotationRel$Start[i]>annotationRel$End[i-1])){
      #print(i)
      distance = (annotationRel$Start[i]-annotationRel$End[i-1])/2
      annotationRel$Start[i] = ceiling(annotationRel$Start[i]-distance)
      annotationRel$End[i-1] = floor(annotationRel$End[i-1]+distance)
    }

  }
 
  chunks = seq(1, nrow(annotationRel),nGenes)
  #Need to add the last one as a seperate entry.
  if(chunks[length(chunks)] < nrow(annotationRel)){
    chunks = c(chunks,(nrow(annotationRel)+1))
  }
 
  for(i in 1:(length(chunks))-1){
    print(paste(chr,":",annotationRel$Start[chunks[i]],"-",annotationRel$End[(chunks[i+1]-1)],sep=""))
  }
}
sink()
```