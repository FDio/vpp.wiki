## Description

Host stack test framework is a collection of end-to-end tests for various use cases involving Host stack. This page serves to keep architecture description diagrams and their source files. Main documentation for test framework is included with [VPP's documentation](https://s3-docs.fd.io/vpp/23.02/developer/extras/hs_test.html).

[![A diagram describing architecture of Host Stack Test Framework.](Images-Folder/350px-host_stack_test_framework_architecture_description.png)](Images-Folder/350px-host_stack_test_framework_architecture_description.png)

## Build

Following diagram shows process of building Docker images used by the test framework to create containers at runtime.

[![A diagram that describes process of building Docker images for Host Stack Test Framework.](Images-Folder/350px-host_stack_test_framework_build-process.png)](Images-Folder/350px-host_stack_test_framework_build-process.png)

## Run

Following diagram shows sequence of actions when a test case is run.

[![A diagram that shows progression of actions that are run during a test run.](Images-Folder/350px-host_stack_test_framework_runtime-flow_diagram.png)](Images-Folder/350px-host_stack_test_framework_runtime-flow_diagram.png)
