## Creating the Azure resources
Now that we have a .NET Core solution and an Azure function it's time to create resources in Azure to support the function.

We will create the following
* Azure Resource Group
  * A resource group is a collection of resources in Azure. All the resources we manually create (and any resource dependencies that are automatically created) will be added to this group.
* Function App
  * A Function App allows us to group related functions together into one unit and manage deployments, resource sharing, and more.
* API Management Service
  * An API Management Service will allow us to put a facade in front of our Azure functions and call them via HTTP endpoints.

__Note__ We will be using several wizards in Azure to create these resources. I am only calling out configuration that you need to manually set or be aware of. Configuration not called out in steps below can be left in its default state.

### Creating the Resource Group.
1. Start the **Create a resource group** wizard
3. Name the resource group `HelloAzureGroup`
5. Confirm the details and create the group


### Creating a Function App
1. Start the **Function App** wizard
2. Under Subscription ensure _Free Trial_ is selected
3. Under Resource Group ensure _HelloAzureGroup_ is selected.
4. Name the function app `HelloAzureFunctions-<GUID>`
    1. A function app must have a unique name
5. Under Runtime stack ensure _.NET Core_ is selected
6. Leave all the details under Hosting, Monitoring, and Tags to their defaults
7. Confirm the details and create the function app

### Creating an API Management Service
1. Start the **API Management Service** wizard
2. Name the management service `HelloAzureAPI-<GUID>`
    1. An API management service must have a unique name
3. Under Subscription ensure _Free Trial_ is selected
4. Under Resource Group ensure _HelloAzureGroup_ is selected
5. Under the Organization Name enter `helloazure`
6. Confirm your email under Administrator email
7. Under Pricing tier ensure _Developer (No SLA)_ is selected

Once we have created our resources we can either [manually](https://github.com/jsmithdenverdev/HelloAzure/wiki/Manually-deploying-Azure-functions) deploy our functions to them. Or we can setup a [CI/CD](https://github.com/jsmithdenverdev/HelloAzure/wiki/CI-CD-Setup) process to deploy the functions.  
