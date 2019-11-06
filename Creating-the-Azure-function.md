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

After we have the function created and commited to source we need to [create the Azure resources](https://github.com/jsmithdenverdev/HelloAzure/wiki/Creating-the-Azure-resources) to support it.