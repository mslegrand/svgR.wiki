Welcome to the svgR wiki!

# Major architectural issues: 

1.  In order to prevent name space pollution, element functions are not exported, but rather to be used in the scope of an svgR call.
2. It is natural for a call to svgR  to use params and function from the calling env. This breaks the usual the usual contract that R functions use the containing env (where the function was created). Currently a merge of the two environments are used, but complexities can occur and which I may not have anticipated
3. Functions external to the scope of svgR that reference elements need special care. Two obvious approaches are possible:
- quote the function, and eval within the scope of svgR
- wrap the function, to give access to elements.
Both approaches have downsides. (a more elaborate discussion is probably warranted.)
4. Completions are problematic since the elements are not exported. Named arguments (parameters) can be explicitly added via  utils:::.addFunctionInfo, but how to handle unnamed parameters (ie. elements) is still a mystery.

# Why I'm calling this a pre-release.

The systems works surprisingly well in most cases, but there is a clear need to get better error handling for debugging. What is needed is:

- Checking of content elements and appropiate error messages for content elements that are not allowed.  (Currently any inappropriate content element is just ignored)
- Checking of appropriate attributes for each element (and the proper error message when not allowed)
- Checking of appropriate attribute values for each attribute. (and the proper error message when not allowed)

# pointR

pointR is relatively new, a bit immature, but can actually do some cool things.

# svgRUserGuide 
The svgRUserGuide needs to be reviewed. The source Rmds are available. Any contributions are appreciated. 