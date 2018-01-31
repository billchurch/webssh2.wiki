# Upgrading a BIG IP running 12.1 or 13.0

## New iRules LX Workspace Import and Update Plugin Configuration
 
1. Navigate to **iRules > LX Workspaces > Import**
2. Name: **WebSSH2-x.y.z** (important, name must be identical, imported iRule relies on this)
3. Source: **WebSSH2-_date_-_version_.tgz** most recent version from [the releases section](https://github.com/billchurch/WebSSH2/releases) or import the current version from 
(https://raw.githubusercontent.com/billchurch/WebSSH2/master/bin/BIG-IP-ILX-WebSSH2-current.tgz)
4. **Import**
5. Navigate to **iRules > LX Plugins**
6. Under **From Workspace:** select the newly imported plugin **WebSSH2-x.y.z**
7. Reload from Workspace. This will result in session termination for existing WebSSH users and the service will be unavailable for a few seconds.
8. All sessions will immediately be using the new workspace after a browser refresh on the client side.
9. In the event the new version does not behave as expected, you may revert to the prior version by changing the workspace back to the previous as in steps 5-7.

