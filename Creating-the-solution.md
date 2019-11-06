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

Once the solution is setup and pushed to source we can [create the Azure function](https://github.com/jsmithdenverdev/HelloAzure/wiki/Creating-the-Azure-function).