In reality, there are multiple ways you can create a database project. Most common ways to create one are either:

1. Download a zip file containing the database project using the button within the Warehouse Editor.
2. Go through a wizard to create on in either [Azure Data Studio](https://learn.microsoft.com/en-us/azure-data-studio/what-is-azure-data-studio?WT.mc_id=DP-MVP-5004032) with the [SQL Database Projects](https://learn.microsoft.com/en-us/sql/azure-data-studio/extensions/sql-database-project-extension?view=sql-server-ver16&WT.mc_id=DP-MVP-5004032) extension installed or a version of Visual Studio Professional or Enterprise.
3. Via the dotnet command by using the newer '[Microsoft.Build.Sql](https://github.com/microsoft/DacFx/tree/main/src/Microsoft.Build.Sql/?WT.mc_id=DP-MVP-5004032)' .NET SDK.

I cover these three methods in more detail in a blog post called ['Three ways to create a Microsoft Fabric Data Warehouse Database Project'](https://www.kevinrchant.com/2024/07/17/three-ways-to-create-a-microsoft-fabric-data-warehouse-database-project/).

In addition, you can work directly with the database project that gets created in your Git repository by Microsoft Fabric Git integration.

Plus, you can create a database project based on your existing delta tables in a Lakehouse. By connecting to the [SQL analytics endpoint](https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-sql-analytics-endpoint?WT.mc_id=DP-MVP-5004032).

I cover how you can do this in the below post:

[Create a Microsoft Fabric Data Warehouse Database Project from a Lakehouse](https://www.kevinrchant.com/2023/11/13/create-a-microsoft-fabric-data-warehouse-database-project-from-a-lakehouse/)