# First initial release

A couple of functions just and the main selector function. the main function can insert text, and change the css properties on elements.

## Selector function
### Parameer 1 element (id, classname, tagname)
### Parameter 2 element item number (for tagname and classname selection only, optional)
### Parameter 3 object, first propery is text, and second is css style pased in a object, optional.

* 3 parameters `$(".small", 1,  {text: 'text' , style :{color:'#fff'; width:'100%':background-color:'#232323; } });`
* selecting element id `$("#small");`
* selecting classname `$(".small, 0");` item number optional otherwise 0 selected
* selecting tagname `$("<div>, 2");` item number optional otherwise 0 selected

## other useful functions
* isObj(object)
* isArray(array)
* isFunc(function)
* varyArgs(arguments)
* argsLength(arguments)
* setCss(el, css) css must be object. example {color:#fff}
* toggle(el)
* MyObj.size(object)

