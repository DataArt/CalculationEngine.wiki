## Custom Functions List and Description  
* [DEFINE](https://github.com/DataArt/CalculationEngine/wiki/Custom-Functions-List-and-Description#define)
* [DSLOOKUP](https://github.com/DataArt/CalculationEngine/wiki/Custom-Functions-List-and-Description#dslookup)
* [FUNCEXEC](https://github.com/DataArt/CalculationEngine/wiki/Custom-Functions-List-and-Description#funcexec)
* [QUERY](https://github.com/DataArt/CalculationEngine/wiki/Custom-Functions-List-and-Description#query)

#### DEFINE  
###### Description  
**DEFINE** function describes a Data Model that can be executed from other Data Models using [FUNCEXEC](https://github.com/DataArt/CalculationEngine/wiki/Custom-Functions-List-and-Description#funcexec) function. It specifies input and output cells of the Data Model.
###### Syntax  
**DEFINE** function has the following format:  
`DEFINE ( {name}, {in-parameters-list}, ”#”, {out-parameters-list} )`  

1. argument `{name}` is the name of a function you want to define
1. argument `{in-parameters-list}` is a list of references to input cells
1. argument is a hash sign `”#”` to separate input from output
1. argument `{out-parameters-list}` is a list of references to output cells

###### Restrictions  
* Both `{in-parameters-list}` and `{out-parameters-list}` parameters may be either scalar or vector values. 
* Also `{in-parameters-list}` and `{out-parameters-list}` parameters may be specified only as references to cells or ranges, **constants are not allowed**.
* The **DEFINE** function name may contain alpha-numeric characters, sub-score and digits.

###### Examples  
`=DEFINE("LTD_MTM"; B2; B3; "#"; B1)`  
Defines a function named _LTD_MTM_ with 2 inputs bound to cells _B2_ and _B3_ and one output cell _B1_ (where the final result will be stored and used to return a value).

`=DEFINE("RISK_MODEL"; B2; "#"; C3:C5)`  
Almost the same as above, but returns an array of 3 elements with values found in _C3-C5_ (i.e. [C3, C4, C5]).  

#### DSLOOKUP  
###### Description  
**DSLOOKUP** function searches for cells in other Dataset or Data Model in a specified column that matches specified criteria.  
###### Syntax  
###### Restrictions  
###### Examples  

#### FUNCEXEC  
###### Description  
**FUNCEXEC** executes a function defined with [DEFINE](https://github.com/DataArt/CalculationEngine/wiki/Custom-Functions-List-and-Description#define) function. Function name and input parameters are supplied in a call. Output is result of the **FUNCEXEC**, it may be either scalar or range.  

###### Syntax  
**FUNCEXEC** function has the following format:  
`FUNCEXEC ( {function-name}, {input-parameters-list} )`  
1. argument `{function-name}` is a name of **DEFINE** function to be called  
2. argument `{input-parameters-list}` is a list of input parameters for **DEFINE** function to be called  

###### Restrictions  
* **FUNCEXEC** requires appropriate **DEFINE** function to be present in list of define functions (application cache).
* Input parameter may be references to cells or constants or formulas.

###### Examples  
`=FUNCEXEC("RISK_MODEL"; A2)`  
Executes **DEFINE** function with name _RISK_MODEL_ and _A2_ as input parameter.  

`=FUNCEXEC("PLN_MTM"; A2:A6, 5)`  
Executes **DEFINE** function with name _PLN_MTM_ and passes range _A2:A6_ ([A2, A3, A4, A5, A6]) and _5_ as input parameters.  

`=INDEX(FUNCEXEC("RISK_MODEL"; A2); 3)`  
Returns value of output cell number 3. Result can be used with **INDEX** function to retrieve single element values by index (starting from **1**).  

#### QUERY  
###### Description  
**QUERY** function loads data from a database source using SQL query and stores it in a dataset.  
###### Syntax  
###### Restrictions  
###### Examples  