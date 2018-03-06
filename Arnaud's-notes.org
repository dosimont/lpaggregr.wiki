**** Discussions Damien, Lpaggreg
Following https://github.com/dosimont/lpaggregr/wiki/Lucas'-notes
***** Redoing what Lucas and Damien did in Barcelona
Following https://github.com/dosimont/lpaggregr/wiki/Lucas'-notes

#+begin_src R :results output :session *R* :exports both :dir
/home/alegrand/Work/R/Dosimont/lpaggregr-example
library(lpaggregr)
t <- parsepjdump("nemo.exe.128tasks.chop1.clustered.counters-only.pjdump")
#+end_src

#+RESULTS:
#+begin_example
Le chargement a nécessité le package : sqldf
Le chargement a nécessité le package : gsubfn
Le chargement a nécessité le package : proto
Le chargement a nécessité le package : RSQLite
Le chargement a nécessité le package : dplyr

Attachement du package : ‘dplyr’

The following objects are masked from ‘package:stats’:

    filter, lag

The following objects are masked from ‘package:base’:

    intersect, setdiff, setequal, union

Le chargement a nécessité le package : ggplot2
Le chargement a nécessité le package : reshape2
Le chargement a nécessité le package : RColorBrewer
Le chargement a nécessité le package : digest
Le chargement a nécessité le package : treemap
Le chargement a nécessité le package : gplots

Attachement du package : ‘gplots’

The following object is masked from ‘package:stats’:

    lowess
Warning message:
In parsepjdump("nemo.exe.128tasks.chop1.clustered.counters-only.pjdump") :
  NAs introduits lors de la conversion automatique
#+end_example

A bit slow. Maybe =readr= would help.

#+begin_src R :results output :session *R* :exports both
str(t)
#+end_src

#+RESULTS:
#+begin_example
List of 2
 $ data     :'data.frame':	1675685 obs. of  8 variables:
  ..$ Nature    : Factor w/ 2 levels "Container","Variable": 2 2 2 2 2 2
2 2 2 2 ...
  ..$ ResourceId: Factor w/ 522 levels "0","1.1","1.1.1",..: 100 100 100
100 100 100 100 100 100 100 ...
  ..$ Type      : Factor w/ 25 levels "(PAPI_BR_CN) Cond branch",..: 19
19 19 5 5 5 5 5 5 5 ...
  ..$ Start     : num [1:1675685] 4.52 9.54 13.68 4.52 4.53 ...
  ..$ End       : num [1:1675685] 9.54 13.68 13.68 4.53 4.53 ...
  ..$ Duration  : num [1:1675685] 5.012842 4.141051 0 0.004377 0.000278 ...
  ..$ Depth     : Factor w/ 1090846 levels "0","0.000000",..: 3 316107 2
2 342535 195715 58542 342580 729003 630273 ...
  ..$ Value     : num [1:1675685] 1 2 0 0 210787 ...
 $ resources:'data.frame':	522 obs. of  2 variables:
  ..$ ResourceId: Factor w/ 1090846 levels "0","0.000000",..: 1 1090846
1090845 1090742 107206 107207 107208 1090741 103545 103546 ...
  ..$ ParentId  : Factor w/ 522 levels "0","1.1","1.1.1",..: 1 1 522 521
418 98 99 521 417 95 ...
#+end_example

#+begin_src R :results output :session *R* :exports both
t$data %>%
    filter(Type %in% c('(PAPI_TOT_INS) Instr completed', '(PAPI_TOT_CYC)
Total cycles')) -> t$data;
micro = pjdump2micro (t, 20, "Counter");
#+end_src

#+RESULTS:

A bit slow. Maybe the remyTimeIntegration of
https://gitlab.in2p3.fr/schnorr/ccpe2017/ would help.


#+begin_src R :results output :session *R* :exports both
system.time({
    odf <- oaggregate(micro$data, th = 0.001);
});
#+end_src

#+RESULTS:
:  utilisateur     système      écoulé
:       0.019       0.000       0.019

#+begin_src R :results output :session *R* :exports both
str(odf)
#+end_src

#+RESULTS:
#+begin_example
List of 4
 $ Partitions:'data.frame':	149 obs. of  5 variables:
  ..$ Parameter: num [1:149] 0 0 0 0 0 0 0 0 0 0 ...
  ..$ Start    : int [1:149] 1 2 3 4 5 6 7 8 9 10 ...
  ..$ End      : int [1:149] 1 2 3 4 5 6 7 8 9 10 ...
  ..$ Gain     : num [1:149] 0 0 0 0 0 0 0 0 0 0 ...
  ..$ Loss     : num [1:149] 0 0 0 0 0 0 0 0 0 0 ...
 $ Qualities :'data.frame':	11 obs. of  3 variables:
  ..$ Parameter: num [1:11] 0 0.174 0.175 0.213 0.258 ...
  ..$ Gain     : num [1:11] 0 0.0223 0.0452 0.0683 0.0925 ...
  ..$ Loss     : num [1:11] 0 0.00467 0.00951 0.01572 0.02412 ...
 $ POpt      : num 0.496
 $ AUC       : num 0.574
#+end_example

#+begin_src R :results output graphics :file (org-babel-temp-file
"figure" ".png") :exports both :width 600 :height 400 :session *R*
t <- oplot_stacked_state(omacro(odf$Partitions, micro, odf$POpt))
t;
#+end_src

#+RESULTS:
[[file:/tmp/babel-1586d0Q/figure1586u_d.png]]

#+begin_src R :results output graphics :file (org-babel-temp-file
"figure" ".png") :exports both :width 600 :height 400 :session *R*
# ggplot(odf$Qualities,aes(x=Parameter,y=Gain)) + geom_line() +
geom_line(aes(y=Loss),color="red")
qualplot(odf)
#+end_src

