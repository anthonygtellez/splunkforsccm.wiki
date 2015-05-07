To deploy on SCCM you will need to download 3 objects and package them in a folder. 
Alternatively you can download the packages I've provided:
	• A .bat file which has the install instructions for the package
	• The folder org_all_deploymentclient with all of the configurations set in deploymentclient.conf
	• A copy of the msi installer for x64/x86 systems

## Preparing the packages
### Manual Creation:
You need to set the name in the .bat file for the version of the .msi installer you have chose to install. <br/>
`msiexec.exe /i "splunkforwarder-6.2.2-255606-x64-release.msi"`<br/><br/>
Update deploymentclient.conf with the correct target URI of your deployment server<br/>
`org_all_deploymentclient/local/deploymentclient.conf`<br/>
`[target-broker:deploymentServer]`<br/>
`# Change the targetUri`<br/>
`targetUri = deploymentserver.splunk.mycompany.com:8089`<br/>
You need to put the .msi installer and .bat file in the root directory of the package folder<br/>
`├── splunkforwarder_6.2.2-x64`<br/>
`│   ├── install_splunk.bat`<br/>
`│   ├── org_all_deploymentclient`<br/>
`│   │   ├── local`<br/>
`│   │   │   ├── app.conf`<br/>
`│   │   │   └── deploymentclient.conf`<br/>
`│   │   └── metadata`<br/>
`│   │       └── local.meta`<br/>
`│   └── splunkforwarder-6.2.2-255606-x64-release.msi`<br/>
Update the output name of the org_all_deploymentclient folder to your organizaton's name<br/>
`xcopy org_all_deploymentclient "%ProgramFiles%\SplunkUniversalForwarder\etc\apps\organizationname_all_deploymentclient"`

### Use Repo Packages:
Change the target uri in deploymentclient.conf<br/>
`org_all_deploymentclient/local/deploymentclient.conf`<br/>
`[target-broker:deploymentServer]`<br/>
`# Change the targetUri`<br/>
`targetUri = deploymentserver.splunk.mycompany.com:8089`<br/>
Update the output name of the org_all_deploymentclient folder to your organizaton's name<br/>
`xcopy org_all_deploymentclient "%ProgramFiles%\SplunkUniversalForwarder\etc\apps\organizationname_all_deploymentclient"`