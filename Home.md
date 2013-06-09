# Package tsDyn: Wiki

Questions? Look at the small [FAQ page](https://github.com/MatthieuStigler/tsDyn/wiki/FAQ)       or on the archive of the [Mailing list](https://groups.google.com/forum/?fromgroups#!forum/tsdyn), where you can also ask directly. 

tsDyn is a R package for modelling non-linear time series. It features following models:

## Univariate models:

* AR: standard linear AR (auto-regressive)
* SETAR: self-exciting threshold AR
* LSTAR: Logistic smooth transition AR
* NNET: neural-network
* AAR: additive AR

## Bi/multivariate models:

* Linear VAR and VECM
* Threshold VAR and VECM, with threshold cointegration (bi-variate systems only)

## Non-linearity tests:

* Univariate test of linearity against:

    -linearity against SETAR: test of [Hansen 1999]

    -linearity against LSTAR:
* Bivariate test of cointegration against threshold cointegration ([Hansen and Seo 2002])
* Bivariate test of no cointegration against threshold cointegration ([Seo 2006] )

  [Hansen 1999]:  http://ideas.repec.org/a/bla/jecsur/v13y1999i5p551-76.html "Hansen, B. (1999) Testing for Linearity Journal of economic Surveys, 13, 551-576"


  [Hansen and Seo 2002]: http://ideas.repec.org/a/eee/econom/v110y2002i2p293-318.html "Hansen, B. & Seo, B. (2002) Testing for two-regime threshold cointegration in vector error-correction models Journal of Econometrics,  110, 293-318"

  [Seo 2006]: http://ideas.repec.org/a/eee/econom/v134y2006i1p129-150.html    "Seo, M. H. (2006) Bootstrap testing for the null of no cointegration in a threshold vector error correction model Journal of Econometrics,  127, 129-150"