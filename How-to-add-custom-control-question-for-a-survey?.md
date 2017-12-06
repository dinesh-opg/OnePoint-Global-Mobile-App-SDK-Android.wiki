We can extend the question controls and new questions on your own, using our SDK. We need to follow the below steps to achieve this.

### **Step1:**
First integrate the OPGSDK with your project as mentioned in the url
[click here](https://github.com/OnePointGlobal/OnePoint-Global-Mobile-App-SDK-Android/wiki/01.-OPGSDK-Integration-Guide.)

### **Step2:**
Steps to get the opgsdk resources(res) & assets path

1.Goto the External Libraries Section of your project in studio and check for the opgsdk library as shown in the below image.
 ![Image1](https://github.com/dinesh-opg/OnePoint-Global-Mobile-App-SDK-Android/blob/master/documentation/screen_1.png)

2.Check for the res folder in the opgsdk and right click on the res folder you will get a menu.As shown in the below image.
 ![Image2](https://github.com/dinesh-opg/OnePoint-Global-Mobile-App-SDK-Android/blob/master/documentation/screen_2.png)

3.From the displayed menu select the option “Show in Explorer”.Then the opgsdk window will be opened as shown in the below image.**This is the path for the assets and res folder of the integrated opgsdk.**
Integrated Sdk path will be similar to Eg:
 **C:\Users\UserName\\.gradle\caches\transforms-1\files1.1\opgsdk.aar\066803d260bac3300ed0d653085be91a**
 ![Image3](https://github.com/dinesh-opg/OnePoint-Global-Mobile-App-SDK-Android/blob/master/documentation/screen_3.png)

### **Step4:**
 Create Script.Add a new custom control type in the script. New question name should be added inside Style Control Type as below. 
`Type="signature"` - signature is the new question name. 'media' is the result datatype in this example. 
Name and result datatype can be changed as per the requirement.
Ex: 
> MetaData(en-GB, Analysis, Label)

>     q1 "Signature Question" 
>         style(
>             Control(
>                 Type="signature"
>             )
>         ) 
>     media;

> End MetaData

### **Step5:** Edit/modify Question.xsl

Add a new template in Question.xsl as below

You can find Question.xsl in path of the integrated_opgsdk as mentioned in [https://github.com/dinesh-opg/OnePoint-Global-Mobile-App-SDK-Android/wiki/How-to-add-custom-control-question-for-a-survey%3F#step2](Step2)
**.\assets\xml\templates/Question.xsl"**

Eg:
C:\Users\UserName\\.gradle\caches\transforms-1\files1.1\opgsdk.aar\066803d260bac3300ed0d653085be91a\assets\xml\templates/Question.xsl

> <xsl:when test="@Type = 'signature'">
>     <xsl:call-template name="SignatureControl"/>
> </xsl:when>

Type name should be same as the script name. In this case it is **'signature'**  type.
Add call-template name and add SignatureControl template in Question.xsl

[Code Reference](https://github.com/OnePointGlobal/OPGFeedbackSDK/blob/master/OPGFeedbackSDK/Assets/OPGResourceBundle.bundle/Question.xsl#L1165-L1232)

### **Step6:** Edit config.xml

You can find config.xml in path of the integrated_opgsdk as mentioned in **[https://github.com/dinesh-opg/OnePoint-Global-Mobile-App-SDK-Android/wiki/How-to-add-custom-control-question-for-a-survey%3F/_edit#step2](Step2)(point3)** **"..\res\xml\config.xml"**

Eg:
C:\Users\UserName\\.gradle\caches\transforms-1\files1.1\opgsdk.aar\066803d260bac3300ed0d653085be91a\res\xml\config.xml


To create a plugin add a new node with Plugin name
Here we have created plugin called **"SignaturePlugin"** , which will refer to the class **"SignaturePlugin"** in value.

> <feature name="SignaturePlugin">
>         <param name="ios-package" value="SignaturePlugin" />
>         <param name="onload" value="true" />
>     </feature>

[Code Reference](https://github.com/OnePointGlobal/OPGFeedbackSDK/blob/master/OPGFeedbackSDK/Assets/OPGResourceBundle.bundle/config.xml#L44-L47)

### **Step7:** Create Custom Plugin

Create a custom plugin with the same name as mentioned in config.xml.
Custom control code can be written in your plugin class. Creation of plugin will be same as Cordova custom plugin.
Refer this plugin. 

[Code Reference](https://github.com/OnePointGlobal/OnePoint-Global-MySurveys-App-iOS/blob/development/MySurveys2.0/Classes/CustomClass/SignaturePlugin.m)

### **Step8:** Edit opgwidgets.js

You can find opgwidgets.js in path of the integrated_opgsdk as mentioned in **[https://github.com/dinesh-opg/OnePoint-Global-Mobile-App-SDK-Android/wiki/How-to-add-custom-control-question-for-a-survey%3F/_edit#step2](Step2)(point3)** 
 **"..\assets\Script\opgWidgets.js"**

Eg:

C:\Users\UserName\\.gradle\caches\transforms-1\files1.1\opgsdk.aar\066803d260bac3300ed0d653085be91a\assets\Script\opgWidgets.js
Write a new function in opgwidgets.js with “opg.signature”.

In this js function you can have a callback to your custom plugin.

[Code Reference](https://github.com/OnePointGlobal/OPGFeedbackSDK/blob/master/OPGFeedbackSDK/Assets/OPGResourceBundle.bundle/Interview/script/opgwidgets.js#L138-L244)

### **Step9:** Edit opgwidgets.css (Optional)

You can find opgwidgets in path of the integrated_opgsdk as mentioned in **[https://github.com/dinesh-opg/OnePoint-Global-Mobile-App-SDK-Android/wiki/How-to-add-custom-control-question-for-a-survey%3F/_edit#step2](Step2)(point3)** 
 **"..\assets\themes\opgwidgets.css"**

Eg:

C:\Users\UserName\\.gradle\caches\transforms-1\files1.1\opgsdk.aar\066803d260bac3300ed0d653085be91a\assets\themes\opgwidgets.css

Write a new function in opgwidgets.js with “opg.signature”.
If you need to modify layout and themes then you can change or add functionality in this css. 

[Code Reference](https://github.com/OnePointGlobal/OPGFeedbackSDK/blob/master/OPGFeedbackSDK/Assets/OPGResourceBundle.bundle/Interview/themes/opgwidgets.css#L296-L311)