### Don't use static methods (Except if your using Namespaces like Toast component)
<p>If you use static context to your method you will get ```(TypeError) : Cannot read property 'material' of undefined ``` </p>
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
<b>JSInterop/b>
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