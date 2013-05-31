# Frequently asked questions about tsDyn

1. Are generalized impulse functions (GIRF) available in tsDyn?
2. Can tsDyn estimate a TVEM with more than two variables?

### 1. Are generalized impulse functions (GIRF) available in tsDyn?
todo

### 2. Can tsDyn estimate a TVEM with more than two variables?
No, the function TVECM is restricted to two variables only. This is due to the fact that with already two variables, a two-dimensional grid search is done over the threshold and cointegrating values. If there were more than two variables, the search would have to be done over more cointegrating values, which would increase too much the dimension of the grid. People interested in using more than two variables hsoul dlook at the work of [Seo 2011] [Seo], as well as [El Shagi (2011)] [Shagi]



  [Shagi]: http://ideas.repec.org/a/kap/iecepo/v8y2011i4p341-362.html        "El-Shagi, (2011) An evolutionary algorithm for the estimation of threshold vector error correction models, International Economics and Economic Policy, Springer, vol. 8(4), pages 341-362, December"
  [Seo]: http://ideas.repec.org/a/cup/etheor/v27y2011i02p201-234_00.html    "Seo (2011) Estimation Of Nonlinear Error Correction Models, Econometric Theory, Cambridge University Press, vol. 27(02), pages 201-234, April"