## Custom Functions List and Description  
* [Apache POI functions](https://github.com/DataArt/CalculationEngine/wiki/Custom-Functions-List-and-Description#apache-poi-functions)
* [DEFINE](https://github.com/DataArt/CalculationEngine/wiki/Custom-Functions-List-and-Description#define)
* [DSLOOKUP](https://github.com/DataArt/CalculationEngine/wiki/Custom-Functions-List-and-Description#dslookup)
* [FUNCEXEC](https://github.com/DataArt/CalculationEngine/wiki/Custom-Functions-List-and-Description#funcexec)
* [QUERY](https://github.com/DataArt/CalculationEngine/wiki/Custom-Functions-List-and-Description#query)

#### Apache POI functions  
Available as an [Excel report](https://github.com/DataArt/CalculationEngine/files/40145/ExcelVsPoiFuncs.xlsx)  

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
**DSLOOKUP** function has the following format:  
`DSLOOKUP ( {dataset-name}, {filter-column-name-1}, {filter-value-1}, ..., {filter-column-name-N}, {filter-value-N}, {output-column-name} )`  

* argument `{dataset-name}` is a name of DataSet to perform search in
* argument `{filter-column-name}` is a name of a column in `{dataset-name}` to scan for value `{filter-value}`
* argument `{filter-value}` is a value to scan for (exact match)
* argument `{output-column-name}` is a name of a column to retrieve value from

###### Restrictions  
* **DSLOOKUP** returns only first value found, even if several values are match the specified criteria.
* If more than one pair of `{filter-column-name} - {filter-value}` is provided, criteria works as **AND** operator.  

###### Examples  
`=DSLOOKUP("Students"; "Age"; A1; "City"; "London", "Mark")`  
Gets the DataSet with name _Students_ and tries to scan it for column called _Age_ for value provided in _A1_, if some rows are found, second criteria for column called _City_ and value _London_ is applied to result. If there are more than one rows are found, first value from column _Mark_ will be returned. If no rows are found: _#N/A_.  

E.g. DataSet _Students_:  
![DataSet _Students_](https://cloud.githubusercontent.com/assets/5047315/10996240/ac4f8094-8483-11e5-9ecd-83b69ff1ca51.png)

* Function `=DSLOOKUP("Students"; "City"; "London", "Name")`  
Result  `Bob`  
* Function  `=DSLOOKUP("Students"; "Age"; 18; "City"; "London", "Mark")`  
Result  `4`  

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
**QUERY** function loads data from DataSet or executes LazyDataSet with parameters and stores the result DataSet to new DataSet with _LOCAL_ scope.  

###### Syntax  
**QUERY** function has the following format:  
`QUERY ( {[lazy-]data-set-name}, {new-local-data-set-name}, [{lazy-data-set-parameters-list}])`  

1. argument `{[lazy-]data-set-name}` is a name of DataSet or LazyDataSet to get data from  
2. argument `{new-local-data-set-name}` is a name of new DataSet to be save with _LOCAL_ scope (accessible only in current workbook execution)  
3. optional argument `[{lazy-data-set-parameters-list}]` is a list of parameters for LazyDataSet. Since LazyDataSet can be of any type (SQL, CSV, OData, File, etc.) it may accept parameters to filter initial values  

###### Restrictions  
* DataSet with name `{[lazy-]data-set-name}` must be present in application cache.
* `[{lazy-data-set-parameters-list}]` can be a references to cell or constant values or formulas.  
* Function returns a table range and can be used with INDEX-like functions.  

###### Examples  
`=QUERY("AllSkills",A2)`  
Executes DataSet with name _AllSkills_ and saves it to new DataSet with name provided in cell _A2_  

`=INDEX(QUERY("SkillsForLevelOfEnglish",$A$11,C13:E13),2,1)`  
Executes DataSet with name _SkillsForLevelOfEnglish_ and saves it to new DataSet with name provided in cell _$A$11_ with input parameters from range _C13:E13_. Then with **INDEX** function retrieves the value at row _2_ and column _1_  
