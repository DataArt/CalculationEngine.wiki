## How DEFINE and FUNCEXEC Functions Work

#### Purpose of this document  
The purpose of this document is to describe the workflow of **DEFINE** and **FUNCEXEC** functions and their implementation in Calculation Engine\POI.  

###### Question: `What is DEFINE and FUNCEXEC?`  
###### Answer  
[Described here](https://github.com/DataArt/CalculationEngine/wiki/Custom-Functions-List-and-Description)  

###### Question: `How DEFINE function code works?`  
###### Answer  
There is a separate java class for DEFINE function called **DefineFunction.java**. It follows all the standards of how custom excel function should be created, but it does nothing. It’s _evaluate()_ method just returns its name _DEFINE_. This is because DEFINE function should never be called from _evaluate()_ perspective. It can only _describe_ a **model**, not _execute_ it. In other words it just contains some static metadata to be used by define functions extracter.  

###### Question: `DEFINE function is a meta-property of a workbook (DataModel), how these properties are loaded into POI\Calculation Engine Evaluator?`  
###### Answer  
1. _DEFINE_ function could be extracted to separeted minimized **IDataModel** instance to save space and make evaluation faster. From program perspective there is no difference between any regular **IDataModel** and extracted to **IDataModel** _DEFINE_ function.  
2. Since **IDataModel** contains only execution part of _DEFINE_ function, but there is a need to store its meta information (like name, list of inputs, etc.). To save _DEFINE_ function meta information there is a class called **DefineFunctionMeta** (extends generic **FunctionMeta**).  
3. To extract _DEFINE_ function to list of executable **IDataModel** there is a util method in **Converters** class - _toDataModels()_. It gets the original Excel file (binary or **IDataModel** format) and returns parsed list of **List<IDataModel>**. There is also another method in **Converters** - _toMetaFunctions()_ which is a generic way to get _DEFINE_ function with its **DefineFunctionMeta** information. The second method returns **Map<T extends FunctionMeta, IDataModel>** there _T_ can be **DefineFunctionMeta** class. And it gets as one of arguments the class of function to extract (**DefineFunctionMeta.class** in this case).  
4. After the extraction **IDataModel**s can be stored in **DataModelAccessor** (storage for data models) and _FUNCEXEC_ function will have access to them, so they can be executed.  

###### Question: `Is it necessary to do the same steps for FUNCEXEC also?`  
###### Answer  
No, steps for loading define metadata are necessary for _DEFINE_ functions only, because they are not like all other functions.  

###### Question: `How FUNCEXEC function code works?`  
###### Answer  
Code of FUNCEXEC function can be found in **FuncexecFunction.java**  

###### Question: `What is the FUNCEXEC evaluate() workflow?`  
###### Answer  
1. When there is a time to evaluate a cell that contains _FUNCEXEC_ function in it, the first this that should be done is _DEFINE_ function loading to **DataModelAccessor**. This can be done any time, but before the execution. Once everything is loaded into **DataModelAccessor**  the call to **IEvaluator**._evaluate(CellAddress)_ or **IEvaluator**._evaluate()_ can be done.  
2. The evaluation begins in **IEvaluator** and almost immediately comes to POI **WorkbookEvaluator.java** class. POI evaluator does its standard evaluation steps and when it finds a _FUNCEXEC_ function it calls to an instance of **FuncexecFunction.java** (_evaluate()_ method).  
3. _FuncexecFunction_ does some validation operations:  
  * First argument is a String (the name of the _DEFINE_ function) or a reference to a Cell  
  * Such _DEFINE_ function is registered in **DataModelAccessor**  
  * Number of input arguments of this _FUNCEXEC_ equals to number of input arguments of appropriate _DEFINE_ function  
4. _FuncexecFunction_ resolves input arguments to its values. It is done with standard POI’s **OperandResolver**._getSingleValue()_, since input arguments can be references to cells only.  
5. _FuncexecFunction_ does create new instance of **WorkbookEvaluator.java** from converted **IDataModel** object (got by _DEFINE_ name). Then it replaces all the input values in a copy of original **IDataModel** with provided values. And then _FuncexecFunction_ does _evaluate()_ from workbook evaluator for every output cell.  

The diagram below illustrates the process: [PDF](https://github.com/DataArt/CalculationEngine/files/61033/DefineFuncexec.pdf)