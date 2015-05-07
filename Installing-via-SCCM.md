1. To install via SCCM you need to add the entire folder containing the installer, .bat and org_all_deploymentclient as a package. You can do this by creating a new package, selecting ‘This package contains source files’ and setting the target directory. In this case we want to choose the root folder which contains all of the files.<br/>
`├── splunkforwarder_6.2.2-x64` `<-Root Folder`<br/>
`    ├── install_splunk.bat`<br/>
`    ├── org_all_deploymentclient`<br/>
`    │   ├── local`<br/>
`    │   │   ├── app.conf`<br/>
`    │   │   └── deploymentclient.conf`<br/>
`    │   └── metadata`<br/>
`    │       └── local.meta`<br/>
`    └── splunkforwarder-6.2.2-255606-x64-release.msi`<br/>
<br/>
2. Create a new program, enter the same name as the package created in step 1. Under ‘Command line’ enter _install_splunk.bat_ this is the command which will start the installation. Fill out the next prompt for an estimated disk space.<br/>
3. Select ‘This program can run only on specified client platforms’ and ensure it matches the version of the Universal Forwarder you are attempting to deploy (x86 or x64).<br/> 
4. Under ‘Program can run:’ select ‘Whether or not a user is logged on’
*Click next on all of the rest of the prompts until you see close. Once you've reached that prompt go ahead and click _close_<br/>
5. To distribute the software: right-click on the package and select ‘distribute -> software’<br/>
* Select the distribution points, When asked ‘Do you want to create a program from this package’ select ‘No’ <br/>
* Select ‘Finish’, ‘Next’ and then ‘Close’<br/>
6. Create the advertisement<br/>
* Right-click advertisements Select ‘New -> Advertisment’<br/>
* Give the advertisement a name <br/>
* Select the package you created in `step 1` and the program you created in `step 2`<br/>
* Select the collection of nodes you wish to deploy to <br/>
* Click next until you get to the prompt about distribution. Select both ‘Download content from distribution point and run locally’<br/>
* Click next on all of the rest of the prompts until you see close. Once you've reached that prompt go ahead and click _close_