

# Major architectural issues: 

1.  In order to prevent name space pollution, element functions are not exported, but rather to be used in the scope of an svgR call.

2. It is natural for a call to svgR  to use parameters and functions from the calling environment together
with elements from the svgR package.  

- Since the elements are not exported, evaluation of parameters containing elements
must be performed within the svgR package environment. 
- Parameters not involving elements need
to be evaluated in the calling environment

This breaks the usual contract in R for function evaluation. Currently a merge of the two environments are used, but complexities can occur which I may not have anticipated, (I will revisit this in the next iteration)

3. Functions external to the scope of svgR that reference elements need special care. Two obvious approaches are possible:

- quote the function, and eval within the scope of svgR
- wrap the function, to give access to elements.

Both approaches have downsides. (a more elaborate discussion is probably warranted.)

4. Completions are problematic since the elements are not exported. Named arguments (parameters) can be explicitly added via  utils:::.addFunctionInfo, but how to handle unnamed parameters (ie. elements) is still a mystery.
