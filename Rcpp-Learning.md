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
