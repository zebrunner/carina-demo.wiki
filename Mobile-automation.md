## Mobile automation

##### Table of Contents  
[Mobile Configuration](#configuration)  
[ExtendedWebElement](#exWebEl)

<a name="configuration"/>
### **Mobile Configuration**

All project configuration properties are located in **_config.properties** file. In the table below we are providing description for the mobile project parametrs (you may see most of main parametrs [here](https://github.com/qaprosoft/carina-demo/wiki/Configuration-and-execution)):
<table> 
	<tr>
		<th>Attribute</th>
		<th>Meaning</th>
                <th>Default value</th>
		<th>Example</th>
	</tr>
        <tr>
		<td>capabilities.platformName</td>
		<td>Name of automation platform</th>
                <td>{must_override}</td>
		<td>Android/iOS</td>
	</tr>
        <tr>
		<td>capabilities.deviceName</td>
		<td>Device name for execution</th>
                <td>*</td>
		<td>Sumsung_Galaxy_J5</td>
	</tr>
        <tr>
		<td>capabilities.deviceType</td>
		<td>Type of device</th>
                <td>{must_override}</td>
		<td>phone/simulator</td>
	</tr>
        <tr>
		<td>capabilities.platformVersion</td>
		<td>Version of testing platform</th>
                <td>{must_override}</td>
		<td>10.3</td>
	</tr>
        <tr>
		<td>capabilities.automationName</td>
		<td>Appium for Android under 7,0, uiautomator2 for Android 7.0+, XCUITest for iOS</th>
                <td>{must_override}</td>
		<td>XCUITest</td>
	</tr>
        <tr>
		<td>capabilities.app</td>
		<td>Path to app</th>
                <td>{must_override}</td>
		<td>/User/Automation/App.app</td>
	</tr>
        <tr>
		<td>capabilities.udid</td>
		<td>Unique Device ID</th>
                <td>{must_override}</td>
		<td>23AEE92B-7088-4CEE-BBD4-C02B70C111B2</td>
	</tr>
        <tr>
		<td>capabilities.noSign</td>
		<td></th>
                <td>true</td>
		<td>true</td>
	</tr>
        <tr>
		<td>capabilities.autoGrantPermissions</td>
		<td>Permission for all phone additional actions, like using camera</th>
                <td>true</td>
		<td>true</td>
	</tr>
        <tr>
		<td>capabilities.newCommandTimeout</td>
		<td>Timeout before new command, extremly useful during debugging</th>
                <td>180</td>
		<td>1800</td>
	</tr>
</table>

## **Examples:**
1) For Android:
```
#=============== Android Mobile ======================#
capabilities.automationName=Appium
capabilities.appPackage=
capabilities.deviceName=Lenovo
capabilities.udid=dc0dc6a9
capabilities.noSign=true
capabilities.deviceType=phone
capabilities.app=<path_to_apk>
capabilities.platformName=ANDROID
capabilities.autoGrantPermissions=true
#=====================================================#
```
2) For iOS:
```
#=================== iOS Mobile ======================#
capabilities.platformName=iOS
capabilities.deviceName=*
capabilities.deviceType=simulator
capabilities.platformVersion=10.3
capabilities.automationName=XCUITest
capabilities.app=/Users/andrei_litsvin/Documents/builds/ios/MapMyRun.app
capabilities.udid=23AEE92B-7088-4CEE-BBD4-C02B70C111B2
#=====================================================#
```

<a name="exWebEl"/>
### **ExtendedWebElement**

##### Table of Contents  
[ExtendedWebElement](#extendedWebElement)  
[How to find ExtendedWebElement?](#how)   
[ExtededWebElement's methods](#methods)

<a name="extendedWebElement"/>
### **ExtendedWebElement**

ExtendedWebElement is an extended version of selenium WebElement which you can find in org.openqa.selenium package. The best thing in using ExtendedWebElement is that you can use both all old methods of WebElement and new more comfortable Carina methods.

<a name="how"/> 
### **How to find ExtendedWebElement?**

The simpliest way to find ExtendedWebElement is using annotation @FindBy. The @FindBy annotation is used to locate one or more ExtendedWebElements using a single criterion. The list of criterions is standart:
* className
* css
* how...using
* id
* linkText
* name
* partialLinkText
* tagName
* xpath

**Example:**
```   
    @FindBy(name = "Hybrid")
    private ExtendedWebElement hybridUnits;

    @FindBy(id = "com.ua.record.debug:id/spinner_text")
    private List <ExtendedWebElement> unitsVersions;
```   
Also for iOS platform @Predicate is avaliable.
**Example:**
```   
    @FindBy(xpath = "name CONTAINS 'Share'")
    @Predicate
    protected ExtendedWebElement privacySettingsBtn;
```  

<a name="methods"/>
### **ExtededWebElement's methods**
Most usable methods are reperesented in the table bellow:
<table>
   <tr>
      <th>Method</th>
      <th>Return type</th>
      <th>Description</th>
   </tr>
   <tr>
      <td>getName()</td>
      <td>String</td>
      <td>Get the name of this element</td>
   </tr>
   <tr>
      <td>getText()</td>
      <td>String</td>
      <td>Get the visible innerText of this element</td>
   </tr>
   <tr>
      <td>getAttribute()</td>
      <td>String</td>
      <td>Get the value of a the given attribute of this element</td>
   </tr>
   <tr>
      <td>click()</td>
      <td>void</td>
      <td>Click on element</td>
   </tr>
   <tr>
      <td>doubleClick()</td>
      <td>void</td>
      <td>Double click on element</td>
   </tr>
   <tr>
      <td>isElementPresent()</td>
      <td>boolean</td>
      <td>Is element present or not?</td>
   </tr>
   <tr>
      <td>isElementPresent(long timeout)</td>
      <td>boolean</td>
      <td>Is element present or not during the timeout in seconds?</td>
   </tr>
   <tr>
      <td>isElementNotPresent(long timeout)</td>
      <td>boolean</td>
      <td>Is element not present during the timeout in seconds?</td>
   </tr>
   <tr>
      <td>isElementWithTextPresent(String text)</td>
      <td>boolean</td>
      <td>Is element with text present or not?</td>
   </tr>
   <tr>
      <td>isElementWithTextPresent(String text, long timeout)</td>
      <td>boolean</td>
      <td>Is element with text present or not during the timeout in seconds?</td>
   </tr>
   <tr>
      <td>clickIfPresent</td>
      <td>boolean</td>
      <td>Click on element if it's presented, return true if click is performed</td>
   </tr>
   <tr>
      <td>type(String text)</td>
      <td>void</td>
      <td>Clear the value of field and simulate typing the text</td>
   </tr>
   <tr>
      <td>scrollTo()</td>
      <td>void</td>
      <td>Scroll page until the element could be located</td>
   </tr>
   <tr>
      <td>check()</td>
      <td>void</td>
      <td>If element is checkable it will be checked</td>
   </tr>
   <tr>
      <td>uncheck()</td>
      <td>void</td>
      <td>If element is checkable it will be unchecked</td>
   </tr>
   <tr>
      <td>isCheck()</td>
      <td>boolean</td>
      <td>If element is checkable return is the element checked or not </td>
   </tr>
   <tr>
      <td>tapWithCoordinates(double x, double y)</td>
      <td>void</td>
      <td>Tap on screen using the given cordinates </td>
   </tr>
</table>

### **How to use WebDriver methods?**
You can simple transform ExtendedWebElement to WebElement using getElement() method. After this it's possible to operate with standart WebElement methods.

**Example:**
```   
   Point point = element.getElement().getLocation();
   Dimension dim = element.getElement().getSize();
```   

### **CustomTypeFactory and DeviceType**
Carina provides a solution to mobile testing on iOS/Android platforms with the same test-code. For both platforms you should use [Page Object Design Pattern](http://www.seleniumhq.org/docs/06_test_design_considerations.jsp#page-object-design-pattern) but in a bit improved way. Each page has 3 realizations in 3 packages:
- common page Base in common package with common methods and elements;
- iOS page in ios package with iOS methods and elements;
- Android page in android package with Android methods and elements;
iOS and Android pages should extends Base Page and have the same name. Annotation @DeviceType would provide information about device type and parent (common) page.

**Example:**
Common (Base) Page
``` 
public abstract class RecordFinishScreenBase extends AbstractPage {
}
``` 
Android Page
``` 
@DeviceType(pageType = Type.ANDROID_PHONE, parentClass = RecordFinishScreenBase.class)
public class RecordFinishScreen extends RecordFinishScreenBase {
}
``` 
iOS page
``` 
@DeviceType(pageType = Type.IOS_PHONE, parentClass = RecordFinishScreenBase.class)
public class RecordFinishScreen extends RecordFinishScreenBase {
}
``` 
Carina will get the right version according to using driver (identified in _config.properties) if you will create new page using CustomTypeFactory
**Example:**
``` 
RecordFinishScreenBase recordFinishSB = CustomTypePageFactory.initPage(RecordFinishScreenBase.class);
``` 

### **AbstractTest**
AbstractTest is Carina class which should be used as base for all test classes (your test class should extends AbstractTest).This class provides necessary before- and after- class methods including integration with Jira, TestRail and S3.

### **IosUtils and AndroidUtils**
This static classes provides a scope of useful methods like: tap, scroll, swipe, scroll with JavaScript,  hideKeydboard and etc. Classes could be accessed by import ‘com.qaprosoft.carina.core.foundation.utils.ios.IosUtils’ or ‘com.qaprosoft.carina.core.foundation.utils.ios.AndroidUtils’

### **Device.class**
Class provides a scope of methods for Android using ADB like: installApp, unnstallApp, reinstall App, startRecording, stopRecording, dropFile,getFullPackageByName, getInstalledPackages,isAppInstall, getScreenState, screenOn, screenOff, clearAppData, getApkVersion, downloadFileFromJar.  Classes could be accessed by import 
‘com.qaprosoft.carina.core.foundation.webdriver.device.Device’