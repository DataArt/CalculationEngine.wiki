## How DEFINE and FUNCEXEC Functions Work

#### Purpose of this document  
The purpose of this document is to describe the workflow of **DEFINE** and **FUNCEXEC** functions and their implementation in Calculation Engine\POI.  

###### Question: `What is DEFINE and FUNCEXEC?`  
###### Answer  
[Described here](https://github.com/DataArt/CalculationEngine/wiki/Custom-Functions-List-and-Description)  

###### Question: `How DEFINE function code works?`  
###### Answer  
There is a separate java class for DEFINE function called **DefineFunction.java**. It follows all the standards of how custom excel function should be created, but it does nothing. It’s _evaluate()_ method just returns its name _DEFINE_. This is because DEFINE function should never be called from _evaluate()_ perspective. It can only _describe_ **model**, not _execute_ it. In other words it just contains some static metadata to be used by define function scanner.  

###### Question: `DEFINE function is a meta-property of a workbook (DataModel), how these properties are loaded into POI\Calculation Engine Evaluator?`  
###### Answer  
Three classes are responsible for it.  
* The first is **Functions.java** from _engine-functions_ package. Its job is to scan for all (not only DEFINE) functions in a package and load function classes into application cache. Function must be marked with **FunctionMeta.java** and **CustomFunction.java**.  
* The second is **AttributeFunctionStorage.java** from _engine-data_ package. It contains method _updateDefineFunctions()_.  Method _updateDefineFunctions()_ just invokes _collectAttributeFunctions()_ for every **IDataModel** available in the cache. Method _collectAttributeFunctions()_ does the actual scan for DEFINE in given **IDataModel**. Result of _collectAttributeFunctions()_ is a Map of String and **DefineFunctionMeta.java**. Size of the map is number of DEFINE function is given **IDataModel**.  
* The third is **SpreadsheetEvaluator.java** from _engine-core_ package. Its method _loadCustomFunctions()_ does loading of all the functions (from **Functions.java** cache, including DEFINEs) into POI’s function cache.  

###### Question: `Is it necessary to do the same steps for FUNCEXEC also?`  
###### Answer  
No, steps for loading define metadata are necessary for DEFINE functions only, because they are not like all other functions.  

###### Question: `How FUNCEXEC function code works?`  
###### Answer  
Code of FUNCEXEC function can be found in **FuncexecFunction.java**  

###### Question: `What is the FUNCEXEC evaluate() workflow?`  
###### Answer  
When you want to evaluate a cell that contains FUNCEXEC in it you first need to load all the define metadata described above. Once everything is loaded into memory (cache) you do simple **IEvaluator**._evaluate(CellAddress)_ call in java code.  
The evaluation begins in **IEvaluator** and almost immediately comes to POI **WorkbookEvaluator.java** class. POI evaluator does its standard evaluation steps and when it finds a FUNCEXEC function it calls to instance of **FuncexecFunction.java** (_evaluate()_ method).  

1. FuncexecFunction does some validation operations:  
* First argument is a String (name of DEFINE function) or reference to a Cell  
* Such DEFINE function is registered (is found in a cache)  
* Number of input arguments of this FUNCEXEC equals to number of input arguments of DEFINE function  

2. FuncexecFunction does resolving of input arguments. It is done with standard POI’s **OperandResolver**._getSingleValue()_, since input arguments can be references to cells only.  

3. FuncexecFunction does create new instance of **ForkedEvaluator.java** (more specific – its extension called **XSSFForkedEvaluator.java**) with original XSSFWorkbook from DEFINE function’s model. Then it replaces all the input values in this forked evaluator with provided values.  

4. FuncexecFunction does _evaluate()_ from forked evaluator for every output cell.  

The diagram below illustrates the process: [PDF](https://github.com/DataArt/CalculationEngine/files/28834/DefineFuncexec.pdf)