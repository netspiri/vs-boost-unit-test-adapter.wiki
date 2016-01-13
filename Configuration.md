# Boost Unit Test Adapter Configuration

## Overview

As described in the [User Manual](User-Manual#Boost Unit Test Adapter Configuration), the Boost Unit Test Adapter can be configured. This article aims to provide a more technical explanation of the file contents using in-line comments. It is possible to use this as a base for your configuration needs and tweak accordingly.

In order to keep the settings file as simple to read and use, external test runner settings are omitted. For sample configurations for external test runner support, refer to the [Additional Sample Configuration Files](#Additional Sample Configuration Files) section.

## Boost Unit Test Adapter Sample Configuration

```xml
<?xml version="1.0" encoding="utf-8"?>
<RunSettings>

  <!-- General RunSettings Settings Section -->
  <!-- Reference: https://msdn.microsoft.com/en-us/library/jj635153.aspx -->

	<!-- Adapter Specific Settings Section -->

	<!-- Boost Test Adapter Specific Settings Section -->
	<BoostTest>

        <!--
        ExecutionTimeoutMilliseconds - Specifies the duration in milliseconds test process are allowed to execute until forcibly terminated. Use '-1' to allow tests to execute indefinitely.
        Default: '-1' (Indefinite)
        -->
        <ExecutionTimeoutMilliseconds>100</ExecutionTimeoutMilliseconds>

        <!--
        DiscoveryTimeoutMilliseconds - Specifies the duration in milliseconds test process are allowed to execute in order to have their --list_content output analyzed until forcibly terminated.
        Default: '5000'
        -->
        <DiscoveryTimeoutMilliseconds>100</DiscoveryTimeoutMilliseconds>

        <!--
        FailTestOnMemoryLeak - Set to 'true'|'1' to fail tests in case memory leaks are detected.
        Default: 'false'|'0'
        -->
        <FailTestOnMemoryLeak>true</FailTestOnMemoryLeak>

        <!--
        ConditionalInclusionsFilteringEnabled - Set to 'false'|'0' to disable source code filtering for #if based conditions.
        Default: 'true'|'1'
        -->
        <ConditionalInclusionsFilteringEnabled>false</ConditionalInclusionsFilteringEnabled>

        <!--
        LogLevel - Specify Boost Test log verbosity.
        Possible values: 'All', 'Success', 'TestSuite', 'Message', 'Warning', 'Error', 'CppException', 'SystemError', 'FatalError', 'Nothing'
        Default: 'TestSuite'
        Reference: http://www.boost.org/doc/libs/1_55_0/libs/test/doc/html/utf/user-guide/runtime-config/reference.html
        -->
        <LogLevel>TestSuite</LogLevel>

        <!--
        CatchSystemErrors - Set to 'true'|'1' to enable Boost Test's catch_system_errors.
        Reference: http://www.boost.org/doc/libs/1_59_0/libs/test/doc/html/boost_test/utf_reference/rt_param_reference/catch_system.html
        -->
        <CatchSystemErrors>true</CatchSystemErrors>

        <!--
        DetectFloatingPointExceptions - Set to 'true'|'1' to enable Boost Test's detect_fp_exceptions.
        Reference: http://www.boost.org/doc/libs/1_59_0/libs/test/doc/html/boost_test/utf_reference/rt_param_reference/detect_fp_exceptions.html
        -->
        <DetectFloatingPointExceptions>true</DetectFloatingPointExceptions>

        <!--
        ExternalTestRunner - Describes the discovery and test execution mechanisms for Boost Test executables using a custom runner implementation. Refer to 'Additional Sample Configuration Files' for sample configurations.
        -->
				
        <!--
        TestBatchStrategy - Determines how tests should be grouped for execution.
        Possible values: Source, TestSuite, TestCase.
        Default: TestCase.
        -->
        <TestBatchStrategy>TestSuite</TestBatchStrategy>

	</BoostTest>

</RunSettings>
```

### Additional Sample Configuration Files
- [Sample](resources/runsettings/sample.runsettings)
- [External Test Runner - External Discovery Process](resources/runsettings/sample-WithExternalTestRunnerDiscoveryType1.runsettings)
- [External Test Runner - Embedded Test List](resources/runsettings/sample-WithExternalTestRunnerDiscoveryType2.runsettings)
