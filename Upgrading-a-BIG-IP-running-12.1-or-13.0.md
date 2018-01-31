# Upgrading a BIG IP running 12.1 or 13.0

## New iRules LX Workspace Import and Update Plugin Configuration
 
1. Navigate to **iRules > LX Workspaces > Import**
2. Name: **WebSSH2-x.y.z** (it's a good idea to include the version in the name for future updates)
### Option 1: Import specific version from downloaded file
3. Source: **Archive File: Choose: WebSSH2-_date_-_version_.tgz** most recent version from [the releases section](https://github.com/billchurch/WebSSH2/releases)
![](https://raw.githubusercontent.com/billchurch/WebSSH2/master/screenshots/bigip/import-new-workspace.png)
### Option 2: Import "current" from URI
3. Source: **Archive URI: (https://raw.githubusercontent.com/billchurch/WebSSH2/master/bin/BIG-IP-ILX-WebSSH2-current.tgz)**
![](https://raw.githubusercontent.com/billchurch/WebSSH2/master/screenshots/bigip/import-workspace-from-uri.png)
### Continued
4. **Import**
5. Navigate to **iRules > LX Plugins**
6. Under **From Workspace:** select the newly imported plugin **WebSSH2-x.y.z**
7. Reload from Workspace. This will result in session termination for existing WebSSH users and the service will be unavailable for a few seconds.
![](https://raw.githubusercontent.com/billchurch/WebSSH2/master/screenshots/bigip/plugin-update-complete.png)
8. All sessions will immediately be using the new workspace after a browser refresh on the client side.
9. In the event the new version does not behave as expected, you may revert to the prior version by changing the workspace back to the previous as in steps 5-7.

