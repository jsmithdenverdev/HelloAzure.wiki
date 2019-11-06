## Azure Functions
This document details the process to create a new .NET Core solution with two projects. One contains Azure functions that will be deployed through a CI/CD process to an Azure Resource Group. The other represents a shared class library containing our business logic. This document also covers the creation of resources in Azure that will allow a function to be deployed and triggered via an Http event. Finally this document covers the steps needed to build a CI/CD pipeline in Azure Devops that will build the solution, and deploy our function artifacts when we merge into Master in a git repo.


### Table of contents

* [Prerequisites](#prerequisites)
* [Source control setup](#source-control-setup)
* [Creating the solution](#creating-the-solution)
* [Creating an azure function](#creating-the-solution)
* [Creating the Azure resources](#creating-the-azure-resources)
* [Manually deploying the solution](#manually-deploying-the-solution)
* [Creating the CI/CD Pipeline](#creating-the-ci/cd-pipeline)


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


### Source control setup
1. Using the command line change directories to your repository `$ cd ~/code/HelloAzure`
2. Ensure you are on the develop branch of your repository `$ git checkout develop`
    1. If you have not created a develop branch you can run the command `$ git checkout -b develop` to create a branch named develop and switch to it. 
    2. You can then run `$ git push -u origin develop` to push that empty branch to your origin.


### Creating the solution
To create our .NET Core solution we will be using the `dotnet` cli which is included with the .NET Core SDK. 

1. Change directories into your repository `$ cd ~/code/HelloAzure`
2. Create a new .NET Core solution `$ dotnet new solution -n HelloAzure -o .`
    1. The `dotnet new ...` command creates a new object for us, in this case a solution.
    2. The `-n HelloAzure` flag is the name of the solution
    3. The `-o .` flag is where to output the results of the create operation, in this case we want the output to go in our current directory.
3. Create a new Azure Functions project `$ func init HelloAzure.Functions`
    1. When prompted choose the dotnet runtime.
    2. This creates our functions project and places it in a directory named `HelloAzure.Functions`. The name can be anything, I stuck with namespacing the project under the solution.
    3. The azure core tools cli will replace `.` chars with `_` in the csproj file name resulting in `HelloAzure_Functions.csproj`.
4. Link the new project to the solution `$ dotnet sln add HelloAzure.Functions/HelloAzure_Functions.csproj`
    1. This will add a reference for this project to our solution.
5. Create a new class library to contain business logic `$ dotnet new classlib -n HelloAzure.BusinessLogic`
    1. This command is the same as the command in step 2, with the caveat that we create a classlibrary and not a solution.
6. Link the new class library to the solution `$ dotnet sln add HelloAzure.BusinessLogic/HelloAzure.BusinessLogic.csproj`
7. Rename the `Class1.cs` file in `HelloAzure.BusinessLogic/` to `GreetingService.cs` `$ mv HelloAzure.BusinessLogic/Class1.cs HelloAzure.BusinessLogic/GreetingService.cs`
8. Replace the contents of `GreetingService.cs` with the following
    ```csharp
    namespace HelloAzure.BusinessLogic
    {
        public class GreetingService
        {
            public string GetGreeting(string name)
            {
                return $"Hello, {name}";
            }
        }
    }

    ```
    
If you followed the above steps correctly you should now have a project that is structured like so

```
.
+-- .gitignore
+-- HelloAzure.sln
+-- HelloAzure.BusinessLogic/
|   +-- GreetingService.cs
|   +-- HelloAzure.BusinessLogic.csproj
+-- HelloAzure.Functions/
|   +-- .vscode/
|   +-- .gitignore
|   +-- HelloAzure_Functions.csproj
|   +-- host.json
|   +-- local.settings.json
```

You should now commit those changes to your source control provider.
1. Ensure you are still on develop
2. Add the changes `$ git add HelloAzure.sln HelloAzure.BusinessLogic/ HelloAzure.Functions/`
3. Commit the changes `$ git commit -m "Created a solution, a BusinessLogic assembly and a Functions assembly"`
4. Push the changes to your origin `$ git push`

You may browse my commit [here](https://github.com/jsmithdenverdev/HelloAzure/tree/ede369eb2c19ee4175ab2bb35bf085879072d72d)


### Creating an azure function
Now that we've created a solution and a project for housing our functions it's time to create a function.

1. Change directories into the functions project `$ cd HelloAzure.Functions`
2. Create a new function `$ func new`
    1. When prompted select Http Trigger
    2. Name the function `SayHello`
3. Add a reference to our BusinessLogic class library `$ dotnet add reference ../HelloAzure.BusinessLogic/HelloAzure.BusinessLogic.csproj`
4. Modify the `SayHello` function to use the `GreeterService` from `HelloAzure.BusinessLogic/`
    ```csharp
    using System;
    using System.IO;
    using System.Threading.Tasks;
    using Microsoft.AspNetCore.Mvc;
    using Microsoft.Azure.WebJobs;
    using Microsoft.Azure.WebJobs.Extensions.Http;
    using Microsoft.AspNetCore.Http;
    using Microsoft.Extensions.Logging;
    using Newtonsoft.Json;
    using HelloAzure.BusinessLogic;
    
    namespace HelloAzure.Functions
    {
        public static class SayHello
        {
            [FunctionName("SayHello")]
            public static async Task<IActionResult> Run(
                [HttpTrigger(AuthorizationLevel.Function, "get", "post", Route = null)] HttpRequest req,
                ILogger log)
            {
                GreetingService greetingService = new GreetingService();
                log.LogInformation("C# HTTP trigger function processed a request.");
    
                string name = req.Query["name"];
    
                string requestBody = await new StreamReader(req.Body).ReadToEndAsync();
                dynamic data = JsonConvert.DeserializeObject(requestBody);
                name = name ?? data?.name;
    
                if (name != null) {
                    string greeting = greetingService.GetGreeting(name);
                    return (ActionResult)new OkObjectResult(greeting);
                }
    
                return new BadRequestObjectResult("Please pass a name on the query string or in the request body");
            }
        }
    }
    ```

Now that we have a function stubbed out we should commit it to source.

### Creating the Azure resources


### Manually deploying the solution


### Creating the CI/CD Pipeline