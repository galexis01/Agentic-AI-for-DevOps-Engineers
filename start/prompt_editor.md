scaffold, a minimal, deployabe Azure bicep template.

Requrements:
- Single file: main.bicep
- parameters:
 -location (default to resourcesGroup().location)
 -environmentName (dev/test/prod)
-Deploy ONLY:
 - A Log Analytics Workspace
-Use current, stable API versions
- Add basic tags
- Keep it intentionally minimal and readable 


Do not add:
- Container Apps
- ARC
- Secrets
- Role assignments
