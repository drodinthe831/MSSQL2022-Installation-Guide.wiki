Interactive
 Installation
1. Disable Windows firewall prior to installation. 
1. Mount the Microsoft SQL Server installation to any drive letter. 
1. Launch setup.exe with the ‘Run as Administrator’ option by right-clicking on the icon.
1. Select Installation -> New SQL Server stand-alone installation or add features to an existing installation, which is typically the top menu option.
1. Enter the product key if the key is not prepopulated.
1. Accept license and terms and click the next button.
1. Correct “Failed” or “Warning” status items.
   1. Windows Firewall warnings is when the host firewall is active. 
1. On select ‘Database Engine Services’ as the feature selection unless otherwise specified by the software vendor. It is strongly recommended other feature selections have their dedicated server as a best practice. 
1. Leave the directory paths for the feature selection as the default. 
1. Accept the default instance unless otherwise specified by the vendor.
   1. Click ‘Next’ button to continue. 
1. Set SQL Agent and Database Engine service account. Passwords are located in KeyPass.
   1. SQL Database Engine = DOMAIN\svc.sql.mssql.inst
1. Set the ‘SQL Agent Service’ to Automatic on the server configuration page
   1. SQL Server Agent = Domain\svc.sql.mssql.agt
   1. Check ‘Grant Perform Volume Maintenance Tasks privilege to SQL Server Engine Service’. 
1. On the Database Engine Configuration installation window define the following parameters for each tab: 
   1. Set Authentication Mode to ‘Mixed Mode’ and set the system administration password. 
1. Press ‘Add Current User’ to Specify SQL Server administrator or whomever should have administration right to the SQL server. Typically, this privilege resides with the DBA like the following:
   1. Specify the SQL Server Administrators group = Domain\SQL-AD-GRP
1. Click on the ‘Data Directories’ tab to specify directory paths by using the following:
   1. Data root directory: D:\DBDATA\
   1. User database Directory: D:\DBDATA\
   1. User database log directory: L:\DBLOGS\
   1. Backup Directory can remain the default unless otherwise specified with the following:
      1. \\domain-share\sqlbackup\
1. Click on the Temp DB tab to set the Temp DB parameters. 
  1. Set the number of files to 8
  1. Set the Initial size (MB): 8,192 MB 
  1. Set Temp DB log file to 100 MB
  1. Set Auto growth (MB) to 64 MB 
  1. Set temp database directory to T:\DBTEMP\ 
  1. Set log database directory to T:\DBTEMP\
1. MaxDOP is set as a default. 
1. The default SQL server configuration setting is set to use unlimited memory, which can potentially cause poor performance. If SQL server memory is inadequate, the SQL instance is forced to use a page file instead of RAM.
  1. Navigate the ‘Memory’ tab. 
  1. Review the below memory the below chart to find the recommended settings.
  1. Set memory based on the suggested minimum and maximum settings. 
  1. If required by applications, enable the FILESTREAM feature if required by application for storing multimedia. 
1. Review the installation summary to validate the database parameters. Press the ‘Install’ button to perform the installation. Press the ‘Back’ button to correct any discrepancies.
1. On the complete screen, verify each of the installation steps have succeeded. If not, obtain the summary log for analysis. 
 
Install Latest Service Pack and CU
1.	Update to the latest SQL 2022 update from Microsoft site
a.	[https://learn.microsoft.com/en-us/troubleshoot/sql/releases/download-and-install-latest-updates](applewebdata://4C8E6FAC-9852-42C3-AAED-F1DE2DA530B7/a.%09https:/learn.microsoft.com/en-us/troubleshoot/sql/releases/download-and-install-latest-updates)
2.	Optionally, patches are accessible on Microsoft’s site to install the latest update manually.
a.	Check [Microsoft TechNet](https://dliflc01.sharepoint.com/teams/DCSIT/Shared%20Documents/i.%09https:/technet.microsoft.com/en-us/library/ff803383.aspx) site for the latest updates 
b.	Check the product version to obtain the latest cumulative update.
3.	Disconnect database user connections, including service connections prior to applying database engine patches.
4.	For production servers 
a.	Backup ‘master’ database prior to update for safe measure. 
5.	Apply SQL server patches or cumulative updates.