#+RESULTS:
[[file:/tmp/babel-1586d0Q/figure1586UyF.png]]

A few explanations
- =t= the paje trace
- =micro= the microscopic model (time integration, 3D object)
- =odf= the aggregation object. the ~Parameter~ is the tradeoff between
  the Gain and the Loss, ranging from 0 to 1. The list of interesting
  values is found by doing a dichotomy exploration (until
  corresponding aggregation are similar or the parameters are closer
  than ~th = 0.001~).
- The ~Popt~ is the parameter value for which the (Loss, Gain) is the
  closer to (0,1) (Euclidean distance).
- The ~AUC~ is the area beyond the ~qualplot~ curve. This is an intrinsec
  measure of the "aggregability/homogeneity" of the data. The larger
  the value, the more homogeneous the data.

#+begin_src R :results output :session *R* :exports both
omacro(odf$Partitions, micro, odf$POpt) %>%
    as_tibble()
#+end_src

#+RESULTS:
#+begin_example
# A tibble: 2,304 x 5
   Space       Type                        Start   End    value
   <fct>       <fct>                       <dbl> <dbl>    <dbl>
 1 1.1.1.1     (PAPI_TOT_CYC) Total cycles  1.00  2.00 0.000386
 2 10.1.10.1   (PAPI_TOT_CYC) Total cycles  1.00  2.00 0.000385
 3 100.1.100.1 (PAPI_TOT_CYC) Total cycles  1.00  2.00 0.000385
 4 101.1.101.1 (PAPI_TOT_CYC) Total cycles  1.00  2.00 0.000384
 5 102.1.102.1 (PAPI_TOT_CYC) Total cycles  1.00  2.00 0.000385
 6 103.1.103.1 (PAPI_TOT_CYC) Total cycles  1.00  2.00 0.000384
 7 104.1.104.1 (PAPI_TOT_CYC) Total cycles  1.00  2.00 0.000380
 8 105.1.105.1 (PAPI_TOT_CYC) Total cycles  1.00  2.00 0.000383
 9 106.1.106.1 (PAPI_TOT_CYC) Total cycles  1.00  2.00 0.000385
10 107.1.107.1 (PAPI_TOT_CYC) Total cycles  1.00  2.00 0.000383
# ... with 2,294 more rows
#+end_example

#+begin_src R :results output graphics :file (org-babel-temp-file
"figure" ".png") :exports both :width 600 :height 400 :session *R*
omacro(odf$Partitions, micro, odf$POpt) %>%
    ggplot(aes(xmin=Start, xmax=End+1,
               ymin=as.numeric(Space), ymax=as.numeric(Space)+1,
               fill=Type, alpha=value)) + geom_rect() + facet_wrap(~Type) +
    scale_fill_brewer(palette = "Set1")
#+end_src

#+RESULTS:
[[file:/tmp/babel-1586d0Q/figure1586i2e.png]]

***** Going further: spatial aggregation

#+begin_src R :results output :session *R* :exports both
system.time({
    hdf <- haggregate(micro$data, micro$hierarchy, th = 0.001);
});
#+end_src

#+RESULTS:
:  utilisateur     système      écoulé
:        0.68        0.00        0.68

#+end_src

#+begin_src R :results output :session *R* :exports both
str(hdf)
#+end_src

