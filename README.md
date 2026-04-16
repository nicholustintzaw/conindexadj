# conindexadj

`conindexadj` is a Stata extension of `conindex` for estimating concentration indices with optional covariate adjustment.

This version was developed as a minimal modification of the original `conindex` code so that users can estimate **adjusted concentration indices** while preserving the original syntax and workflow as much as possible.

## Motivation

The original `conindex` workflow is useful for standard concentration index estimation, but applied work often requires adjustment for additional covariates. This is especially important when:

- the concentration index is intended to reflect inequality after accounting for demographic or structural factors
- the estimation sample should be consistent across all model components
- subgroup comparisons should be based on the same adjusted specification

`conindexadj` was created to address these needs with minimal disruption to existing `conindex` usage. 

## Main improvements

Compared with the original `conindex`, `conindexadj` adds the following:

1. **Optional `covars()` support**  
   Covariates are included directly in the main concentration index regression.

2. **Consistent estimation sample**  
   Observations with missing values in the covariates are excluded from the estimation sample.

3. **Correct reported sample size**  
   The returned `N` reflects the actual regression sample, using `e(N)`.

4. **Adjusted subgroup comparison with `compare()`**  
   When `compare()` is used, the program recursively passes `covars()` so that group-specific concentration indices and differences are based on the adjusted model. 

## Syntax

```stata
conindexadj varname [if] [in] [weight] , ///
    [ rankvar(varname) covars(varlist) robust cluster(varname) truezero ///
      limits(#1 [#2]) generalized bounded wagstaff erreygers ///
      v(#) beta(#) graph loud compare(varname) keeprank(newvar) ///
      ytitle(string) xtitle(string) svy ]
```