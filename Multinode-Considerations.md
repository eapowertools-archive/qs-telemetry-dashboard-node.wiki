 ## Using the Telemetry Dashboard in a multinode scenario
 Before we go into trying to use the Telemetry Dashboard in a multinode scenario, the telemetry dashboard _**HAS**_ to be installed on the central node.

 The reason for this is that the `Generate-Metadata` step can only run on the central node when triggering this task from the QMC. The JavaScript code that does the metadata generation needs to exist on the node where this task is run.

 When running the Telemetry Dashboard on the central node, the dashboard will be able to access all the archived log files that exists in the file share, but it will NOT be able to grab the most recent log files that exist in the %ProgramData% folder from each node. It will only process the log file WHEN the log file rolls over and is archived.

 If you want to get the latest log files in the Telemetry Dashboard, you need to reload the application ON the node you wish to gather the log files from. That means either pinning the app to a specific node, or duplicating the application and pinning the duplicate to that node. The other manditory step is, you will need to copy the `TelemetryMetadata` folder from the %ProgramData% folder on the central node, and place it in the %ProgramData% folder on the node you are wishing to do your reload on. Note that you will have to re-copy this folder EVERYTIME the `Generate-Metadata` task is run, though the task only needs to be run when app metadata changes (basically any changes to an application that is NOT a reload).
