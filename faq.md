# Frequently Asked Questions

- I am getting: `error MSB4018: The "VCMessage" task failed unexpectedly.`
 - This issue is most probably due to a missing project property. Open the project properties window and from the _General_ section, set the _Platform Toolset_ to an appropriate value of choice.

 - My tests are not being discovered
  - Based on the discovery method chosen (either automatically or based on configuration), certain tests will not be discovered. In addition, based on how Boost TEST is compiled within your test module (compiled as part of the module or used via the shared library), will also affect test discovery. Consider using test filtering and setting the `<ForceListContent>` configuration element to aid in test discovery. Refer to the [Troubleshooting](Troubleshooting) section for further information.

- My tests are failing after updating to v1.0.7.X
 - In v1.0.7.X, the adapter is now 'working directory' aware - previous versions assumed the working directory as the directory in which the test module is located (i.e. `$(TargetDir)`). The test module is now launched based on the working directory defined in the Visual Studio debugging property page (which defaults to `$(ProjectDir)`) or as expressed in the `<WorkingDirectory>` configuration option.
