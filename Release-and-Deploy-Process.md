![Model Image](https://github.com/obperryo/Swatch/raw/master/IsoSwitch%20Release%20and%20Deployment%20Model%20v1.png)

### Release readiness:

Meeting/Desktop
1. Have a pre-release meeting.
1. Create a release folder setup using the folder template found [here](https://github.com/obperryo/Swatch/raw/master/Deployment%20Release%20Template.zip).
1. Review fill out the checksheet found in the template folder.
1. Apply the version number to the files and folders.
1. Place release folder template on share drive to collect files.
1. Add Jira tracking Excel file to the deployment release folder.
1. Have release readiness meetings as needed.
1. When ready, continue with release and deployment.

### Release and deployment, execute in the following in order:

WinSCP - `Develop to Cert only`
1. Freeze developmnet activity.
1. Backup IsoSwitch folder.
1. Download IsoSwitch backup file to your local release folder.
1. Backup MySQL database, prepend DEV and append yyyymmdd.
1. Downlaod MySQL database to your local release folder.

GitHub - `Develop to Cert only`
1. Create new cert branch from develop branch.
1. Un-Freeze development activity.

GitHub - `Cert to Cert only`
1. Create new cert branch from existing cert branch.
1. Pull feature/fix branch to new cert branch.	

GitHub - `Cert to Master only`
1. Pull request into master branch.		
	
Eclipse - `Develop to Cert and Cert to Cert`
1. Pull down new cert branch.
1. Run Gradle tasks and make all new jars.
1. Run smoketest.
1. Commit changes commenting version in the following format: release-x.x.x.rc and jar build.
1. Pushed the new cert branch.

GitHub - `Develop to Cert and Cert to Cert`
1. Set branch protection on new cert branch (equal to setting in master branch).
1. Create new pre-release in GitHub off new cert branch - Add Jiras to description.
1. Download release zip file to your local release folder.
	
GitHub - `Cert to Master`
1. Create new release in GitHub off master branch - Add Jiras to description.
1. Download release zip file to your local release folder.	

Desktop
1. Move WF1 jar files from zip folder Support Library to deployment folder.
1. Complete rest of the deployment folder files by adding any additional config or jars.
1. Complete deployment instructions using template in deployment release folder template.
1. Zip up deployment folder for to add to the deployment Jira.
1. Review checksheet and complete.

Jira
1. Create deployment Jira and attach deployment instructions.
	
GitHub
1. Zip up release folder and attach to GitHub Release.