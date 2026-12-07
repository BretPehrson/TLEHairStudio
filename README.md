# TLE Studio website

The site is a single-page informational website rendered by ASP.NET Core. It does not require a database, account, or calendar. Visitors can call Tonya using the contact link.

## Run locally

Install the .NET 10 SDK, then run:

```sh
dotnet run --project TLEHairStudio/TLEHairStudio.csproj
```

Open the address printed by the application. No SQL Server or Docker setup is needed.

## Publish

```sh
dotnet publish TLEHairStudio/TLEHairStudio.csproj -c Release -o ./publish
```

Deploy the contents of `publish` to a host supporting ASP.NET Core 10. The site is server-rendered and requires a .NET host; it is not a static HTML export.

## Deploy to Azure

The **Deploy to Azure App Service** GitHub Actions workflow runs manually and creates or reuses a separate Windows F1 plan and web app. It stops rather than resizing a non-F1 plan or moving an existing app.

1. Create an Azure resource group, or use an existing one. The service principal in the repository's `AZURE_CREDENTIALS` GitHub Actions secret needs Contributor access to that resource group. Verify that the credentials are valid and that the subscription and region allow an F1 plan.
2. Push the changes to GitHub. Under **Actions**, select **Deploy to Azure App Service** and choose **Run workflow**.
3. Enter the resource group, plan name, and a globally unique web app name. The default resource group is `NEPlumbingInc`; change it if needed. If the app name is already taken, choose another. Optionally enter an Azure region for a new plan; otherwise, the resource group's region is used. The region input does not move an existing plan.
4. The workflow publishes the site, creates the F1 resources if needed, deploys, and checks the public page. Its final step prints the site URL.

The Windows App Service environment must support .NET 10. F1 has resource limits, no SLA, and no custom domain support; other Azure resources or a different plan can incur charges.

If Azure reports an F1 instance quota of zero, request an increase in the [Azure Quotas portal](https://aka.ms/azure-quota) or try an eligible region using the workflow's location input.

The previous booking, account, and database source files remain in the repository for future work, but are excluded from the current build and are not available on the site.
