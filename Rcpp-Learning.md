# 1. The header for all codes
```{Rcpp}
#include <RcppArmadillo.h>
// [[Rcpp::depends(RcppArmadillo)]]
using namespace arma;


//[[Rcpp::export]]
```
# 2. data type

in `RcppAmradillo`, the `vec` is for double data;

in `Rcpp`, the vetor for characters is `CharacterVector`, can be used:

`CharacterVector character = {"B","D"};`

# 3.check for equation for Chinese characters in Rcpp

***[actually that's pure C++ language....what can Rcpp help in dealing with characters? I just wonder, since I have spared several hours on attempting to find a corresponding solution in Rcpp, but finally failed to do so, what a pity.] ***

```{Rcpp}
#include <RcppArmadillo.h>
#include <iostream>
#include <Rcpp.h>
#include <string.h>
// [[Rcpp::depends(RcppArmadillo)]]
using namespace arma;


//[[Rcpp::export]]
void add1(std::string x){
  
  if(strcmp(x.c_str(),"中国人")){
    Rcpp::Rcout<<"not equal"<<std::endl;
  }
  else
    Rcpp::Rcout<<"equal"<<std::endl;
  
}
```
