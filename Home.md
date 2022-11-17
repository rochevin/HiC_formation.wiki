Studying 3D DNA conformation with **Hi-C**.
================

## Tutorial

### Prerequisites

We will work with a lot of various tools so please install
[`conda`](https://docs.conda.io/en/latest/miniconda.html).

`conda` manage tools instalation by the creation of **virtual
environments**, and make it easy to work with tools who need a lot of
dependencies.

### List of tools used during the training

#### Genome browser for Hi-C data (need java)

[`Juicebox`](https://github.com/aidenlab/Juicebox/wiki/Download).

#### Hi-C data analysis/visualisation tool

- [`hicexplorer`](https://hicexplorer.readthedocs.io/en/latest/content/installation.html)
  :
  - `conda create --name hicexplorer hicexplorer=3.6 python=3.8 -c conda-forge -c bioconda`.
- [`cooltools`](https://hicexplorer.readthedocs.io/en/latest/content/installation.html)
  :
  - `conda create --name cooltools cooltools=0.5.2 numpy=1.23.4 python=3.8.13 -c conda-forge -c bioconda`.
- [`juicertools`](https://github.com/aidenlab/juicer/wiki/Download) :
  - Download `juicertools`
    [here](https://s3.amazonaws.com/hicfiles.tc4ga.com/public/juicer/juicer_tools_1.22.01.jar)
  - Download java with conda :
    `conda create --name java-jdk java-jdk=8.0.112 -c conda-forge -c bioconda`

For
[`fanc`](https://vaquerizaslab.github.io/fanc/getting_started.html#installation),
please copy this into a text file named `fanc.yml` :

    name: fanc
    channels:
      - conda-forge
    dependencies:
      - python=3.10.6
      - hdf5=1.12.2
      - pip:
        - fanc==0.9.25

And then : `conda env create -f fanc.yml`

### 3D conformation analysis with Hi-C data

#### Use `pairtools select` to get interaction pairs only from chr17 (cis interactions)

``` bash
pairtools select --nproc-in 12 --nproc-out 12 '(chrom1=="chr17") and (chrom2=="chr17")' HiC-manipA_DIVA.dedup.pairs > HiC-manipA_DIVA_chr17.pairs
```

##### `.hic` generation with `juicertools pre`

``` bash
java -Djava.awt.headless=true -Ddevelopment=false -jar juicer_tools_1.22.01.jar pre -r 2500000,1000000,500000,250000,100000,50000,25000,10000,5000,1000 -k VC,VC_SQRT,KR,SCALE --threads 24 HiC-manipA_DIvA_chr17.dedups.pairs HiC-manipA_DIvA_chr17.hic chrom.size
```

##### `.cool` generation with `cooler cload`

``` bash
bgzip --threads 12 -c HiC-manipA_DIvA_chr17.dedups.pairs > HiC-manipA_DIvA_chr17.dedups.pairs.gz

pairix HiC-manipA_DIvA_chr17.dedups.pairs.gz 
```

``` bash
cooler cload pairix -p 12 chrom.size:1000 HiC-manipA_DIvA_chr17.dedups.pairs.gz HiC-manipA_DIvA_chr17.cool 
```

##### `.mcool` generation with `cooler zoomify`

``` bash
cooler zoomify --balance -p 12 -r 2500000,1000000,500000,250000,100000,50000,25000,10000,5000,1000 HiC-manipA_DIvA_chr17.cool 
```

#### Hi-C file format conversion

``` bash
hicConvertFormat -m HiC-manipA_DIvA_chr17.hic --inputFormat hic --outputFormat cool -o contact_map_manipA_DIvA.mcool --resolutions 0
```

    INFO:numexpr.utils:Note: NumExpr detected 48 cores but "NUMEXPR_MAX_THREADS" not set, so enforcing safe limit of 8.
    INFO:numexpr.utils:NumExpr defaulting to 8 threads.
    INFO:hicexplorer.hicConvertFormat:Converting with hic2cool.
    ##########################
    ### hic2cool / convert ###
    ##########################
    ### Header info from hic
    ... Chromosomes:  ['All', 'chr1', 'chr2', 'chr3', 'chr4', 'chr5', 'chr6', 'chr7', 'chr8', 'chr9', 'chr10', 'chr11', 'chr12', 'chr13', 'chr14', 'chr15', 'chr16', 'chr17', 'chr18', 'chr19', 'chr20', 'chr21', 'chr22', 'chrX']
    ... Resolutions:  [2500000, 1000000, 500000, 250000, 100000, 50000, 25000, 10000, 5000, 1000]
    ... Normalizations:  ['VC', 'VC_SQRT', 'KR', 'SCALE']
    ... Genome:  OUT/chrom.size
    ### Converting
    ... Resolution 2500000 took: 0.04593014717102051 seconds.
    ... Resolution 1000000 took: 0.05594468116760254 seconds.
    ... Resolution 500000 took: 0.08322954177856445 seconds.
    ... Resolution 250000 took: 0.17272639274597168 seconds.
    ... Resolution 100000 took: 0.6181228160858154 seconds.
    ... Resolution 50000 took: 1.4236094951629639 seconds.
    ... Resolution 25000 took: 2.738147735595703 seconds.
    ... Resolution 10000 took: 5.375180244445801 seconds.
    ... Resolution 5000 took: 8.947916507720947 seconds.
    ... Resolution 1000 took: 26.072087049484253 seconds.
    ### Finished! Output written to: contact_map_manipA_DIvA_0.mcool
    ... This file is higlass compatible.

``` bash
cooler zoomify --balance -p 12 -r 2500000,1000000,500000,250000,100000,50000,25000,10000 contact_map_manipA_DIvA_10000.cool
```

##### <img src="/tmp/Rtmp2aPU6n/file7a996c91f7b8.png" style="height:0.7em" /> <span style="color:red">DOES NOT WORK.</span>

``` bash
cooler zoomify --balance -p 12 -r 1000000,500000,100000,50000,10000 contact_map_manipA_DIvA_10000.cool
```

> `cooler` create lower resolution with higher resolution bins ;
> `hicexplorer` just export hic resolutions in mcool file.

#### Contacts vs distance

``` bash
hicPlotDistVsCounts -m HiC-manipA_DIvA_chr17.mcool::/resolutions/100000 HiC-manipA_OHT_chr17.mcool::/resolutions/100000 -o counts_vs_dist_chr17_DIVA_OHT.png --labels 'DIVA' 'OHT' --maxdepth 20000000 --plotsize 5 4.2
```

Parameters:

- `-m`: input file (work with `.mcool`,`.cool` and `.h5`)
  - To extract a specific resolution with `.mcool`:
    `myfile.mcool::/resolutions/100000`
- `--maxdepth 20000000`:Maximum distance from diagonal to use.
- `-o`: output file with format specified as : `.png`, `.pdf`
- `--perchr`: Computes distance versus Hi-C counts for each chromosome.
- `--chromosomeExclude`: Exclude the given list of chromosomes.
- `--domains`: Bed file with domains coordinates: intra-domains instead
  of intra chromosomal counts.
- `--outFileData`: If given, the data underlying the plots is saved on
  this file.

> Note: Data is probably smoothed, so if you want raw data you can use
> `cooler expected-cis`.

#### Genomic compartment (A/B)

#### Saddle-plots

##### `cooltools`

``` bash
cooltools expected-cis -o HiC-manipA_DIvA_chr17.expected_cooltools -c 100000 HiC-manipA_DIvA_chr17.mcool::/resolutions/100000
```

``` bash
cooltools saddle -t cis -n 50 -o HiC-manipA_DIvA_chr17.saddle_cooltools --fig pdf HiC-manipA_DIvA_chr17.mcool::/resolutions/100000 HiC-manipA_DIvA_chr17.eigen_cooltools.cis.vecs.tsv::E1 HiC-manipA_DIvA_chr17.expected_cooltools --qrange 0.02 0.98
```

Parameters:

- `-t`: Type of the contacts to aggregate cis \| trans.
- `-n`: number of bins.
- `--fig` output file format (`pdf`).
- `-o` : output prefix.
- `--qrange`: Low and high values used for quantile bins.
  - if `qrange`=(0.02, 0.98) the lower bin would start at the 2nd
    percentile and the upper bin would end at the 98th percentile of the
    genome-wide signal.

``` r
require(tidyverse)
require(reticulate)
np <- import("numpy")

npz1 <- np$load("../HiC-manipA_DIvA_chr17.saddle_cooltools.saddledump.npz")
data_plot_npz <- npz1$f[["saddledata"]] %>% reshape2::melt()
binedge <- enframe(npz1$f[["binedges"]])


p1 <- data_plot_npz %>%
  mutate(value = ifelse(value>2,2,value)) %>%
  ggplot(aes(Var1,Var2,fill=value)) + geom_tile() + scale_fill_gradient2(low="blue",high="red",mid="white",midpoint=1,limits=c(0,2)) +coord_cartesian(expand=F)
p2 <- binedge %>% ggplot(aes(x=name,y=value)) + geom_bar(stat = "identity") +coord_cartesian(expand=F)

require(patchwork)
p2 + p1 + plot_layout(nrow=2,heights = c(0.1,0.9))
```

<img src="Home_files/figure-gfm/unnamed-chunk-1-1.png" style="display: block; margin: auto;" />

##### FAN-C (not working)

`fanc compartments -e fanc_example_1mb.ab_profile.png HiC-manipA_DIvA_chr17.hic@100kb fanc_example_1mb.ab`

#### Topologically Associating Domains (TAD)

##### `arrowhead`

``` bash
java -jar juicer_tools_1.22.01.jar arrowhead -r 5000 -k KR --threads 12 HiC-manipA_DIvA_chr17.hic HiC-manipA_DIvA_chr17.arrowhead_juicer
```

Parameters:

- `-r` which resolution I want to use to detect TADs : try :
  5000,10000,25000,100000
- `-k` which normalization use to compute TAD (use `KR`).

##### `hicexplorer`

``` bash
  hicFindTADs -m HiC-manipA_DIvA_chr17.mcool::/resolutions/50000 --outPrefix manipA_DIvA_chr17.50kb.insulation_hicexplorer --minDepth 150000 --maxDepth 300000 --thresholdComparisons 0.05 --delta 0.01 --correctForMultipleTesting fdr -p 24
```

Parameters:

- `--minDepth` and `--maxDepth`: Minimum/maximum window length (in bp)
  to be considered to the left and to the right of each Hi-C bin.
- `--thresholdComparisons`: P-value threshold.
- `--correctForMultipleTesting`: which correction use (`fdr`).
- `--delta`: Compute a difference between a bin and his neighbors.
  Higher delta threshold values produce more conservative boundary
  estimations.

Conversion from `bed` to `bedpe`:

``` bash
awk -v FS='\t' -v OFS='\t' '{print $1,$2,$3,$1,$2,$3,$4,$5,$6,$7,$8,$9}' manipA_DIvA_chr17.50kb.insulation_hicexplorer_domains.bed > manipA_DIvA_chr17.50kb.insulation_hicexplorer_domains.bedpe
```

##### `cooltools`

``` bash
coltools insulation -p 24 -o HiC-manipA_DIvA_chr17.insulation_cooltools.bedpe --bigwig HiC-manipA_DIvA_chr17.mcool::/resolutions/10000 10000 50000 100000
```

``` bash
awk -v FS='\t' -v OFS='\t' 'BEGIN{print "#chr1\tx1\tx2\tchr2\tx2\ty2\tname\tscore\tstrand1\tstrand2"}; $NF == "True" {print $1,$2,$3,$1,$2,$3,".",".",".","."}' HiC-manipA_DIvA_chr17.insulation_cooltools.bedpe > HiC-manipA_DIvA_chr17.insulation_cooltools_100000.bedpe
awk -v FS='\t' -v OFS='\t' 'BEGIN{print "#chr1\tx1\tx2\tchr2\tx2\ty2\tname\tscore\tstrand1\tstrand2"}; $NF-1 == "True" {print $1,$2,$3,$1,$2,$3,".",".",".","."}' HiC-manipA_DIvA_chr17.insulation_cooltools.bedpe > HiC-manipA_DIvA_chr17.insulation_cooltools_50000.bedpe
awk -v FS='\t' -v OFS='\t' 'BEGIN{print "#chr1\tx1\tx2\tchr2\tx2\ty2\tname\tscore\tstrand1\tstrand2"}; $NF-2 == "True" {print $1,$2,$3,$1,$2,$3,".",".",".","."}' HiC-manipA_DIvA_chr17.insulation_cooltools.bedpe > HiC-manipA_DIvA_chr17.insulation_cooltools_10000.bedpe
```

#### Loop calling

##### `cooltools.api.dotfinder`

`dotfinder` search for loop on O/E matrix because loop are “unexpected”
interactions based on distance only

``` bash
cooltools expected-cis -o HiC-manipA_DIvA_chr17.expected_10kb_cooltools HiC-manipA_DIvA_chr17.mcool::/resolutions/10000
```

``` bash
cooltools dots -p 24 HiC-manipA_DIvA_chr17.mcool::/resolutions/10000 HiC-manipA_DIvA_chr17.expected_10kb_cooltools -o HiC-manipA_DIvA_chr17.dot_cooltools.bedpe
```

##### `hicexplorer`

``` bash
hicDetectLoops -m HiC-manipA_DIvA_chr17.mcool::/resolutions/10000 -o HiC-manipA_DIvA_chr17.dot_hicexplorer.bedpe --maxLoopDistance 2000000 --windowSize 10 --peakWidth 6 --pValuePreselection 0.05 --pValue 0.05 --threads 24
```

Parameters:

- `--peakWidth`: The width of the peak region in bins.
- `--windowSize`: All values from this region are tested against the
  peak region for significant difference.
- `--maxLoopDistance`: Maximum genomic distance of a loop.

> No results found for me on `chr17`

#### Aggregate analyses (APA)

##### `apa` from `juicertools`

``` bash
java -jar juicer_tools_1.22.01.jar apa -r 10000 -k KR -w 10 -c chr17 HiC-manipA_DIvA_chr17.hic HiC-manipA_DIvA_chr17.dot_cooltools.bedpe HiC-manipA_DIvA_chr17.apa_juicertools --threads 1
```

Parameters:

- `-r` which resolution I want to use to make my apa.
- `-k` which normalization use to compute TAD (use `KR`).
- `--threads 1`: must be precised if not will bug.
- `-w` number of bins around the center.
- `-c` which chromosome, can be multiple: `-c chr17,chr18`.

> `apa` cannot be run on O/E matricex, so you may see the diagonal.

<img src="../HiC_formation/imgs/APA.png" width="50%" style="display: block; margin: auto;" />

##### `pileup` from `cooltools`

``` bash
cooltools pileup HiC-manipA_DIvA_chr17.mcool::/resolutions/10000 HiC-manipA_DIvA_chr17.dot_cooltools.bedpe --flank 300000 --expected HiC-manipA_DIvA_chr17.expected_10kb_cooltools -o HiC-manipA_DIvA_chr17.apa_cooltools.npz --aggregate mean --features-format BEDPE
```

``` r
require(tidyverse)
require(reticulate)
np <- import("numpy")

npz1 <- np$load("../HiC-manipA_DIvA_chr17.apa_cooltools.npz")
data_plot_npz <- npz1$f[["pileup"]] %>% reshape2::melt()

p1 <- data_plot_npz %>%
  mutate(logval=log2(value)) %>% 
  mutate(logval = ifelse(logval>1,1,logval)) %>%
  ggplot(aes(Var1,Var2,fill=logval)) + geom_tile() + scale_fill_gradient2(low="blue",high="red",mid="white",midpoint=0,limits=c(-1,1)) +coord_cartesian(expand=F)
p1
```

<img src="Home_files/figure-gfm/unnamed-chunk-3-1.png" style="display: block; margin: auto;" />

##### `pileup` from `cooltools` for `TADs`

``` bash
cooltools pileup HiC-manipA_DIvA_chr17.mcool::/resolutions/10000 manipA_DIvA_chr17.50kb.insulation_hicexplorer_boundaries.bed --flank 1000000 --expected HiC-manipA_DIvA_chr17.expected_10kb_cooltools -o HiC-manipA_DIvA_chr17.TAD_apa_cooltools.npz --aggregate mean --features-format BED
```

``` r
require(tidyverse)
require(reticulate)
np <- import("numpy")

npz1 <- np$load("../HiC-manipA_DIvA_chr17.TAD_apa_cooltools.npz")
data_plot_npz <- npz1$f[["pileup"]] %>% reshape2::melt()

p1 <- data_plot_npz %>%
  mutate(logval=log2(value)) %>% 
  mutate(logval = ifelse(logval>1,1,logval)) %>%
  ggplot(aes(Var1,Var2,fill=logval)) + geom_tile() + scale_fill_gradient2(low="blue",high="red",mid="white",midpoint=0,limits=c(-1,1)) +coord_cartesian(expand=F)
p1
```

<img src="Home_files/figure-gfm/unnamed-chunk-4-1.png" style="display: block; margin: auto;" />

##### `aggregate` from `fanc`

``` bash
fanc aggregate -p HiC-manipA_DIvA_chr17.apa_fanc.pdf -m HiC-manipA_DIvA_chr17.apa_fanc.txt --expected-norm --log --pixels 60 HiC-manipA_DIvA_chr17.hic@10kb HiC-manipA_DIvA_chr17.dot_cooltools_nohead.bedpe HiC-manipA_DIvA_chr17.apa_fanc.agg
```

Parameters:

- `--expected-norm` and `--log` will plot Log2 ratio between
  observed/expected interaction.
- `--pixels`: number of pixels to plot around the location.
- `-p`: I want a plot.
- `-m`: I want the output as a text matrix (for `R` plot).
- `HiC-manipA_DIvA_chr17.hic@10kb`: in fanc, the resolution can be
  specified with `myfile.hic@10kb`

``` r
data_plot <- "../HiC-manipA_DIvA_chr17.apa_fanc.txt" %>% read.delim(header=F,sep=" ") 
colnames(data_plot) <- rownames(data_plot) <- 1:ncol(data_plot)
data_plot <- data_plot %>% as.matrix() %>% reshape2::melt()


p2 <- data_plot %>%
  mutate(value = ifelse(value>1,1,value)) %>%
  ggplot(aes(Var1,Var2,fill=value)) + geom_tile() + scale_fill_gradient2(low="blue",high="red",mid="white",midpoint=0,limits=c(-1,1)) +coord_cartesian(expand=F)

p2
```

<img src="Home_files/figure-gfm/unnamed-chunk-5-1.png" style="display: block; margin: auto;" />

##### `hicAggregateContacts` from `hicexplorer`

``` bash
hicAggregateContacts --matrix HiC-manipA_DIvA_chr17.mcool::/resolutions/100000 --BED manipA_DIvA_chr17.100kb.insulation_hicexplorer_boundaries.bed --outFileName manipA_DIvA_chr17.100kb.insulation_hicexplorer_boundaries --numberOfBins 30 --operationType mean --transform obs/exp --mode intra-chr
```

Parameters:

- `--BED`: Interactions between regions in this BED file are plotted.
- `--BED2`: can be used to compute interactions between BED/BED2.
- `--mode` intra/inter/all combination of interactions are plotted
- `--numberOfBins`: Number of bins to include in the submatrix.
- `--operationType`: Type of the operation to be applied to summerize
  the submatrices into a single matrix.
- `--transform`: Type of transformation for the matrix. `total-counts`
  for observed matrix and `obs/exp` to get observed over expected.

``` bash
hicAggregateContacts --matrix HiC-manipA_OHT.dedup.mcool::/resolutions/100000 --BED DSB.bed --outFileName DSB_interactions.png --numberOfBins 10 --operationType mean --transform obs/exp --mode all
```

<img src="../HiC_formation/imgs/DSB_interactions.png" width="35%" style="display: block; margin: auto;" />

## Bonus: `R` analysis

### Use an [`HiTC::HTCexp`](https://bioconductor.org/packages/release/bioc/html/HiTC.html) to manipulate genomic Hi-C data in `R`

#### Load data

``` r
binSize <- 100000
STRAWi <- glue::glue("../HiC_group_meeting_files/straw_NONE_DIvA_manipA_chr1_chr1_{binSize/1e3}kb.txt.gz")
datai <- glue::glue("zcat {STRAWi}") %>% 
  data.table::fread(sep='\t',header=F) %>% 
  as.matrix()
```

    ## Taking input= as a system command ('zcat ../HiC_group_meeting_files/straw_NONE_DIvA_manipA_chr1_chr1_100kb.txt.gz') and a variable has been used in the expression passed to `input=`. Please use fread(cmd=...). There is a security concern if you are creating an app, and the app could have a malicious user, and the app is not running in a secure environment; e.g. the app is running as root. Please read item 5 in the NEWS file for v1.11.6 for more information and for the option to suppress this message.

``` r
datai %>% head
```

    ##          V1     V2  V3
    ## [1,]      0      0   2
    ## [2,]      0 100000   2
    ## [3,] 100000 100000  20
    ## [4,]      0 200000   3
    ## [5,] 100000 200000   9
    ## [6,] 200000 200000 112

#### Create square sparse matrix

``` r
chrendi<-seqlengths(seqinfo(BSgenome.Hsapiens.UCSC.hg19::BSgenome.Hsapiens.UCSC.hg19)["chr1"])
binendi<-ceiling(chrendi/binSize)
```

``` r
data.Mati<-sparseMatrix(i=(datai[,1]/binSize)+1,j=(datai[,2]/binSize)+1,x=datai[,3])
data.MatSymi<-data.Mati+t(data.Mati)
diag(data.MatSymi)<-diag(data.MatSymi)/2
rm(data.Mati,datai)
```

#### Create Genomic ranges (`GRanges`) for indices

``` r
starti<-seq(1,chrendi,by=binSize)
endi<-c(seq(binSize,chrendi,by=binSize),chrendi)
chri.GR<-GRanges("chr1",IRanges(starti,endi))
names(chri.GR)<-paste0("bin",1:length(chri.GR))
```

#### Create the `HTCexp` object

``` r
HTC<-HiTC::HTCexp(data.MatSymi,chri.GR,chri.GR)
HTC
```

    ## HTCexp object
    ## Focus on genomic region [chr1:1-249250621]
    ## Matrix of Interaction data: [2493-2493]

#### Extract a sub-region (sub-matrix)

``` r
HiTC::extractRegion(HTC, c(1,2), "chr1", from=1, to=1000000) %>%
  HiTC::intdata()
```

    ## 10 x 10 sparse Matrix of class "dgCMatrix"
    ##                                        
    ## bin1  2  2   3 . .  .  .    .    .    .
    ## bin2  2 20   9 . .  .  1    .    .    .
    ## bin3  3  9 112 . .  2  2    .    .    .
    ## bin4  .  .   . . .  .  .    .    .    .
    ## bin5  .  .   . . .  1  .    .    .    .
    ## bin6  .  .   2 . 1 25  .    .    .    .
    ## bin7  .  1   2 . .  . 11   29   13    6
    ## bin8  .  .   . . .  . 29 1934  481  163
    ## bin9  .  .   . . .  . 13  481 4761 1043
    ## bin10 .  .   . . .  .  6  163 1043 5650

#### Matrix balancing normalization

``` r
HTCnorm <- HiTC::normICE(HTC, max_iter=10)
```

#### Get Observed/Expected values

``` r
HTCnorm <- HiTC::normPerExpected(HTCnorm, method="loess")
```

#### Extract chromosome informations

``` r
#Genomic informations
Chr.V <- "chr1"
binSize <- 100000
# Get the chrom size
SeqInfo=seqinfo(BSgenome.Hsapiens.UCSC.hg19::BSgenome.Hsapiens.UCSC.hg19)
# Build the bins of all genome
my.ranges <- tileGenome(SeqInfo[Chr.V],tilewidth=binSize, cut.last.tile.in.chrom=TRUE) %>%
  sortSeqlevels() %>% sort()
my.ranges <- my.ranges %>% plyranges::mutate(idx = 1:length(my.ranges))
indices_ranges <- my.ranges %>% as_tibble() %>% dplyr::select(seqnames,start,idx)
```

#### Load data

``` r
one_chr_res <- list.files("../HiC_group_meeting_files/",pattern=glue::glue("{Chr.V}_{binSize/1e3}kb"),full.names = T) %>% str_subset("manipA")
one_chr_res
```

    ## [1] "../HiC_group_meeting_files//straw_NONE_DIvA_manipA_chr1_chr1_100kb.txt.gz"
    ## [2] "../HiC_group_meeting_files//straw_NONE_OHT_manipA_chr1_chr1_100kb.txt.gz"

``` r
res_hic <- lapply(one_chr_res,function(x){
  as_tibble(data.table::fread(cmd=glue::glue("zcat {x}"),sep='\t',header=F)) %>% set_names(c("bin1","bin2","value"))
  
}) %>% setNames( str_extract(one_chr_res,"DIvA|OHT"))  %>% bind_rows(.id="cond") 

res_hic <- res_hic %>% pivot_wider(names_from = cond, values_from = value)

names_cond <- res_hic %>% dplyr::select(-1:-2) %>% colnames()
names_cond <- rep(0,length(names_cond)) %>% setNames(names_cond)%>% as.list()

res_hic <- res_hic %>% replace_na(names_cond)
```

``` r
res_hic %>% head()
```

    ## # A tibble: 6 × 4
    ##     bin1   bin2  DIvA   OHT
    ##    <int>  <int> <int> <int>
    ## 1      0      0     2     1
    ## 2      0 100000     2     2
    ## 3 100000 100000    20    32
    ## 4      0 200000     3     4
    ## 5 100000 200000     9    13
    ## 6 200000 200000   112   105

#### Create `InteractionSet` object

``` r
library(InteractionSet)
gi <- GInteractions((res_hic$bin1/binSize)+1, (res_hic$bin2/binSize)+1,my.ranges)

iset <- InteractionSet(as.matrix(dplyr::select(res_hic,c(-1,-2))), gi)
total_reads <- colSums(assay(iset))

iset$totals <- total_reads
```

``` r
gi
```

    ## GInteractions object with 1606446 interactions and 0 metadata columns:
    ##             seqnames1             ranges1     seqnames2             ranges2
    ##                 <Rle>           <IRanges>         <Rle>           <IRanges>
    ##         [1]      chr1            1-100000 ---      chr1            1-100000
    ##         [2]      chr1            1-100000 ---      chr1       100001-200000
    ##         [3]      chr1       100001-200000 ---      chr1       100001-200000
    ##         [4]      chr1            1-100000 ---      chr1       200001-300000
    ##         [5]      chr1       100001-200000 ---      chr1       200001-300000
    ##         ...       ...                 ... ...       ...                 ...
    ##   [1606442]      chr1 238300001-238400000 ---      chr1 249200001-249250621
    ##   [1606443]      chr1 238800001-238900000 ---      chr1 249200001-249250621
    ##   [1606444]      chr1 239300001-239400000 ---      chr1 249200001-249250621
    ##   [1606445]      chr1 243300001-243400000 ---      chr1 249200001-249250621
    ##   [1606446]      chr1 245500001-245600000 ---      chr1 249200001-249250621
    ##   -------
    ##   regions: 2493 ranges and 1 metadata column
    ##   seqinfo: 1 sequence from hg19 genome

``` r
iset
```

    ## class: InteractionSet 
    ## dim: 1606446 2 
    ## metadata(0):
    ## assays(1): ''
    ## rownames: NULL
    ## rowData names(0):
    ## colnames(2): DIvA OHT
    ## colData names(1): totals
    ## type: GInteractions
    ## regions: 2493

### Use an [`InteractionSet`](https://bioconductor.org/packages/release/bioc/html/InteractionSet.html) to manipulate genomic Hi-C data in `R`

#### Extract a sub-region (sub-matrix)

``` r
my_region <- GRanges("chr1:1-1000000")
out <- linkOverlaps(iset, my_region) # extract bin corresponding to filters 
out
```

    ## DataFrame with 22 rows and 3 columns
    ##         query  subject1  subject2
    ##     <integer> <integer> <integer>
    ## 1           1         1         1
    ## 2           2         1         1
    ## 3           3         1         1
    ## 4           4         1         1
    ## 5           5         1         1
    ## ...       ...       ...       ...
    ## 18         18         1         1
    ## 19         19         1         1
    ## 20         20         1         1
    ## 21         21         1         1
    ## 22    1277418         1         1

``` r
sub_iset <- iset[out$query]
sub_iset
```

    ## class: InteractionSet 
    ## dim: 22 2 
    ## metadata(0):
    ## assays(1): ''
    ## rownames: NULL
    ## rowData names(0):
    ## colnames(2): DIvA OHT
    ## colData names(1): totals
    ## type: GInteractions
    ## regions: 2493

- Generate `.mcool` and load it on python with `cooler`.
- Manipulate matrices with `numpy`.
- Compute HiC tools with `cooltools`.
- Visualization with `matplotlib` (Static) or `HiGlass` (interactive).

``` python
import numpy as np
import pandas as pd
import cooler
### to load a cooler with a specific resolution use the following syntax:
clr = cooler.Cooler('../HiC_group_meeting_files/test.mcool::resolutions/1000000')


clr.matrix(balance=False)[:]
    
```

    ## array([[1169236,   94780,   21339, ...,      47,      46,      11],
    ##        [  94780, 1644923,   52554, ...,      78,      57,      20],
    ##        [  21339,   52554, 1097419, ...,      24,      42,       9],
    ##        ...,
    ##        [     47,      78,      24, ..., 2030235,   53138,    3598],
    ##        [     46,      57,      42, ...,   53138, 1894086,   44189],
    ##        [     11,      20,       9, ...,    3598,   44189,  428149]],
    ##       dtype=int32)

``` python
clr.matrix(balance=False).fetch(( "chr1",1,1000000))
```

#### Load Genomic Positions `.bed`

``` r
require(plyranges)
gamma_domains80 <- "../HiC_group_meeting_files/BLESS_80best_JunFragPE_Rmdups_pm500bp.bed" %>% 
  read_bed() %>% anchor_center() %>% mutate(width=1000000) %>% 
  filter(seqnames =="chr1")
```

#### Extract sub-matrix for each position (working with `HiTC::HTCexp` object)

``` r
extractCounts <- function(bed,HTC){
  overlaps <- findOverlaps(bed,x_intervals(HTC)) #<<
  i <- subjectHits(overlaps)
  intdata(HTC)[i,i] %>% round()
}

res.HiC <- 1:length(gamma_domains80) %>% map(function(i){
  extractCounts(gamma_domains80[i],HTC)
})

res.HiC <- res.HiC%>% plyr::compact()
res.HiC <- Reduce("+",res.HiC) #<<
colnames(res.HiC) <- rownames(res.HiC) <- 1:ncol(res.HiC)
res.HiC %>% as.matrix()
```

    ##        1     2     3     4     5     6     7     8     9    10    11
    ## 1  47966 12066  4652  3846  2849  2281  1269   903   832   680   570
    ## 2  12066 54716 11830  5907  5662  3094  1515  1210  1109   978   827
    ## 3   4652 11830 48983 13535  8369  4104  1933  1292  1177  1018   865
    ## 4   3846  5907 13535 56669 13946  5952  2335  1794  1499  1307  1272
    ## 5   2849  5662  8369 13946 52578 12407  3045  2236  1970  1743  1741
    ## 6   2281  3094  4104  5952 12407 52423 10775  4237  3840  3256  3277
    ## 7   1269  1515  1933  2335  3045 10775 47159 11732  6490  4726  4036
    ## 8    903  1210  1292  1794  2236  4237 11732 49619 13526  6905  4541
    ## 9    832  1109  1177  1499  1970  3840  6490 13526 57470 15295  8041
    ## 10   680   978  1018  1307  1743  3256  4726  6905 15295 56099 13379
    ## 11   570   827   865  1272  1741  3277  4036  4541  8041 13379 52166

#### plot heatmap with `ggplot2`

``` r
p1 <- res.HiC %>% as.matrix() %>% reshape2::melt() %>% #<<
  ggplot(aes(x=Var1,y=Var2,fill=log10(value))) + geom_tile() +
  xlab("bin2") + ylab("bin2") +theme_classic() + scale_fill_gradient(low="white",high="red")
print(p1)
```

![](Home_files/figure-gfm/plot-label-1.png)<!-- -->

``` r
res.HiC.OHT <- 1:length(gamma_domains80) %>% map(function(i){
  extractCounts(gamma_domains80[i],HTCOHT)
})

res.HiC.OHT <- res.HiC.OHT%>% plyr::compact()
res.HiC.OHT <- Reduce("+",res.HiC.OHT) 
colnames(res.HiC.OHT) <- rownames(res.HiC.OHT) <- 1:ncol(res.HiC.OHT)
```

``` r
DiffOHTDIVA <- log2(res.HiC.OHT/res.HiC) %>% #<<  
  as.matrix() %>% reshape2::melt()
```

``` r
maxval <- max(DiffOHTDIVA$value)
p2 <- DiffOHTDIVA %>%
  ggplot(aes(x=Var1,y=Var2,fill=value)) +
  geom_tile() +
  xlab("bin2") + ylab("bin2") +theme_classic() +
  scale_fill_gradient2(low="blue",mid = "black",high="yellow",midpoint = 0,limits = c(-maxval,maxval))
print(p2)
```

<img src="Home_files/figure-gfm/unnamed-chunk-21-1.png" style="display: block; margin: auto;" />

### Using `InteractionSet` classe

``` r
res_sub_hic <- 1:length(gamma_domains80) %>% map(function(i){
  startpos <- my.ranges %>% filter_by_overlaps(gamma_domains80[i]) %>% as_tibble() %>% slice(1) %>% pull(start)
  
  out <- linkOverlaps(iset, gamma_domains80[i]) 
  
  siset <- iset[out$query]
  cbind(pos1=(start(anchors(siset)$first)-startpos+1),
        pos2=(start(anchors(siset)$second)-startpos+1),
        assay(siset))  %>% as_tibble()
}) %>% setNames(gamma_domains80$name) %>% bind_rows(.id="DSB")

res_sub_hic <- res_sub_hic %>%
  gather(key=Condition,value=value,-DSB:-pos2) %>% 
  group_by(pos1,pos2,Condition) %>% summarise(value = sum(value)) #<<
```

``` r
p3 <- res_sub_hic %>% 
  ggplot(aes(x=pos1,y=pos2,fill=log10(value))) + geom_tile() +
  xlab("bin2") + ylab("bin2") +theme_classic() + scale_fill_gradient(low="white",high="red") +facet_grid(~Condition) + theme(axis.ticks = element_blank(),axis.text = element_blank())
print(p3)
```

<img src="Home_files/figure-gfm/unnamed-chunk-23-1.png" style="display: block; margin: auto;" />

``` r
res_sub_hic_2 <- rbind(
  res_sub_hic,
  res_sub_hic %>% filter(pos1!=pos2) %>% dplyr::rename("pos3"=pos2) %>% dplyr::rename("pos1"=pos3,"pos2"=pos1)
) 

p4 <- res_sub_hic_2 %>% 
  ggplot(aes(x=pos1,y=pos2,fill=log10(value))) + geom_tile() +
  xlab("bin2") + ylab("bin2") +theme_classic() + scale_fill_gradient(low="white",high="red")+facet_grid(~Condition) +theme(axis.ticks = element_blank(),axis.text = element_blank())
print(p4)
```

<img src="Home_files/figure-gfm/unnamed-chunk-24-1.png" style="display: block; margin: auto;" />