#+RESULTS:
#+begin_example
List of 4
 $ Partitions:'data.frame':	560 obs. of  5 variables:
  ..$ Parameter: num [1:560] 0 0 0 0 0 0 0 0 0 0 ...
  ..$ Node     : int [1:560] 265 264 253 242 232 231 230 229 225 214 ...
  ..$ Size     : int [1:560] 1 1 1 1 1 1 1 1 1 1 ...
  ..$ Gain     : num [1:560] 0 0 0 0 0 0 0 0 0 0 ...
  ..$ Loss     : num [1:560] 0 0 0 0 0 0 0 0 0 0 ...
 $ Qualities :'data.frame':	9 obs. of  3 variables:
  ..$ Parameter: num [1:9] 0 0.0273 0.0381 0.0469 0.0557 ...
  ..$ Gain     : num [1:9] 0 0.072 0.144 0.217 0.281 ...
  ..$ Loss     : num [1:9] 0 0.00202 0.00487 0.00845 0.01215 ...
 $ POpt      : num 0.137
 $ AUC       : num 0.766
#+end_example

#+begin_src R :results output graphics :file (org-babel-temp-file
"figure" ".png") :exports both :width 600 :height 400 :session *R*
qualplot(hdf)
#+end_src

#+RESULTS:
[[file:/tmp/babel-1586d0Q/figure1586vAl.png]]

#+begin_src R :results output :session *R* :exports both
hmacro(hdf$Partitions, micro, hdf$POpt) %>%
    as_tibble()
#+end_src

#+RESULTS:
#+begin_example
# A tibble: 320 x 6
   Space  Type                            Time Parent   value  Size
   <chr>  <fct>                          <int> <chr>    <dbl> <int>
 1 node-1 (PAPI_TOT_CYC) Total cycles        1 root   0.00612    16
 2 node-7 (PAPI_TOT_CYC) Total cycles        1 root   0.00602    16
 3 node-8 (PAPI_TOT_CYC) Total cycles        1 root   0.00602    16
 4 node-2 (PAPI_TOT_CYC) Total cycles        1 root   0.00606    16
 5 node-3 (PAPI_TOT_CYC) Total cycles        1 root   0.00603    16
 6 node-4 (PAPI_TOT_CYC) Total cycles        1 root   0.00606    16
 7 node-5 (PAPI_TOT_CYC) Total cycles        1 root   0.00603    16
 8 node-6 (PAPI_TOT_CYC) Total cycles        1 root   0.00600    16
 9 node-1 (PAPI_TOT_INS) Instr completed     1 root   0.00697    16
10 node-7 (PAPI_TOT_INS) Instr completed     1 root   0.00657    16
# ... with 310 more rows
#+end_example

#+begin_src R :results output :session *R* :exports both
hmacro(hdf$Partitions, micro, hdf$POpt) %>%
    as_tibble() %>% summary()
#+end_src

#+RESULTS:
#+begin_example
    Space                                       Type          Time
 Length:320         (PAPI_TOT_CYC) Total cycles   :160   Min.   : 1.00
 Class :character   (PAPI_TOT_INS) Instr completed:160   1st Qu.: 5.75
 Mode  :character                                        Median :10.50
                                                         Mean   :10.50
                                                         3rd Qu.:15.25
                                                         Max.   :20.00
    Parent              value               Size
 Length:320         Min.   :0.004195   Min.   :16
 Class :character   1st Qu.:0.006203   1st Qu.:16
 Mode  :character   Median :0.006265   Median :16
                    Mean   :0.006250   Mean   :16
                    3rd Qu.:0.006294   3rd Qu.:16
                    Max.   :0.007405   Max.   :16
#+end_example

#+begin_src R :results output graphics :file (org-babel-temp-file
"figure" ".png") :exports both :width 600 :height 400 :session *R*
hplot_treemap_perfcounter(hmacro(hdf$Partitions, micro,
hdf$Qualities$Parameter[7]))
#+end_src

#+RESULTS:
[[file:/tmp/babel-1586d0Q/figure15867eA.png]]

May want to use https://github.com/wilkox/treemapify.

#+begin_src R :results output graphics :file (org-babel-temp-file
"figure" ".png") :exports both :width 600 :height 400 :session *R*
library("treemapify")
hmacro(hdf$Partitions, micro, hdf$Qualities$Parameter[7]) %>%
    group_by(Space,Type,Parent) %>% summarise(value=sum(value)) %>%
    ggplot(aes(area=value, fill=Type, label = Space, subgroup = Space)) +
    scale_fill_brewer(palette = "Set1") +
    geom_treemap() +
    geom_treemap_subgroup_border() +
    geom_treemap_subgroup_text(fontface = "italic", colour = "white",
place = "centre",
                      grow = TRUE)
