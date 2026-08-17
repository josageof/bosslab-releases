<table border="0">
<tr>
<td width="120" align="center">
<img src="img/logo.png" width="90">
</td>
<td>

# GeoLab — BOSSLab plugin — Quick User Guide

</td>
</tr>
</table>

BOSSLab is a QGIS plugin designed for importing, processing, and interpreting BOSS acoustic survey data. It allows survey data to be transformed into QGIS layers for visualization, analysis, filtering, and target interpretation in a geospatial workflow.

This document serves as the official user guide for the plugin and includes installation, usage, and uninstallation instructions.

## 1. Overview

The plugin adds a BOSSLab menu to QGIS with tools for:

- importing raw data (**current version only allow import from EdgeTech JSF files**);
- generating acoustic intensity layers and navigation tracks;
- processing 3D volumes and masking the water column;
- applying signal filters and enhancement steps;
- interpreting targets whether on the QGIS map or in the dedicated window;
- exporting results to CSV and integrating them into GIS workflows.

The main file formats supported are:

- .jsf: current external input data format;
- .bos: internal data format for processing and analysis;

## 2. Requirements

Before installing, confirm that your environment meets the minimum requirements:

- Windows OS only (designed and tested extensively on Windows environments).
- QGIS version 4 or higher, with Python plugin support;
- Python included with the QGIS installation;
- NumPy and SciPy libraries;
- optional: pyqtgraph, pyproj, and PyOpenGL for advanced interpretation and 3D visualization features.

The plugin includes a dependency checker to help install missing packages:

- Plugin menu: Tools > Check / Install Dependencies…

## 3. Installation

### 3.1 Download the plugin

