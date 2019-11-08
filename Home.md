## Introduction
This wiki is intended to guide you through the process of creating and deploying an Azure Function written in .NET Core. Along the way we will learn how to create a .NET Core Solution from the comnmand line, create and reference a shared class library, test a function locally, and automate its deployment through a CI/CD process. This wiki does not cover the process of exposing your Azure Function App through the Azure API Managment Service, but there are [tutorials](https://docs.microsoft.com/en-us/azure/api-management/import-function-app-as-api) for that.

This guide was written in part as a learning exercise while I worked through learning about Azure Serverless. There are undoubtedly gaps in it, but I attempted to minimize them as much as possible.

Each section can be treated as a self contained tutorial. Each section follows a similar structure.

- Introduction
    - Outlines what will be covered in the section, and what the output should be.
- Prerequisites
    - Calls out any prerequisites needed for the section and covers how to obtain them.
- Content
- Recap
    - Serves as a quick recap to show you all the work you just accomplished 😊.

The sections follow the order laid out below, but theoretically could be read out of order. For instance if you already have a .NET Core Azure Function project setup and just want to understand the process I went through to setup CI/CD in Azure Devops you could jump right to _Automate the function deployment with a CI CD pipeline_.

## Table of contents

* [Creating the .NET Core Solution](https://github.com/jsmithdenverdev/HelloAzure/wiki/Creating-the-.NET-Core-Solution)
* [Creating the Azure function](https://github.com/jsmithdenverdev/HelloAzure/wiki/Creating-the-Azure-Function)
* [Creating the Azure Function resources](https://github.com/jsmithdenverdev/HelloAzure/wiki/Creating-the-Azure-Function-resources)
* [Deploying the deploying Azure Function](https://github.com/jsmithdenverdev/HelloAzure/wiki/Deploying-the-Azure-Function)
* [Automate the function deployment with a CI CD pipeline](https://github.com/jsmithdenverdev/HelloAzure/wiki/Automate-the-function-deployment-with-a-CI-CD-pipeline)