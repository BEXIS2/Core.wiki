### Issue
Could not find a part of the path Console\Workspace\Modules\Modules.Catalog.xml
The application is not able to load the Modules.Catalog.xml for the registered moules in BEXIS 2. 

### Solutions
1. Check the workspace path in the web.config.

`<add key="WorkspacePath" value="" />` <br>
`<add key="DataPath" value="" />`

