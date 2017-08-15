### Introduction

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

#### Simple Test Suite for GMD Widget
1. Open Browser
2. Navigate to gmd demo
3. Click on Icon Search
4. Open Search and Type DatePicker
5. Click on the first DatePicker 

#### Selenium Source Code
```java
   @Test
    public void testDatePicker() throws MalformedURLException {
        String gmdUrl = "https://gwtmaterialdesign.github.io/gwt-material-demo/";

        DesiredCapabilities caps = new DesiredCapabilities();
        caps.setCapability("os", "OS X");
        caps.setCapability("browser", "chrome");
        caps.setCapability("browserstack.debug", "true");
        caps.setCapability("resolution", "1920x1080");
        caps.setCapability("build", "First build");

        WebDriver driver = new RemoteWebDriver(new URL(URL), caps);
        driver.manage().window().maximize();
        driver.get("https://gwtmaterialdesign.github.io/gwt-material-demo/");

        WebElement searchIcon = driver.findElement(By.cssSelector("header nav .nav-wrapper a:nth-child(3)"));
        Assert.assertNotNull(searchIcon);
        searchIcon.click();

        WebElement searchInput = driver.findElement(By.cssSelector("header nav .nav-wrapper .input-field input[type=search]"));
        Assert.assertNotNull(searchInput);
        searchInput.sendKeys("Date Picker");
        searchInput.sendKeys(Keys.ENTER);

        Assert.assertEquals(driver.getCurrentUrl(), gmdUrl + "#pickers");

        // DatePicker
        WebElement datePicker = driver.findElement(By.cssSelector("main .code:nth-child(1) .input-field input"));
        datePicker.click();

        System.out.println(driver.getTitle());
        driver.quit();
    }
```

#### Screenshots from Browserstack

![date-picker-test](https://user-images.githubusercontent.com/3138071/29265580-294c7e1a-8114-11e7-8abd-f98a273c127f.gif)




![date-picker-result](https://user-images.githubusercontent.com/3138071/29265585-2cc5ef4a-8114-11e7-8796-3ea5fa74fdc3.gif)
