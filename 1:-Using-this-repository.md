To use this repository you can first import it into Azure DevOps.

There are a number of ways you can do this. For example, you can [import the repository directly into Azure Repos](https://learn.microsoft.com/en-us/azure/devops/repos/git/import-git-repository?view=azure-devops&WT.mc_id=DP-MVP-5004032) within Azure DevOps.

Once done, you can add the existing YAML file in the [AzureDevOpsTemplates folder](https://github.com/kevchant/AzureDevOps-FabricDWDBProject/tree/main/AzureDevOpsTemplates) as a new pipeline.  I cover in another blog post how to [connect a Database Project in Azure Repos to Azure Pipelines](https://www.kevinrchant.com/2022/03/28/connect-a-database-project-in-azure-repos-to-azure-pipelines/).

If you are going to use the contents of the repository for testing then you will need to [create a variable group](https://learn.microsoft.com/en-us/azure/devops/pipelines/library/variable-groups?view=azure-devops&tabs=yaml&WT.mc_id=DP-MVP-5004032). At the very least you will need the below variables configured:

- BuildConfiguration - Configuration for build (Dev, Test, Release, etc). Release tends to be a common one.
- SQLPoolartifactname - A name for the created artifact
- AzureSubscription - A reference to an Azure subscription is required for the task to work, can be any one as will not be used
- aadSqlUsername - Azure AD/Microsoft Entra account used
- aadSqlpw - Azure AD/Microsoft Entra account used
- DestSQLConnString - The connection string for the Fabric Data Warehouse (found in the settings of your Microsoft Fabric Data Warehouse)
- DestinationDW - The name of the Data Warehouse
- Targetfile - Name of the dacpac file created (default is same name as .sqlproj file, in this case FabricDWproject.dacpac)




