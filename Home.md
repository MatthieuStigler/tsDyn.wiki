# Package tsDyn: Wiki

[FAQ page](https://github.com/MatthieuStigler/tsDyn/wiki/FAQ)

tsDyn is a R package for modelling non-linear time series. It features following models:

## Univariate models:

* AR
* SETAR
* LSTAR
* NNET
* AAR 

## Bi/multivariate models:

* VAR/VECM
* TVAR/TVECM

## Non-linearity tests:

* Univariate test of linearity against SETAR, against LSTAR
* Bivariate test of cointegration against threshold cointegration (Hansen Seo 2002)
* Bivariate test of no cointegration against threshold cointegration ([Seo 2006] )


  [Seo 2006]: http://ideas.repec.org/a/eee/econom/v134y2006i1p129-150.html    "Seo, M. H. (2006) Bootstrap testing for the null of no cointegration in a threshold vector error correction model Journal of Econometrics,  127, 129-150"