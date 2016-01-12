## Introduction

Sometimes we have strong biological assumption on migration, e.g. we know that our animal is a nocturnal migrant. There could be two approaches to work with such a tag:

1. Rerun model with probabilities of over day migration set to 0 (recommended);
2. Use no movement model and just get midday positions by multiplying consequent dawn and dusk positions.

## Scenario 1 - limit day migration to 0
### load data

```{r}
library(FLightR)
# extract initial data from the results object.
load("Result.RData")

all.in<-Result
all.in<-all.in[-which(names(all.in)=="Results")]
```
### restrict probabilities
It is very important to realize here that in ```all.in$Indices$Matrix.Index.Table``` all the movement indices should be related to movements before the current time. For example the first line in the Matrix.Index.Table will show likelihood for the movements between starting point and first twilight.

To properly set 0 for some migrations we should use another index - Main.Index..
```{r}
all.in$Indices$Matrix.Index.Table$Decision[all.in$Indices$Main.Index$proposal.index=='Dusk']<-0
```
### rerun the particle filter

```{r}
nParticles=1e6
Threads= detectCores()-1
a= Sys.time()
Result<-run.particle.filter(all.in, save.Res=F, cpus=min(Threads,6),
                            nParticles=nParticles, known.last=TRUE,
                            precision.sd=25, save.memory=T, k=NA,
                            parallel=T,  plot=T, prefix="pf",
                            extend.prefix=T, cluster.type="SOCK",
                            a=45, b=1500, L=90, adaptive.resampling=0.99, check.outliers=F)
b= Sys.time()
b-a
save(Result, file="Result.nocturnal.migration.RData")
```
## Scenario 2 - no movement model
We can just multiply probabilities of neighboring dusks and dawns. This will definitely be less precise than scenario 1, as we will not use the rest of the points to improve the positions.



