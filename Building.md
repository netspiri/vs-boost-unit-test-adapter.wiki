# Building the Boost Unit Test Adapter Solution

## General Notes

* The Boost Unit Test Adapter for Visual Studio was mainly developed using __Microsoft Visual Studio 2015__.

* In order for Visual Studio to be able to open all the projects within the Boost Unit Test Adapter solution, the [Visual Studio Software Development Kit (SDK)](https://msdn.microsoft.com/en-us/library/bb166441(v=vs.110).aspx) needs to be installed. If the SDK is not installed for the Visual Studio version in which the Boost Unit Test adapter solution is opened with, Visual Studio will raise an error with the __BoostTestPlugin__ project and tag it as _incompatible_ with an error saying _This project is incompatible with current edition of Visual Studio_ with no indication saying that the issue is that the Visual Studio SDK is not installed.  
 * Please note that this may not be necessary when using Visual Studio 2015 (or later versions).

* The Unit Test project for the adapter is based on [NUnit](http://www.nunit.org/) testing framework. Development was done using Version 2.6.4.  

*  The software components [log4net](http://logging.apache.org/log4net/), [NUnit](http://www.nunit.org/) and [FakeItEasy](http://fakeiteasy.github.io/) and several others are managed via the package manager [NuGet](https://www.nuget.org/) which, starting from Visual Studio 2012, is included in every edition of Visual Studio apart from the Express/Community and the TFS editions.

## The Solution

As shown in the snippet below, the Boost Unit Test Adapter solution consists of 7 projects.

![image](resources/images/boost_test_adapter_solution.png)

The solution is comprised of:

* Project __Antlr.DOT__ which contains the [ANTLR](http://www.antlr.org/) generated parser for DOT files/representations and ANTLR compilation dependencies.
* Project __BoostTestAdapter__ which contains that majority of the logic and functionality offered of the Boost Unit Test Adapter.
* Project __BoostTestAdapterNunit__ which is the Unit Test project so as to test the functionality of the Boost Unit Test Adapter. The project is based on the [NUnit](http://www.nunit.org/) test framework.
* Project __BoostTestPlugin__  which generates the Visual Studio extension installer package in [VSIX](https://msdn.microsoft.com/en-us/library/ff363239.aspx) format.
* Project  __VisualStudio2015Adapter__ is required for the different external assemblies references respective to the Visual Studio versions which, at the time of writing, boils down to the functionality contained in the namespace __Microsoft.VisualStudio.VCProjectEngine__.
* Project __VisualStudioAdapter__ consists of interfaces which were required so as to be able to adapt several Visual Studio versions under one API. This is also used within the Unit Test project to be able to fake Visual Studio instances.
* Project __VisualStudioAdapterNunit__ which is the Unit Test project so as to test the functionality of a Visual Studio Adapter. The project is based on the [NUnit](http://www.nunit.org/) test framework.

## Versioning and Building

The Boost Unit Test adapter is versioned via the _source.extension.vsixmanifest_ file in the __BoostTestPlugin__ project, which as shown in the below snippet, upon clicking the file, a form is presented allowing the user to change the version number amongst many other settings.

![image](resources/images/source_extension_vsixmanifest.png)  

The version number consists of 4 segments, namely: __`<major version>`.`<minor version>`.`<revision>`.`<build number>`__. It is important to remember to update the version number when generating an updated package because in case the extension is already installed with the same version number, the updated package cannot be installed. Please refer to this [MSDN page](https://msdn.microsoft.com/en-us/library/dd997169.aspx) for more info on how to update a Visual Studio Extension.

Owners of the master branch should update the build number whenever the project is intended for release. For release purposes, either the `<major version>` number, `<minor version>` number, `<revision>` number or a combination thereof should be updated. The `<build>` number is automatically update via continuous integration and should thus be set to 0 within the manifest file.

Building the project just requires the user to select the desired solution configuration (_Debug_ or _Release_) and press the _Build_ button in the Visual Studio IDE. A VSIX file called __BoostUnitTestAdapter.vsix__ will be created under the `bin\<selected configuration name>` folder of the __BoostTestPlugin__ project.

## Debugging and stepping through the Boost Unit Test Adapter code  

The process of debugging and stepping through the Boost Unit Test Adapter code is:

1) The solution must be in a buildable state.  
2) The __BoostTestPlugin__ must be set as the startup project. This is done by clicking on the  _Set as StartUp project_ in the right click context menu upon the __BoostTestPlugin__ project.

![image](resources/images/set_as_startup_project.png)

3) Option Start external program in Properties -> Debug of the BoostTestPlugin needs to be set, as shown in the snippet below.

![image](resources/images/start_external_program.png)

4) Make sure that _Deploy VSIX content to experimental instance for debugging_ is checked in the __VSIX__ tab of the __BoostTestPlugin__ project properties.

5) A specific compilation symbol need to be set for project __BoostTestAdapter__. This is done via by accessing __Properties__ -> __Build__ and inserting the text _LAUNCH_DEBUGGER_ in the text box along side _Condtional compilation symbols_ as shown in the below snippet. The solution configuration needs to be set to _Debug_ and the _Define DEBUG constant_ checkbox needs to be checked.

![image](resources/images/launch_debugger_compilation_symbol.png)

6) Press _Start without Debugging_ as shown in the snippet below or via the keyboard shortcut _CTRL+F5_. This will launch a so called [Experimental Instance](https://msdn.microsoft.com/en-us/library/bb166560.aspx) of Visual Studio. An experimental instance can be easily identified via the text _Experimental Instance_ visible in the title bar of the Visual Studio IDE window.

![image](resources/images/start_without_debugging.png)  

![image](resources/images/experimental_instance.png)

7) Open a test C++ project. Just after opening and assuming the that the _Text Explorer_ window in the experimental instance of Visual Studio is visible, a form saying that _An unhandled Microsoft .NET Framework exception occurred in vstest.discoveryenginex86.exe_ will appear as shown below.

![image](resources/images/visual_studio_jit_debugger.png)

8) Click _Yes, debug vstest.discoveryenginex86.exe_ and another form will appear asking for a Visual Studio instance, as shown below. If the experimental instance was started without a debugger attached (as instructed in Step 5), the Visual Studio instance that was used to launch the experimental instance will be presented amongst the list and needs to be selected.

![image](resources/images/jit_visual_studio_selection.png)

9) Upon clicking yes, the user will be switched to a particular line of code in the Visual Studio instance that was used to launch the experimental instance. The user can now continue debugging the program flow as with any other C# code.

![image](resources/images/visual_studio_debugging.png)
