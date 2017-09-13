# Deprecated APIs that has been  removed v2.0:

## BaseCheckBox 
- setChecked(boolean checked).
- replaceInputElement(Element elem) 

> Reason we can now call setValue(boolean value)

## ComplexWidget 
> Reason: We have the [MaterialWidget](https://github.com/GwtMaterialDesign/gwt-material/blob/master/gwt-material/src/main/java/gwt/material/design/client/base/MaterialWidget.java) as replacement

## Cell Widgets
- MaterialButtonCell
- MaterialCheckBoxCell
- MaterialImageCell
> Reason: We have the [MaterialDataTable](https://github.com/GwtMaterialDesign/gwt-material-table) project to build this components

## ViewPortHelper
> Reason: We have the [ViewPort](https://github.com/GwtMaterialDesign/gwt-material/blob/release_2.0/gwt-material/src/main/java/gwt/material/design/client/base/viewport/ViewPort.java) as replacement of this API

## MaterialLoader
- showLoading(boolean)
- showProgress(boolean)
> Reason: We refactor it to loading(boolean) & progress(boolean) for standard naming convention

## MaterialAnimator
> Reason: We created new concrete class [MaterialAnimation](https://github.com/GwtMaterialDesign/gwt-material/blob/master/gwt-material/src/main/java/gwt/material/design/client/ui/animate/MaterialAnimation.java) and it's method (Avoid static method).