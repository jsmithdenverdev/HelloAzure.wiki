## Azure Functions
This wiki details the process to create a new .NET Core solution with two projects. One contains Azure functions that will be deployed through a CI/CD process to an Azure Resource Group. The other represents a shared class library containing our business logic. This wiki also covers the creation of resources in Azure that will allow a function to be deployed and triggered via an Http event. Finally this wiki covers the steps needed to build a CI/CD pipeline in Azure Devops that will build the solution, and deploy our function artifacts when we merge into Master in a git repo.


### Table of contents

* [Prerequisites](https://github.com/jsmithdenverdev/HelloAzure/wiki/Prerequisites)
* [Source control setup](https://github.com/jsmithdenverdev/HelloAzure/wiki/Source-control-setup)
* [Creating the .NET Core Solution](https://github.com/jsmithdenverdev/HelloAzure/wiki/Creating-the-.NET-Core-Solution)
* [Creating the Azure function](https://github.com/jsmithdenverdev/HelloAzure/wiki/Creating-the-Azure-function)
* [Creating the Azure resources](https://github.com/jsmithdenverdev/HelloAzure/wiki/Creating-the-Azure-resources)
* [Manually deploying Azure functions](https://github.com/jsmithdenverdev/HelloAzure/wiki/Manually-deploying-Azure-functions)
* [Creating a CI/CD Pipeline](https://github.com/jsmithdenverdev/HelloAzure/wiki/Creating-a-CI-CD-Pipeline)