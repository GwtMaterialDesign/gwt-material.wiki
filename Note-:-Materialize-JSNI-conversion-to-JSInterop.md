### Don't use static methods (Except if your using Namespaces like Toast component)
<p>If you use static context to your method you will get </p> 

``` (TypeError) : Cannot read property 'material' of undefined ```

<b>Javascript</b>
```javascript
$(".mydropdown").dropdown();
```
<b>JSInterop</b>
```java
@JsMethod
public native JsMaterialElement dropdown();
```

### With Namespace
<b> Javascript </b>
``` javascript 
Materialize.toast("message", 3000, funct);
```
<b> JSInterop </b>
``` Java
JsMaterialElement.toast(msg, lifeMillis, className, () -> {
    if(callback != null) {
        callback.run();
    }
});
```

### Defining Functions
<b>Javascript</b>
```javascript
function({
  // some methods
});
```

<b>JSInterop</b>
```java
new Functions.Func() {
   // Some methods
};
```

### With JQuery selector to perform Materialize api
<b>Javascript</b>
```javascript
$(".collapsible").collapsible();
```
<b>JSInterop</b>
```java
$(".collapsible").collapsible();
```

### With JS Configuration Object
<b>Javascript</b>
```javascript
options = {
  container: "body",
  selectYears: true,
  selectMonths: true,
  format: "yyyy/mm/dd";
};
```
<b>JSInterop</b>
```java
@JsType(isNative = true, name = "Object", namespace = JsPackage.GLOBAL)
public class JsDatePickerOptions {

    @JsProperty
    public String container;

    @JsProperty
    public boolean selectYears;

    @JsProperty
    public boolean selectMonths;

    @JsProperty
    public String format;

}
```
### With additional Js method
<b>javascript</b>
```javascript
interact(target).draggable(options);
```
<b>JSInterop</b>
```java
@JsType(isNative = true, namespace = JsPackage.GLOBAL)
public class JsDnd extends JQueryElement {

    @JsMethod(namespace = JsPackage.GLOBAL)
    public static native JsDnd interact(Element target);

    @JsMethod
    public native void draggable(JsDndOptions options);
}
```
### Using native multidimensional array objects in JSinterop
<b>javascript</b>
```javascript
   var toolbar = [
      ["string", ["string", "string"],
      ["string", ["string", "string"]
   ];
```
<b>JSInterop</b>
```java
    Object[][] toolbar = new Object[][]{
         new Object[] {"string", new Object[]{"string", "string"}},
         new Object[] {"string", new Object[]{"string", "string"}}
    };
```

### Native JS Constructor objects to JSInterop
<b>javascript</b>
```javascript
$wnd.MyPlugin(element, options);
```
<b>JSInterop</b>
```java
@JsType(isNative = true, namespace = JsPackage.GLOBAL)
public class MyPlugin {
    public MyPlugin (Element element, Options options) {};
}

// Then we can call
MyPlugin myPlugin = new MyPlugin(element, options);
```

### Native JS properties
<b>javascript</b>
```javascript
navigator.appName;
```
<b>JSInterop<b/>
```java
@JsType(isNative = true, namespace = JsPackage.GLOBAL, name = "navigator")
public class Navigator {
    public static String appName;
}
// Calling
Navigator.appName;
```

## Source Reference
<p> All source code for JSInterop integration to GMD is available and feel free to test it and submit PR. </p>
<a text="JsMaterialElement" href="https://github.com/GwtMaterialDesign/gwt-material/blob/release_2.0/gwt-material/src/main/java/gwt/material/design/client/js/JsMaterialElement.java" target="_blank"/>