1. Go to the project releases on GitHub ([https://github.com/josageof/bosslab/releases/latest](https://github.com/josageof/bosslab-releases/releases)
2. Download the latest release ZIP from the Releases page.

### 3.2 Installing from ZIP file

- The easiest way to install the plugin is directly through the QGIS interface:

Then do the following:

1. Open QGIS.
2. In the top menu, go to Plugins > Manage and Install Plugins...
3. In the plugin manager window, select the Install from ZIP on the left sidebar.
4. Click on the [...] button next to ZIP file and select the downloaded plugin ZIP file.
5. Click Install Plugin. Ensure that BOSSLab is checked and enabled in the Installed tab.

> Once installed, you can click on the plugin name within the Installed section to view its logo, official name, and description informations.

### 3.3 Verifying / Install Dependencies

After completing the installation, it is highly recommended to check for required Python libraries to ensure the plugin operates correctly:

1. In the QGIS top menu, navigate to the plugin menu: **Tools > Check / Install Dependencies…**
2. The tool will check if any required libraries are missing.
3. If missing packages are detected, click Install missing (pip install) to install them automatically.

> Note: If these dependencies are not resolved, the plugin may not function properly or features could be disabled.

## 4. First steps in QGIS

After starting QGIS with the plugin installed, the **BOSSLab** menu appears in the main menu bar, usually between Mesh and Processing. It contains the following sections:

- Import
- Processing
- Interpretation
- Tools
- Help

<div align="center">
  <img src="img/menu.png" alt="BOSSLab Menu" width="450" 
  style="border: 2px solid #dcdcdc; 
  border-radius: 6px; 
  box-shadow: 0 4px 8px rgba(0,0,0,0.1);
  margin: 20px; ">
</div>

> By simply following the menu from top to bottom, you will complete the full pipeline of BOSS data analysis.

## 5. Main usage workflow

### 5.1 Import JSF data

1. In the BOSSLab menu, go to Import > Import JSF Files…
2. Select one or more files with the .jsf extension.
3. Choose the desired color palette for the acoustic layer.
4. Confirm the import.

During import, the plugin typically creates:

- a raster layer with acoustic intensity;
- a vector layer with the navigation track;
- an internal .bos file for later processing.

### 5.2 Process the volume

In the Processing menu, you will find tools such as:

- **Normalize Color Scales**: Allows for easy normalization of all selected datasets. It supports % clipping, as well as automatic or manual max-min adjustments to standardize data visualization.
- **Processing Tester**: Enables independent testing of each processing method. You can choose a specific parameter to vary within a customized range, allowing for a reliable, side-by-side comparison of the results.
- **Processing Pipeline**: Allows you to chain and execute multiple processing routines with full customization of their execution order and parameters. It also includes the option to save your current configuration to a file or load a previously saved setup for reproducible workflows.

This tools uses specialized algorithms for filtering, seabed extraction, and feature enhancement, witch are used to:

- remove noise;
- enhance compact targets;
- isolate the seabed;
- prepare the volume for interpretation.

### 5.3 Interpret targets

In the Interpretation menu, the plugin includes options such as:

- **Draw Targets on Map**: Allows you to draw/interpret point, line, or polygon targets directly onto the QGIS map canvas, automatically creating QGIS vector layers associated with the selected acoustic data. These targets can be exported to a CSV file or analyzed in greater depth using the *Interp Workspace*.
- **Open Interp Workspace**: Opens a dedicated window tailored for BOSS data interpretation. It features interactive 2D/3D plots with predefined visualization and interaction schemes to streamline how targets of different natures are detected, digitized, and quality-controlled (QC).

This workspace allows you to *create*, *edit*, *delete*, or *save targets to CSV*. Furthermore, it shares the exact same targets with the QGIS map layers, enabling bi-directional interaction between both environments.

### 5.4 Cleanup orphan files

During a project's lifecycle, you might remove layers from QGIS that are no longer needed. To keep your storage clean and project organized, you can manage the underlying data files:

- Reimporting: The raw processing files (.bos), which contain the acoustic intensity and respective navigation data, can be easily loaded back into QGIS by navigating to **Import > Open .bos file…**
- Permanently Deleting: To permanently wipe unused files from your disk and free up space, go to **Tools > Cleanup Orphans BOS Files…**

This utility scans your internal project directories to find .bos and .tif files that are no longer associated with active QGIS layers, allowing you to selectively or completely purge them.

## 6. Uninstalling the plugin

If you no longer want to use the plugin in QGIS, follow these steps to ensure a clean uninstallation:

1. Close any active BOSSLab workspace or tool windows.
2. Restart QGIS.
3. Go to Plugins > Manage and Install Plugins…
4. Locate BOSSLab in the list of installed plugins and click the Uninstall Plugin button.
5. Close and reopen QGIS once more to clear active memory dependencies.
6. Return to Plugins > Manage and Install Plugins…, select BOSSLab again, and click Uninstall Plugin one final time.
7. Verify that the BOSSLab plugin has completely disappeared from the Installed plugins list.
8. Restart QGIS to apply all changes.

## 7. Important Notice & Pro Version

This version of the plugin is intended purely for educational and research purposes. Due to the excellent evolution of the project, a parallel **Pro version** is currently under development.

To prevent unauthorized commercial exploitation while keeping the tool free for the community, a few minor constraints have been implemented. These limitations will not hinder users who share the developer's original vision: exploring, learning, and testing the processing and interpretation of BOSS data.

- File Import Limit: A maximum of 2 files can be imported at a time.
- File Size Limit: The maximum size for any imported file is 2 GB
- Export Limit: Users can export a maximum of 2 features per operation.

> [!NOTE]
> Companies interested in evaluating the **Pro version** or discussing partnerships can contact the developer directly at josageof@bycubes.com.

## 8 Architecture Evolution

To facilitate seamless integration with other geophysical/hydrographic methods, boost processing performance, and strictly comply with QGIS development policies, future stable releases will follow a dual-component architecture:

- **QGIS Plugin Front-End**: Available directly within the official QGIS Plugin Repository for easy installation and interface management.
- **Local Core API (Executable)**: A dedicated, high-performance background engine that must run locally on your machine to serve the plugin's heavy computing tasks.

## 9. Final notes

BOSSLab was developed to support workflows for reading, processing, and interpreting acoustic data in a GIS environment. It is especially useful for projects involving BOSS survey data (with EdgeTech eBOSS), seabed analysis, target recognition, and integration with geospatial layers in QGIS.

This guide should be used as the official user documentation for the plugin in the GitHub repository. If new features are added, the procedures and examples in this document should be reviewed against the version in use.

---

BOSSLab — *acoustic data processing and interpretation plugin for QGIS*.
