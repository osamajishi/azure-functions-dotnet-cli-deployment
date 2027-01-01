# Deploying a .NET Azure Function with the Command Line

## Objective

Create a C# isolated worker Function project with Azure Functions Core Tools, provision the storage account and Function App with Azure CLI, publish the project, and validate the deployed endpoint.

## Resources Created

- Function App `azurefunctiontestapp13` in East US, .NET 8 isolated worker
- App Service plan `EastUSPlan`, Consumption Y1, in East US
- Storage account `strfunctiontest13`, Standard LRS, in East US
- HTTP trigger function `HttpExample`, anonymous authorization, GET and POST

## Implementation

### 1. Create the local project

Initialized the local project with `func init LocalFunctionProj --worker-runtime dotnet-isolated --target-framework net8.0`.

![Create function project](images/01-create-function-project.png)

### 2. Add the HTTP trigger

Created the `HttpExample` function with `func new` using the HTTP trigger template and anonymous authorization.

![Add HTTP trigger](images/02-add-http-trigger.png)

### 3. Create the storage account

Provisioned `strfunctiontest13` with Azure CLI using Standard LRS and public blob access disabled.

![Create storage account](images/03-create-storage-account.png)

### 4. Create the Function App

Provisioned `azurefunctiontestapp13` with `az functionapp create` on a consumption plan in East US, Functions version 4, bound to the storage account.

![Create Function App](images/04-create-function-app.png)

### 5. Test locally

Started the local Functions host with `func start` and tested `http://localhost:7071/api/HttpExample` in a browser.

![Run locally](images/05-run-locally.png)

![Test local endpoint](images/06-test-local-endpoint.png)

### 6. Publish to Azure

Published the project with `func azure functionapp publish azurefunctiontestapp13`, completing the build, zip deployment, and trigger syncing.

![Publish to Azure](images/07-publish-to-azure.png)

![Deployment confirmation](images/08-deployment-confirmation.png)

### 7. Review the deployed resources

Reviewed the resource group to confirm the Function App, App Service plan, and storage account in East US.

![Resource group resources](images/09-resource-group-resources.png)

## Validation

Opened the deployed endpoint, which returned the welcome message, and connected to the Function App log stream with `func azure functionapp logstream`.

![Verify deployed function](images/10-verify-deployed-function.png)

![Stream logs](images/11-stream-logs.png)

## Key Learnings

- Azure Functions Core Tools project and function creation
- Provisioning storage and a consumption Function App with Azure CLI
- Local testing and command line publishing
- Live log streaming for a deployed Function App
