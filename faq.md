# Frequently Asked Questions

- My tests are failing after updating to v1.0.7.X
 - In v1.0.7.X, the adapter is now 'working directory' aware - previous versions assumed the working directory as the directory in which the test module is located (i.e. `$(TargetDir)`). The test module is now launched based on the working directory defined in the Visual Studio debugging property page (which defaults to `$(ProjectDir)`) or as expressed in the `<WorkingDirectory>` configuration option.
