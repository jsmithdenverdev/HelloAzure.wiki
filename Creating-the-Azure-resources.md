## Creating the Azure resources
Now that we have a solution and an Azure function it's time to create resources in Azure to support the function.
This section assumes you are logged into your Azure account.

### Creating a Resource Group.
A resource group is a collection of resources in Azure. We will group all of our resources under a group named "HelloAzureGroup"

1. Enter the **Create a resource group** wizard
2. Under Subscription select "Free Trial" 
3. Name the resource group "HelloAzureGroup"
4. Set the region to whatever is appropriate
4. Skip tags
5. Confirm the details and create the group


### Creating a Function App
A function app is a collection of serverless functions. We will add our `SayHello` function to the function app we create.

1. Enter the "Function App" wizard
2. Under Subscription select "Free Trial"
3. Under Resource Group select "HelloAzureGroup"
4. Name the function app "HelloAzureFunctions-<GUID>"
    1. A function app must have a unique name across all of Azure
5. Under Runtime stack select ".NET Core"
6. Set the region to whatever is appropriate
7. Leave all the details under Hosting to their defaults
8. Skip Monitoring and Tags
9. Confirm the details and create the function app

### Creating an API Management Service
An API management service allows you to create API endpoints and expose your functions via those endpoints

1. Enter the "API Management Service" wizard
2. Name the management service "HelloAzureAPI-<GUID>"
    1. An API management service must have a unique name across all of Azure
3. Under Subscription select "Free Trial"
4. Under Resource Group select "HelloAzureGroup"
5. Set the location to whatever is appropriate
6. Under the Organization Name enter "helloazure"
7. Confirm your email under Administrator email
8. Under Pricing tier select "Developer (No SLA)"

### Creating an API
Once the API management service has been created we can create an API under it.

1. Navigate to the created API management service.
2. Select APIs
