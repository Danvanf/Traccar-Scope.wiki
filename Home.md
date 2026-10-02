 # Welcome to the Traccar-React Wiki
If you used Automatic and moved to Bouncie, this project is built for that exact path.

I have tracked my vehicles since 2015. After Automatic shut down, Bouncie covered core tracking, but I still wanted features and historical control that were missing for my workflow.

Running Traccar in Docker with a Teltonika FMB003 removed monthly tracking costs and gave me full telemetry ownership. Traccar-React grew from that setup into a practical, self-hosted system for trip history, analysis, and diagnostics.

### What this project does
* Imports Bouncie trip and point history into its own database for long-term use.
* Supports Traccar-based telemetry and trip analysis workflows.
* Keeps imports provider-friendly with rate-limited backfill processing.

### Important expectation
Large Bouncie history imports are intentionally paced to avoid overloading provider systems. Importing a full year can take time, but it is designed to be safe and repeatable.
[text](url)
## Start Here
[Project overview:] (https://github.com/Danvanf/Traccar-React#readme) (vscode-file://vscode-app/c:/Program%20Files/Microsoft%20VS%20Code/e4c7e7b1d6/resources/app/out/vs/code/electron-browser/workbench/workbench.html)

Settings and screenshots guide: [https://github.com/Danvanf/Traccar-React/blob/master/docs/SETTINGS_CONFIGURATION_GUIDE.md](vscode-file://vscode-app/c:/Program%20Files/Microsoft%20VS%20Code/e4c7e7b1d6/resources/app/out/vs/code/electron-browser/workbench/workbench.html)

Architecture and operations notes: [https://github.com/Danvanf/Traccar-React/blob/master/AI_OVERVIEW.md](vscode-file://vscode-app/c:/Program%20Files/Microsoft%20VS%20Code/e4c7e7b1d6/resources/app/out/vs/code/electron-browser/workbench/workbench.html)



