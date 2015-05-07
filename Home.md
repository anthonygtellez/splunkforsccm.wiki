**To deploy on SCCM you will need to download the repo and and update org_all_deploymentclient in each x86 & x64 folder.** <br/>
Alternatively you create your own package using the template I've created.<br/>
**You will need:**<br/>
	• A .bat file which has the install instructions for the package<br/>
	• The folder org_all_deploymentclient with all of the configurations set in deploymentclient.conf<br/>
	• A copy of the splunk uf msi installer for x64/x86 systems<br/>

## Preparing the packages
### Use Repo Packages:
`├── splunkforwarder_6.2.2-x64`<br/>
`    ├── install_splunk.bat`<br/>
`    ├── org_all_deploymentclient`<br/>
`    │   ├── local`<br/>
`    │   │   ├── app.conf`<br/>
`    │   │   └── deploymentclient.conf`<br/>
`    │   └── metadata`<br/>
`    │       └── local.meta`<br/>
`    └── splunkforwarder-6.2.2-255606-x64-release.msi`<br/>
1. Change the target uri in deploymentclient.conf<br/><br/>
`org_all_deploymentclient/local/deploymentclient.conf`<br/>
`[target-broker:deploymentServer]`<br/>
`# Change the targetUri`<br/>
`targetUri = deploymentserver.splunk.mycompany.com:8089`<br/><br/>
2. Update the output name of the org_all_deploymentclient folder to your organizaton's name in the .bat file<br/>
`xcopy org_all_deploymentclient "%ProgramFiles%\SplunkUniversalForwarder\etc\apps\organizationname_all_deploymentclient"`

### Manual Creation:
1. You need to set the name in the .bat file for the version of the .msi installer you have chose to install. <br/><br/>
`msiexec.exe /i "splunkforwarder-6.2.2-255606-x64-release.msi"`<br/><br/>
2. Update the output name of the org_all_deploymentclient folder to your organizaton's name in the .bat file<br/><br/>
`xcopy org_all_deploymentclient "%ProgramFiles%\SplunkUniversalForwarder\etc\apps\organizationname_all_deploymentclient"`<br/><br/>
3. Update deploymentclient.conf with the correct target URI of your deployment server<br/><br/>
`org_all_deploymentclient/local/deploymentclient.conf`<br/>
`[target-broker:deploymentServer]`<br/>
`# Change the targetUri`<br/>
`targetUri = deploymentserver.splunk.mycompany.com:8089`<br/>
4. You need to put the .msi installer and .bat file in the root directory of the package folder<br/><br/>
`├── splunkforwarder_6.2.2-x64`<br/>
`    ├── install_splunk.bat`<br/>
`    ├── org_all_deploymentclient`<br/>
`    │   ├── local`<br/>
`    │   │   ├── app.conf`<br/>
`    │   │   └── deploymentclient.conf`<br/>
`    │   └── metadata`<br/>
`    │       └── local.meta`<br/>
`    └── splunkforwarder-6.2.2-255606-x64-release.msi`<br/>

###Next step: [Install via SCCM](https://github.com/anthonygtellez/splunkforsccm/wiki/Installing-via-SCCM)