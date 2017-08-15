### Introduction (Ongoing)

Creating Test Cases are very important to GMD Projects to ensure the quality of our Material Design widget's API, not only it's behavioral aspect but also the layout / structure of it. We used the default GWT Test which is the integration of [JUnit Testing Framework](http://www.gwtproject.org/doc/latest/tutorial/JUnit.html) and it's an Open Source project.

On the other hand, we are using [BrowserStack Automate](https://www.browserstack.com/automate) to easily create a StoryBoard of your GMD Application for Testing on different Browser / Platform - using Selenium Test.

Click [here](http://www.gwtproject.org/doc/latest/DevGuideTesting.html) for more information on GWT Testing.

### Widget Testing Guide (JUnit Framework)
> On this guide, you will learn how to contribute a simple test case of each Widget API. Let's focus first on how you will create new Test Case for existing Widget.  Also take note that we created already each individual Material Widget initial tests.

- Step 1 - Go to respective test [directory](https://github.com/GwtMaterialDesign/gwt-material/tree/master/gwt-material/src/test/java/gwt/material/design/client), for the packaging we put our individual Widget Test Case inside the ```test.xxx.client.ui```. You can see below the other GMD Project Test Directories.
  - [GMD Test Suite](https://github.com/GwtMaterialDesign/gwt-material/tree/master/gwt-material/src/test/java/gwt/material/design/client)
  - [GMD Addins Test Suite](https://github.com/GwtMaterialDesign/gwt-material-addins/tree/master/src/test/java/gwt/material/design/addins/client)
  - [GMD Table Test Suite](https://github.com/GwtMaterialDesign/gwt-material-table/tree/master/src/test/java/gwt/material/design/client)

- Step 2 - Go to any kind of widget you want to add / update a test case (For e.g [MaterialFabTest](https://github.com/GwtMaterialDesign/gwt-material/blob/master/gwt-material/src/test/java/gwt/material/design/client/ui/MaterialFABTest.java))

- Step 3 - Adding new test method requires to be called inside the ```init()``` method see for [checkStructure](https://github.com/GwtMaterialDesign/gwt-material/blob/master/gwt-material/src/test/java/gwt/material/design/client/ui/MaterialFABTest.java#L39) as for example.

- Step 4 - After that, you can now run your test suite by going to [GwtMaterialTestComponent::testFab()]() and click the little refresh icon.

<img src="http://i.imgur.com/9gYgnau.png" />

## Result
<img src="http://i.imgur.com/K3a2c7H.png" />

- Step 5 - If the test you've updated / created are successfull you can now submit a Pull Request for your contribution. Please see the [Contribution Guidelines](https://github.com/GwtMaterialDesign/gwt-material/wiki/Contributing).


### App Test (Selenium Framework)
- [BrowserStack Automate](https://www.browserstack.com/automate) - will provide you an instant automated testing on desktop browsers, real iOS and Android devices. Say goodbye to your internal Selenium grid.

- First POC has been implemented. Wait for any updates regarding the Best Test setup. https://github.com/GwtMaterialDesign/gwt-material-demo/pull/69

