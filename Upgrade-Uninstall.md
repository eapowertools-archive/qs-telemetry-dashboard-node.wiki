 ## Upgrading/Uninstalling
  - The uninstaller will remove the code which fetches the metadata, and the tasks. It will leave the extensions, app, and data connections in place. If you are uninstalling OR upgrading and want the latest versions of the extensions used or the app, remove or rename the old resources.

  
## Manual Uninstall
In the event that the uninstaller fails to remove the Telemetry Dashboard from your system, you can follow the steps listed to remove the Telemetry Dashboard in its entirety.
  #### Qlik Sense share folder
  - Locate your Qlik Sense share folder. This will be the folder listed under 'Root folder' in the 'Service Cluster' settings in the QMC. Once you find this folder, navigate to it, and delete the 'TelemetryDashboard' folder that exists within it.

  #### Qlik Sense content
  - There are 5 assets that get created in the Qlik Sense environment that also need to be deleted.  
    - Data connection - EngineSettingsFolder  
    - Data connection -  TelemetryMetadata  
    - Task - TelemetryDashboard-1-Generate-Metadata  
    - Task - TelemetryDashboard-2-Reload-Dashboard  
    - App - Telemetry Dashboard  
  *note that if you delete the app first, it will in turn delete the associated reload task 'TelemetryDashboard-2-Reload-Dashboard'*