Design your plug-in such that

1. **it can be used multiple times at the same time**
   * avoid ids (`#test`), ids must be globally unique in the DOM

2. **it can be used with other plug-ins**
   * restrict your styles to a namespace (i.e. the plug-in name) and add the class to the top level element

3. **it works locally**
   * avoid that you write something anywhere in the DOM. restrict yourself to the given `parent` dom element