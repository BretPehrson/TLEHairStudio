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

The **Deploy to Azure App Service** GitHub Actions workflow runs manually and creates a separate Linux web app on the existing B1 plan. It does not create, resize, or move an App Service plan. The new app shares the plan's compute resources with its existing apps.

1. The service principal in the repository's `AZURE_CREDENTIALS` GitHub Actions secret needs Contributor access to the resource group containing the existing plan.
2. Push the changes to GitHub. Under **Actions**, select **Deploy to Azure App Service** and choose **Run workflow**.
3. Confirm the resource group and Linux B1 plan. The defaults are `NEPlumbingInc` and `ASP-NEPlumbingInc-9fe1` in Canada Central. Enter a globally unique web app name; if it is taken, choose another. The workflow will not overwrite an existing app that does not carry its `tle-site=managed` tag.
4. The workflow publishes the site, creates the web app if needed, deploys, and checks the public page. Its final step prints the site URL. Use the same app name for later deployments.

An additional app shares the B1 plan's existing compute capacity rather than creating another plan charge, but other Azure services or increased usage can incur charges. Monitor the plan's CPU and memory. Moving the plan or other resources to West US 2 is a separate migration.

The previous booking, account, and database source files remain in the repository for future work, but are excluded from the current build and are not available on the site.
