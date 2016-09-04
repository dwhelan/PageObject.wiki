There are some built in step definitions you can use in your features. To use them add the following in your `App.config` file:

```xml
<specFlow>
   <stepAssemblies>
     <stepAssembly assembly="PageObject" />
   </stepAssemblies>
</specFlow>
```

You may need to refresh SpecFlow's cache in order to get Intellisense to work properly. See this [Stack Overflow Answer](https://stackoverflow.com/questions/17167820/specflow-error-force-regenerate-steps-possible/21536348#21536348?newreg=774efcea65f74b0f9e788d1adbbbce45) for how to do this.