#+end_src

#+RESULTS:
[[file:/tmp/babel-1586d0Q/figure1586Wmr.png]]

#+begin_src R :results output graphics :file (org-babel-temp-file
"figure" ".png") :exports both :width 600 :height 400 :session *R*
library("treemapify")
hmacro(hdf$Partitions, micro, hdf$Qualities$Parameter[7]) %>%
    group_by(Space,Type,Parent,Size) %>%
summarise(value=sum(value)/unique(Size)) %>%
    ggplot(aes(area=Size, fill=value, label = Space, subgroup = Parent)) +
    geom_treemap() +
    geom_treemap_subgroup_border() +
    geom_treemap_text(fontface = "italic", colour = "white", place =
"centre",
                      grow = TRUE) +
    facet_wrap(~Type)
    ## geom_treemap_subgroup_text(fontface = "italic", colour = "white",
place = "centre",
    ##                   grow = TRUE) +
#+end_src

#+RESULTS:
[[file:/tmp/babel-1586d0Q/figure1586W7H.png]]


#+begin_src R :results output graphics :file (org-babel-temp-file
"figure" ".png") :exports both :width 600 :height 400 :session *R*
library("treemapify")
hmacro(hdf$Partitions, micro, hdf$Qualities$Parameter[7]) %>%
    group_by(Space,Type,Parent,Size) %>%
summarise(value=sum(value)/unique(Size)) %>%
    ggplot(aes(area=Size, fill=value, label = Space, subgroup = Space)) +
    geom_treemap() +
    geom_treemap_subgroup_border() +
    geom_treemap_text(aes(label = Type))+
    geom_treemap_subgroup_text(fontface = "italic", colour = "white",
place = "centre",
                      grow = TRUE)
#+end_src

#+RESULTS:
[[file:/tmp/babel-1586d0Q/figure1586JxB.png]]

***** Going further: spatio-temporal aggregation

20 timesteps is too much for spatio-temporal. Let's coarsen a bit.

#+begin_src R :results output :session *R* :exports both
t$data %>%
    filter(Type %in% c('(PAPI_TOT_INS) Instr completed', '(PAPI_TOT_CYC)
Total cycles')) -> t$data;
micro = pjdump2micro (t, 10, "Counter");
#+end_src

#+RESULTS:

#+begin_src R :results output :session *R* :exports both
system.time({
    ddf <- daggregate(micro$data, micro$hierarchy, th = 0.1);
});
#+end_src

#+RESULTS:
:  utilisateur     système      écoulé
:       2.527       0.000       2.527

#+begin_src R :results output graphics :file (org-babel-temp-file
"figure" ".png") :exports both :width 600 :height 400 :session *R*
qualplot(ddf)
#+end_src

#+RESULTS:
[[file:/tmp/babel-1586d0Q/figure1586jFO.png]]

Unfortunately, we miss the ~dmacro~ function. Let's try to somehow
depict the partition with what we have (little time ahead).

#+begin_src R :results output :session *R* :exports both
ddf$Partitions %>% filter(Parameter==0.25) %>% head
#+end_src

#+RESULTS:
:   Parameter Node Size Start End        Gain         Loss
: 1      0.25  137   16     1   1 0.005023647 0.0006664655
: 2      0.25  137   48     2   4 0.020431735 0.0031151707
: 3      0.25  137   16     5   5 0.005222528 0.0006007291
: 4      0.25  137   16     6   6 0.004753057 0.0007420243
: 5      0.25  137   16     7   7 0.004977992 0.0009335258
: 6      0.25  137   16     8   8 0.004873656 0.0008463182

#+begin_src R :results output :session *R* :exports both
micro$hierarchy[137]
#+end_src

#+RESULTS:
: node-1
:    129

We miss coordinates for ~Node~ and the ~value~ from the ~micro~
table... Let's fake them up.

#+begin_src R :results output graphics :file (org-babel-temp-file
"figure" ".png") :exports both :width 600 :height 400 :session *R*
ddf$Partitions %>% filter(Parameter==0.25) %>%
    ggplot(aes(ymin = as.numeric(as.factor(Node)), ymax =
as.numeric(as.factor(Node))+1,
               xmin = Start, xmax = End+1, fill=Gain)) + geom_rect()
#+end_src

#+RESULTS:
[[file:/tmp/babel-1586d0Q/figure1586jMC.png]]

Entered on [2018-02-28 mer. 13:14]