# Automation Framework
This is a data driven automation framework.
***

### Required Software Configuration :
1. Java Version >=8
2. TestNG
3. Maven
4. Eclipse IDE for JAVA Developers (2019)
***
### How to Import Project in Eclipse
1. **Clone** the project first. (**Command** : git clone **repoURL** )
2. Open **Eclipse**
3. Navigate to **File > Import**.
4. Select **General Folder** > **Existing Projects into Workspace**.
5. Click on **Next**.
6. Select Project from the folder using **Browse** and click on **Finish**.
***
### Rules for Writing locators/Elements
Locators properties file (**OR.properties**) available in **src/test/resource/properties**
So, Whenever you find unique locator from the webpage write it down in **OR.properties** file.
Now, there are some rules to write locators.
e.g. If you find xpath for **username field**  than your unique locator must be follow this rule. 
so, Unique locator would be like - **username_XPATH**.
Suppose now AT found unique id than unique locator would be like - **username_ID**. So, Whatever locator you found at the end mention that locator also.
Examples of username locator:
1. username_XPATH
2. username_ID
3. username_NAME
4. username_CSS
5. username_LINKTEXT
***
### Rules for Writing Automation Test Case
Create a class in **com.bhavin.testCases** **package** using valid naming convention as I followed in **src/test/java**.
Example of Naming convention of **class** - **TestCase_01_ValidateRegistrationDoneSuccessfully**.
* Whenever create class than extends with base class i.e **TestBase**
* Example - **public class TestCase_01_ValidateRegistrationDoneSuccessfully extends TestBase**
* So, all the methods that are created in TestBase class we can use it easily.
