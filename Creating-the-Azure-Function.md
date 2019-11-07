## Introduction
In this section we will be creating an Azure Function in our `HelloAzure.Functions` project. We will add an assembly reference to `HelloAzure.BusinessLogic`. And we will reference our `GreetingService` class in the function we create.

## Prerequisites
To create the Azure Function we will be using the azure-functions-core-tools cli. Instructions for installing the CLI can be found [here](https://github.com/Azure/azure-functions-core-tools#installing). To add an assembly reference from our BusinessLogic assembly we'll use the dotnet cli which is included in the .NET Core SDK. We will be using version 2.1 of the SDK. The SDK installer can be found [here](https://dotnet.microsoft.com/download). 

We will be using the command line in this section. Some basic knowledge of the command line will be useful. 

Shell commands will be prefixed with `$`.

This wiki assumes that you have created a repository in a source control provider such as GitHub and that you have cloned that repository locally.

## Creating the Azure Function
1. Change directories into the `Functions` project of your locally cloned repository.
    ```sh
    $ cd ~/code/HelloAzure/HelloAzure.Functions/
    ```
2. Create a new Azure Function in the project.
    ```sh
    $ func new
    ```
    1. This will start the function creation wizard.
    2. When prompted for a trigger select `Http Trigger`.
    4. Name the function `SayHello`.
    5. You should see the following output
        ```sh
        The function "SayHello" was created successfully from the "HttpTrigger" template.
        ```
3. Your `HelloAzure.Functions/` directory should now have a `SayHello.cs` file in it.
    ```
    .
    +-- HelloAzure.Functions/
    |   +-- SayHello.cs
    |   +-- ...
    ```

## Adding a reference to our BusinessLogic assembly
1. From your `HelloAzure.Functions/` directory add a reference to the BusinessLogic assembly.
    ```sh
    $ dotnet add reference ../HelloAzure.BusinessLogic/HelloAzure.BusinessLogic.csproj
    ```
    1. This command will add a project reference to your `HelloAzure_Functions.csproj` file that points to the `HelloAzure.BusinessLogic` project.


## Add "business logic" to the function
1. In a text editor modify the contents of `SayHello.cs`
    ```diff
    using System;
    using System.IO;
    using System.Threading.Tasks;
    using Microsoft.AspNetCore.Mvc;
    using Microsoft.Azure.WebJobs;
    using Microsoft.Azure.WebJobs.Extensions.Http;
    using Microsoft.AspNetCore.Http;
    using Microsoft.Extensions.Logging;
    using Newtonsoft.Json;
    + using HelloAzure.BusinessLogic;
    
    namespace HelloAzure.Functions
    {
        public static class SayHello
        {
            [FunctionName("SayHello")]
            public static async Task<IActionResult> Run(
                [HttpTrigger(AuthorizationLevel.Function, "get", "post", Route = null)] HttpRequest req,
                ILogger log)
            {
   +            GreetingService greetingService = new GreetingService();
                log.LogInformation("C# HTTP trigger function processed a request.");
    
                string name = req.Query["name"];
    
                string requestBody = await new StreamReader(req.Body).ReadToEndAsync();
                dynamic data = JsonConvert.DeserializeObject(requestBody);
                name = name ?? data?.name;
    
   -            return name != null
   -                ? (ActionResult)new OkObjectResult($"Hello, {name}")
   -                : new BadRequestObjectResult("Please pass a name on the query string or in the request body");
   +            if (name != null) {
   +                string greeting = greetingService.GetGreeting(name);
   +                return (ActionResult)new OkObjectResult(greeting);
   +            }
   +
   +            return new BadRequestObjectResult("Please pass a name on the query string or in the request body");
            }
        }
    }
    ```
    1. In our changes we added a using statement for `HelloAzure.BusinessLogic`.
    2. Next we instantiated an instance of the `GreetingService`.
    3. Finally we modified the return logic to generate a greeting using our `GreetingService` instead of using a hard-coded string.


## Recap
In this section we added an Azure Function to our `HelloAzure.Functions` project. We added a reference to our `HelloAzure.BusinessLogic` class library. And finally we added some sample business logic to illustrate how you might add logic to a function.

This would be a good time to commit the changes you've made to source.

The next step is to [create Azure Function resources in the Azure portal](https://github.com/jsmithdenverdev/HelloAzure/wiki/Creating-the-Azure-resources).