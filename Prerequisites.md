### Prerequisites
1. A repo in source control (github, bitbucket, etc). 
    1. While not completely required this will make building out the pipeline much easier. It is also suggested to use source control when working on software projects.
    2. This document will assume that you have created a repository in your source control provider of choise.
    3. This document assumes that you have cloned your repository locally and have configured a master and develop branch.
    4. I named my repository HelloAzure. Feel free to name yours whatever you'd like.
2. Some knowledge of the command line.
    1. This document makes heavy use of the command line.
    2. Shell commands are prefixed with `$`.
    3. Any commands that need to be run as root will be prefixed with `#`.
3. The .NET Core SDK. The SDK can be downloaded [here](https://dotnet.microsoft.com/download). We will target .NET Core version 2.1 as this is LTS.
4. The Azure Functions Core Tools. Instructions for downloading the tools can be found [here](https://docs.microsoft.com/en-us/azure/azure-functions/functions-run-local).
5. An Azure account. Sign up [here](https://azure.microsoft.com/en-us/free/). We will be using the free tier.
6. An Azure dev-ops account. Sign up [here](https://azure.microsoft.com/en-us/services/devops/).