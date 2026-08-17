## Managed Service Accounts
Microsoft recommends using Managed Service Account (MSA) to allow external resources to SQL Server with the minimum privileges necessary. Always use SQL Server Configuration Manager to change the account name used by the database engine and agent to perform additional configuration such as updating Windows local security store. 

### Set password not to expire. 

Provision the following domain level service accounts to assign during installation: 

1. SQL Server Database Engine
   1. DOMAIN\svc.sql.mssql.inst
1. SQL Server Agent
   1. DOMAIN\svc.sql.mssql.agt
1. SQL Server Analysis Services
   1. DOMAIN \svc.sql.mssql.ssas
1. SQL Server Reporting Services
   1. DOMAIN \svc.sql.mssql.ssrs
1. SQL Server Integration Services
   1. DOMAIN \svc.sql.mssql.ssis

> Naming Convention: type.category.app.name